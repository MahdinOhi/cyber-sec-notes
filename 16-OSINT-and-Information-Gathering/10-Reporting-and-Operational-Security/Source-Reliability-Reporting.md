---
title: "Source Reliability in Reporting"
aliases:
  - Source Reliability (Reporting)
  - Rating Source Reliability
tags:
  - osint
  - reporting
  - sources
  - verification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Source Reliability in Reporting

> [!info]+ Key idea
>
> Reliability is a judgment about how much a source can be trusted for a specific claim. Rate the source and the information separately, write the reason for the rating, and never let a high rating turn a claim into a fact.

This note explains how to rate sources inside a report. It builds on [[Source-Reliability]] and connects to [[Source-Documentation-Reporting]], [[Corroboration-Reporting]], and [[Confidence-Assessment]]. All examples use synthetic or owned material. No private person is assessed.

Reliability ratings make a report transparent. A reader who disagrees with a rating can see the reason and reach a different conclusion without starting from scratch.

## Fundamentals

### What reliability means

Reliability is the degree to which a source can be trusted to provide accurate information about a claim. It is not the same as truth. A reliable source can be wrong. An unreliable source can be right by accident.

Reliability is also claim-specific. A national registry is highly reliable for the fact of a domain registration. It is not reliable for an opinion about why the domain was registered. A personal blog may be reliable for a first-hand account of an outage and unreliable for market statistics.

> [!important]+ Rate source and information separately
>
> A source can be usually reliable while a particular item is doubtful. The two judgments must not be merged. This rule comes from the Admiralty system, which assigns one code to the source and another to the information. See the Admiralty code reference below.

### The two-code idea

The Admiralty system, also called the NATO system, uses a letter for source reliability and a number for information credibility. The letter runs from A, completely reliable, to F, reliability cannot be judged. The number runs from 1, confirmed by other sources, to 6, truth cannot be judged. The two codes are assigned independently.

For beginner OSINT work, a simpler four-level scale is enough. Use high, moderate, low, and unknown for reliability, and record corroboration separately rather than as a second code. The important habit is separation, not the exact scale.

### A simple four-level scale

| Level | Plain meaning | Typical evidence |
|---|---|---|
| High | Strong reason to trust for this claim | First-hand official record with a clear date and publisher |
| Moderate | Some doubt, but generally trustworthy | Reputable secondary source or a first-hand source with gaps |
| Low | Significant doubt | Unattributed page, unclear date, or possible republishing |
| Unknown | No basis for a judgment | Origin unclear, cannot trace the upstream source |

Write the reason beside the level. A bare "moderate" is not useful. A reason such as "official publisher but data is self-reported and not dated" lets a reviewer evaluate the judgment.

### Why reliability matters for confidence

Confidence in a finding depends partly on source reliability. High-reliability sources need less corroboration. Low-reliability sources need independent support before a finding can rise above low confidence. See [[Confidence-Assessment]].

Reliability also determines how much work to do next. A low-reliability claim triggers a search for a better source. An unknown source triggers a trace to the origin. This makes reliability a practical guide to collection, not just a label in a report.

## Technical Internals

### Factors that shape reliability

Several factors affect a rating. Consider them for each claim.

1. Authority. Is the publisher in a position to know?
2. Independence. Does the source depend on another source for this claim?
3. Proximity. How close is the publisher to the event or record?
4. Recency. How fresh is the information relative to the question?
5. Transparency. Are the method, date, and author stated?
6. Track record. Has this source been accurate on similar claims?

No single factor decides the rating. A source with high authority but no date may earn moderate. A first-hand source with a strong track record but no corroboration may still earn high for reliability, while the information credibility stays unconfirmed.

### First-hand and republished material

A first-hand source creates or directly observes the material. A republished source repeats it. Trace the chain. If a page quotes a registry, the registry is the source for the registration fact and the page is a secondary carrier. Rate the registry for the fact, and note that you reached it through the page.

Republishing is common in OSINT. Aggregators, news sites, and social accounts copy each other. Ten copies of one statement are one source. Count origins, not pages. See [[Corroboration-Reporting]].

### Machine-generated sources

Automated feeds, generated pages, and repost bots can look authoritative. They often have clean layouts and precise timestamps. Check whether the content is original. Look for identical wording across unrelated sites and for a common publisher. Rate low or unknown when origin is unclear. See [[False-Information-and-Disinformation]].

### Rating scales and consistency

Choose one scale and use it across the whole report. Do not switch from high/moderate/low to a numeric score halfway through. If you use a numeric score, define what each number means. Avoid false precision such as "87 percent reliable" unless you have a model and data to support it.

A rating table in the appendix helps. List each source ID, its reliability level, the reason, and the claims it supports. See [[Source-Documentation-Reporting]].

### The rating flow

```mermaid
flowchart TD
  A["Source claim"] --> B["Identify origin"]
  B --> C["Check authority and proximity"]
  C --> D["Check date and transparency"]
  D --> E["Trace republishing chain"]
  E --> F["Assign reliability level"]
  F --> G["Write reason"]
  G --> H["Record corroboration separately"]
  H --> I["Use in confidence assessment"]
```

The flow ends at confidence, not at truth. Reliability feeds confidence but does not decide it. Confidence also depends on independence and alternatives. See [[Confidence-Assessment]].

## Verification and Analysis

### Applying the scale in practice

Take one claim and walk through it. Suppose a lab status page says the service is available. The origin is the lab owner, who is in a position to know but is describing their own service. The date is not stated. There is no independent confirmation.

Authority is moderate, proximity is high, transparency is low because there is no date, and corroboration is absent. A reasonable rating is moderate reliability for the claim that the page describes the service as available. The information credibility is unconfirmed. The finding must say "the page describes", not "the service is available".

### Checking your own ratings

After rating all sources, look for inconsistencies.

1. Did you give two similar sources different levels without a reason?
2. Did you rate a source high because you liked its conclusion?
3. Did you treat a republished page as independent?
4. Did you leave the reason field blank?
5. Did you use a reliability level where you meant a confidence level?

A yes to any of these calls for a revision. Write the revision as a dated note, not as a silent edit. See [[Investigation-Planning-Reporting]].

### Reliability and the five evidence classes

Reliability applies to source claims. An observed fact about what you saw does not need a source reliability rating in the same way, because you are the observer, but it still needs a record of method and time. A corroborated finding inherits the reliability of its supporting sources. An analytical assessment carries confidence, not source reliability. An unverified assumption has no rating because it has no source. See [[Evidence-Records]] and [[Findings-Writing]].

### Common reasoning errors

The halo effect happens when a trusted source in one domain is trusted in another. A strong registry is not strong on opinion. The bandwagon effect happens when many copies are read as many sources. The recency trap happens when an old but authoritative record is treated as current. Check each explicitly.

## Practical Implementation

### Rate sources in Python

Objective: store source ratings with reasons and export them for the report appendix.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
import json

@dataclass
class Rating:
    source_id: str
    claim: str
    reliability: str
    reason: str
    corroboration: str

ratings = [
    Rating("SR-001", "The lab page describes the service as available", "moderate",
           "First-hand owner, no publication date, self-reported", "none"),
    Rating("SR-002", "A certificate was issued for the lab host", "high",
           "Public log with entry identifier and timestamp", "SR-003"),
]
print(json.dumps([asdict(r) for r in ratings], indent=2, sort_keys=True))
```

Key functions: `dataclass` stores the four fields, and `json.dumps` writes a stable appendix table. The `corroboration` field holds a source ID or the word none. Keeping it separate from reliability preserves the two-code idea.

Input: illustrative ratings for a synthetic lab. Output: a JSON table. Code validation for this example is NOT_TESTED in this environment. Do not treat these illustrative ratings as real assessments.

Common errors: leaving the reason field empty, and putting a confidence word such as "high confidence" in the reliability field. Limit: the dataclass does not check that a corroboration ID exists.

### Flag missing reasons

```python
for r in ratings:
    issue = "MISSING REASON" if not r.reason.strip() else "OK"
    print(r.source_id, issue)
```

This tiny check catches a common review failure. Expand it to check that corroboration IDs exist in the source registry.

### Simple factor checklist

```python
FACTORS = ["authority", "independence", "proximity", "recency", "transparency", "track_record"]
checked = {"authority": True, "proximity": True, "recency": True}
missing = [f for f in FACTORS if f not in checked]
print("unchecked factors:", missing)
```

The list is a prompt, not a scoring formula. A human must decide what each factor means for the claim. Avoid turning this into a numeric score without a defensible model.

## Advanced Practice

### Dynamic reliability

Reliability can change. A source that was accurate last year may degrade. A page may be taken over or repurposed. For long-running work, date each rating and review it when the source changes. A digest of the saved page helps detect a change. See [[Hashing-Collected-Files]].

### Calibration

Experienced analysts check their ratings against outcomes. If many high-reliability claims later fail, the scale is too generous. Keep a small log of predictions and results when you work on a series of reports. This is a simple form of calibration. It needs no special software, only honest record keeping.

### Institutional scales

Professional intelligence organisations use formal scales. The Admiralty system is one. The United States Intelligence Community uses analytic standards that distinguish confidence from likelihood. You do not need to adopt those systems for a learning report, but you should know that plain words must be defined. If you use a formal scale, cite it and reproduce its definitions. See the reference list.

### Automation limits

Scripts can store ratings and check for missing reasons. They cannot judge authority or detect subtle republishing. Search tools change their results and their terms. Rate the source at the time of observation and record the time. See [[Tool-Maintenance-Status]] and [[Tool-Limits-and-API-Costs]].

### Operational security and privacy

A source list can reveal the direction of an investigation. Keep ratings in an access-controlled register. Do not publish a list of sources that were examined but not used if that list could expose a research method. See [[Investigator-OPSEC]] and [[Data-Retention-OSINT]].

### Enterprise self-audit

An organisation can rate its own public sources. A press release is high reliability for what the organisation chose to say and low reliability for independent verification. This exercise teaches the claim-specific nature of reliability without examining anyone else.

### A worked rating exercise with four sources

A concrete exercise shows how the scale is applied. The claim is the same in every case: a lab domain was created on a stated date. Four sources are examined. The analyst rates each source for that claim and writes the reason.

Source one is a registry record with an entry identifier, an organisation name, and a date field. The registry is in a position to know. It is first-hand. The date is stated. The analyst assigns high reliability and writes the reason that the publisher is authoritative for registration data and the record is dated. The information credibility is still unconfirmed until independent support is found. See the Admiralty code concept in the reference list.

Source two is a news article that quotes the registry record. The article is reputable, but it is second-hand for this claim. The analyst assigns moderate reliability for the claim that the registry says this date, and low for the claim that the date is correct. The article is a carrier. It cannot corroborate the registry. See [[Corroboration-Reporting]].

Source three is a forum post with no author history and no date field. The analyst assigns low reliability because there is no way to assess authority or recency. The post might be correct, but it cannot carry a finding alone. The analyst records it as a lead and looks for a better source.

Source four is a generated page that repeats the same wording as the news article. The analyst traces the wording and finds a common origin. The rating is low with the reason that the page appears machine-generated and may copy the article. It is not counted as independent support. See [[False-Information-and-Disinformation]].

The analyst then builds the rating table. Each row has a source ID, a claim, a level, a reason, and a corroboration field. The table goes into the report appendix. A reader can see that source one and source three are the only origins, and that source three is weak. Confidence in the finding rests mainly on source one. If a second registry agrees, confidence rises. If it disagrees, the conflict is recorded and confidence falls. See [[Confidence-Assessment]].

A second exercise changes the claim. The same news article is now used for a different claim: that the domain is used for a particular service. The article is not in a position to know this from the registry record. The analyst lowers the rating for the new claim. This shows why reliability is claim-specific. A source does not carry one permanent level across all statements. See [[Research-Questions-Reporting]].

A third exercise involves recency. A registry record from five years ago is reliable for the historical fact but weak for the current state. The analyst writes two findings with different confidence levels rather than one blended finding. The historical claim is high confidence. The current claim is low or unanswerable. See [[Findings-Writing]] and [[Limitations-Reporting]].

These exercises lead to a habit. Before assigning a level, write one sentence naming the publisher and one sentence naming the claim. If you cannot write those two sentences, you are not ready to rate the source. The rating then follows from authority, proximity, transparency, and independence. It does not follow from how convenient the claim is. See [[Evidence-Records]].

### Reviewing ratings for consistency

After rating all sources, sort the table by level. Read the high rows first and ask whether each reason really supports high. Then read the low rows and ask whether any was rated low because it disagreed with a preferred answer. That second check catches a subtle bias. Analysts often trust sources that agree with them and discount sources that do not. A consistent scale applies the same scrutiny to both. If you change a rating, add a dated revision note rather than editing the old value. See [[Investigation-Planning-Reporting]] and [[Report-Writing]].

### Final review of ratings

Before publication, sort the rating table by level. Read the high rows and ask whether each reason supports high. Read the low rows and ask whether any was rated low because it disagreed with a preferred answer. That second question catches a subtle bias that is easy to miss. See [[Analytical-Assessments]].

Then check that each rating names a claim. A source rated high for a registration fact may be low for an opinion. If a row does not name the claim, rewrite it. Check also that corroboration is a separate field and that a shared-origin source is not counted as support. See [[Corroboration-Reporting]].

Keep the rating table in the report appendix. A reader who disagrees with a level can point to the exact reason and reach a different conclusion without starting again. That is the purpose of writing the reason. See [[Confidence-Assessment]] and [[Report-Writing]].

## Common Mistakes

- Rating a source once and reusing the rating for every claim.
- Merging reliability with confidence in one label.
- Counting copies of one page as independent sources.
- Giving a high rating because the claim supports a preferred answer.
- Leaving the reason field blank.
- Treating a generated page as a first-hand source.
- Using a numeric score without defining it.

## Key Takeaways

1. Reliability is claim-specific and must be rated separately from information credibility.
2. Use high, moderate, low, or unknown, and always write the reason.
3. Count origins, not pages, when judging independence.
4. Reliability feeds confidence but never proves a claim.
5. Review and date ratings when a source changes.

## References

- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [FM 2-22.3 — Human Intelligence Collector Operations](https://irp.fas.org/doddir/army/fm2-22-3.pdf) — US Army. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
