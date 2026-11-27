---
title: Risk Matrix and Scoring
module: Security Standards and Frameworks
category: Security Compliance
difficulty: intermediate
tags:
  - risk-matrix
  - scoring
  - likelihood
  - impact
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-30 Rev. 1
  - NIST SP 800-39
  - ISO 31000 public summary
---

# Risk Matrix and Scoring

> [!info]+ Key idea
>
> A risk matrix combines likelihood and impact ratings into a priority band. The scales, categories, and thresholds are decisions of the organization's approved methodology. No single formula is a requirement.

## What a risk matrix does

A risk matrix is a table that maps a likelihood rating and an impact rating to a priority. It turns two judgments into a shared language: low, medium, high, or similar bands. The matrix helps a workshop discuss priorities consistently and lets a register sort risks for reporting.

The matrix does not create the ratings. Those come from the assessment described in [[21-Security-Risk-Assessment]]. The matrix also does not decide what is acceptable. That decision belongs to leadership through the appetite and tolerance statement in [[08-Risk-Ownership-and-Appetite]]. Keep these three activities separate: rating, mapping, and deciding.

> [!important]+ Local method governs
>
> Every scale, label, and threshold in this note is illustrative. The organization's approved risk methodology is the authority. Do not present a value shown here as a requirement or as a universal rule.

## Defining the axes

A matrix has two axes. The likelihood axis describes how plausible an event is. The impact axis describes how severe the consequence would be. Each level needs a definition that a reader can apply without asking for help.

An illustrative likelihood scale might be:

- Rare: no known occurrence and no plausible path under current controls.
- Unlikely: a path exists but no recent occurrence and barriers are strong.
- Possible: a path exists and some barrier is missing or weak.
- Likely: conditions for the event have occurred elsewhere or barriers are limited.
- Almost certain: repeated occurrences or an exposed, uncontrolled path.

An illustrative impact scale might be:

- Negligible: no meaningful effect on objectives.
- Minor: small cost or delay, easily absorbed.
- Moderate: noticeable effect on a service or a limited duty.
- Major: significant harm to customers, operations, or a legal duty.
- Severe: existential or legally critical harm, or harm to people.

These definitions are examples. Write local definitions that match the organization's context and include examples from its own operations. A scale that says "high impact" without a definition will be applied differently by different people.

## An illustrative matrix

The table below is a five by five example. It shows the shape of a matrix, not a mandated mapping.

| Likelihood below, impact across | Negligible | Minor | Moderate | Major | Severe |
|---|---|---|---|---|---|
| Almost certain | Low | Medium | High | High | High |
| Likely | Low | Medium | High | High | High |
| Possible | Low | Low | Medium | High | High |
| Unlikely | Low | Low | Low | Medium | High |
| Rare | Low | Low | Low | Low | Medium |

Read each row and column together. A rare event with severe impact lands in medium, because severity still matters. An almost certain event with minor impact lands in medium, because frequency still matters. The mapping reflects a choice about how to weigh the two axes; that choice belongs to the approved method.

Some methods use more bands, such as very high, or use numeric scores. Numeric scores can be useful for tracking movement, but they invite false precision when the inputs are qualitative. A band is often enough for decisions.

## The scoring workflow

The following diagram shows how ratings become a band and a decision.

```mermaid
flowchart TD
  A["Assess likelihood with evidence"] --> B["Assess impact with evidence"]
  B --> C["Apply the approved local mapping"]
  C --> D["Assign a band and record the method version"]
  D --> E["Compare with appetite and tolerance"]
  E --> F["Treat, accept, or escalate"]
  F --> G["Monitor and rescore on change"]
  G --> A
```

The method version is recorded at step four. Without it, a report cannot be interpreted correctly if the method changes. A band from version one is not necessarily comparable to the same word in version two. [[22-Risk-Register-with-Python]] shows how a script can refuse to score records from a different method version.

## Qualitative, numeric, and hybrid methods

A qualitative method uses words for both axes and the result. It is fast and works well when data is limited. Its weakness is inconsistency if definitions are vague. A numeric method assigns numbers and combines them, which supports sorting and trend charts. Its weakness is false precision when the numbers are guesses. A hybrid method uses words supported by numeric ranges and is common in mature programs.

Choose the method the organization can maintain. A sophisticated formula applied by people who do not trust the inputs produces worse decisions than a simple scale applied carefully. Train the team, keep the method document versioned, and review it when scores stop discriminating between risks.

> [!note]+ Shape matters more than precision
>
> A matrix that puts almost every risk in the middle band is not useful. Review the distribution each cycle. If it is too concentrated, revise the definitions through the approved change process.

## Bands and decisions

A band should trigger a defined action. An illustrative set of rules might be: low risks are accepted by the owner and monitored; medium risks require a treatment plan and CISO visibility; high risks require an executive decision and cannot be accepted by the owner alone; any risk above appetite must be treated or formally accepted by the sponsor. These are examples. The organization defines its own rules.

Link bands to authority, not just reporting. A high band that only generates a chart has no effect. [[08-Risk-Ownership-and-Appetite]] explains acceptance authority and escalation. [[07-Roles-and-Responsibilities]] names the roles.

## Heat maps and reporting

A heat map is a visual view of the register. It shows counts of risks in each cell, often with color. It is useful for spotting clusters, such as many high-impact risks in one function. It is less useful for showing individual risks, which belong in the register.

When using a heat map, label the axes with the method version and date. A color scheme alone can mislead readers who do not know the scale. Include a count or a risk ID list so the reader can move from the picture to the underlying records. Avoid a map that hides zero cells; empty and unassessed look different to a careful reader.

## Implementing the matrix in Python

The example below applies an illustrative mapping and reports the band distribution. Replace the mapping with the approved local method.

```python
# Purpose: apply an illustrative local matrix and summarize band counts.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input is a JSON array of risk records.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from collections import Counter
from pathlib import Path

METHOD_VERSION = "example-v1"
# Illustrative mapping only. Use the approved organizational method.
MATRIX = {
    ("rare", "negligible"): "low",
    ("rare", "minor"): "low",
    ("rare", "moderate"): "low",
    ("rare", "major"): "low",
    ("rare", "severe"): "medium",
    ("unlikely", "negligible"): "low",
    ("unlikely", "minor"): "low",
    ("unlikely", "moderate"): "low",
    ("unlikely", "major"): "medium",
    ("unlikely", "severe"): "high",
    ("possible", "negligible"): "low",
    ("possible", "minor"): "low",
    ("possible", "moderate"): "medium",
    ("possible", "major"): "high",
    ("possible", "severe"): "high",
    ("likely", "negligible"): "low",
    ("likely", "minor"): "medium",
    ("likely", "moderate"): "high",
    ("likely", "major"): "high",
    ("likely", "severe"): "high",
    ("almost-certain", "negligible"): "low",
    ("almost-certain", "minor"): "medium",
    ("almost-certain", "moderate"): "high",
    ("almost-certain", "major"): "high",
    ("almost-certain", "severe"): "high",
}

def band_for(risk):
    if risk.get("method_version") != METHOD_VERSION:
        return "method-mismatch"
    key = (risk.get("likelihood"), risk.get("impact"))
    return MATRIX.get(key, "undefined")

if __name__ == "__main__":
    risks = json.loads(Path("risks.json").read_text(encoding="utf-8"))
    counts = Counter(band_for(item) for item in risks)
    for name in ("high", "medium", "low", "undefined", "method-mismatch"):
        print(f"{name}: {counts.get(name, 0)}")
```

Save a JSON array with `id`, `likelihood`, `impact`, and `method_version` fields as `risks.json`, then run `python matrix_summary.py`. Expected output is one line per band with a count. Unknown labels and method mismatches are counted separately, so bad data does not disappear into a low band. Error handling is simple: a malformed file raises a Python exception. Security considerations: the input is sensitive risk data, so keep it local and access controlled. Testing method: verify each cell of the illustrative matrix and one invalid label. Limitation: the script applies a mapping; it cannot validate the ratings themselves.

## A fictional example

Northwind Example Ltd uses five likelihood levels and five impact levels. It reviews the distribution each quarter. One quarter it finds that more than half of the risks sit in the middle band, which makes the heat map uninformative. The risk manager checks the definitions and discovers that "possible" is being used for anything that has ever been discussed, regardless of evidence. The method is revised through approval: "possible" now requires an identified path and a missing barrier. The next assessment distributes risks more usefully. The band labels did not change; the definitions did. This is a common and healthy correction.

## Common mistakes and limitations

One subtle mistake is to let the matrix drive the evidence. If a team knows that a medium impact produces an acceptable band, it may describe the impact as medium to avoid a difficult decision. Guard against this by requiring the basis to be recorded before the band is calculated and by sampling ratings during review. Another mistake is to compare bands across business units that use different method versions. Check the version before merging reports.

- Using a matrix without written scale definitions.
- Presenting an illustrative formula as a requirement.
- Combining scores from different method versions.
- Treating a numeric score as more accurate than the evidence supports.
- Letting most risks land in the middle band.
- Using a band as a decision without an authority rule.
- Never reviewing the method after a change in the environment.

A matrix simplifies reality. Two risks in the same cell can differ greatly in how well they are understood. A severe but well-controlled risk and a moderate but rapidly emerging one can share a band. Use the matrix to sort work, then read the statement and evidence before deciding. [[21-Security-Risk-Assessment]] covers that deeper analysis, and [[24-Inherent-and-Residual-Risk]] explains why the same risk has two states.

## Where matrices came from

Risk matrices became popular in safety and project management before security adopted them. They offered a simple way to compare hazards that were otherwise hard to rank. A team could place each hazard on a grid and focus on the upper right cells. The method was easy to teach and worked with limited data, which explains its spread.

Security teams adopted the same grid for threats and weaknesses. The appeal was similar: a shared visual language for issues that had previously been argued about in technical terms. The weakness also carried over. A matrix compresses two dimensions into one label, and different people can place the same issue in different cells. Research on risk matrices has noted problems such as poor resolution and the possibility that a coarse ranking reverses a correct ordering. This does not make the matrix useless; it means the matrix should support discussion, not replace it.

The practical conclusion is to treat the matrix as a communication tool. Use it to sort and display risks, then read the full statement and evidence before making a decision. Keep the method simple enough that people apply it consistently, and review the definitions when they do not.

## Writing good scale definitions

A definition should describe observable conditions. For likelihood, tie levels to evidence such as the existence of a reachable path, the presence or absence of a barrier, and recent occurrences. For impact, tie levels to outcomes such as the number of customers affected, the length of an outage, the size of a financial loss, or the kind of legal duty breached.

Avoid circular definitions. "High impact means a significant event" tells the reader nothing. Instead write "a service interruption that would exceed the agreed recovery time for a customer-facing service" or "disclosure of information classified as confidential." Where a number is used, state its source, such as the business impact analysis, rather than inventing one.

Include examples from the organization's own systems. A likelihood example might refer to the administrative portal; an impact example might refer to the order service. These examples make the scale usable for a new participant. Review the examples when a system is retired so the scale does not describe a service nobody uses.

## Handling disagreement between assessors

Two assessors may place the same risk in different cells. The right response is to discuss the evidence, not to average the scores. Ask each person what fact would change their view. Often one has information the other lacks, such as a known exposure path or a control that was recently tested. Record the agreed rating and the reason.

If disagreement is frequent and not resolved by discussion, the scale definitions are probably unclear. Add examples or split a level. Do not add a third axis to handle every special case; the matrix becomes unusable. Where a risk genuinely spans two levels, record both in the basis text and choose the higher for treatment purposes as a conservative local rule.

> [!note]+ Conservatism should be a stated choice
>
> Choosing the higher rating when uncertain is a reasonable local rule, but state it in the method. A hidden rule makes scores incomparable between teams.

## Inherent and residual on the matrix

The same matrix can display a risk twice: once before controls and once after. The first is the inherent band; the second is the residual band. Showing both makes the effect of a treatment visible. A risk that moves from high to medium after a control has been implemented demonstrates value. A risk that does not move suggests the control was poorly chosen.

Plot the two states with the same method version. If the method changes between assessments, recalculate both states or mark them as not comparable. Record the control IDs that justify the residual rating so a reviewer can check whether those controls still exist. [[24-Inherent-and-Residual-Risk]] explains the two states in depth.

## Governance of the method

The risk method is a governance document. It needs an owner, an approval, a version, and a review cycle. Changes to definitions or thresholds can move many risks between bands, so they require approval at the same level as the appetite statement. Record who approved each version and the reason for the change.

When the method changes, decide how historical scores are treated. Do not silently relabel old risks. Keep the method version with each assessment and report across versions with a clear note. A trend chart that mixes versions without a label is misleading.

A script that implements the matrix is part of this governance. Version it with the method and test it when the method changes. [[22-Risk-Register-with-Python]] shows how a version check can prevent mixed scoring.

## Records to retain

Keep the approved method document with its version and approval. Keep the scale definitions and examples. Keep the matrix mapping as it was approved. Keep each assessment with the method version, ratings, evidence, and resulting band. Keep records of method changes with the before and after definitions. Keep the distribution reports used in reviews. Together these let an examiner reproduce a band from the original evidence.

## Choosing a band count

Three bands are easy to explain but coarse. Five bands give more resolution but need more precise definitions. Seven or more bands rarely help, because assessors cannot reliably distinguish the levels. Choose the smallest number that supports the decisions the organization actually makes. If the only decisions are treat now, treat later, and monitor, three bands may be enough.

The band count should match the appetite statement. If appetite is expressed as "low residual risk for customer data," the bands must include a clear low category with a definition. If acceptance authority is defined by band, the bands must be stable enough that a change in one does not alter who can approve. Record the band names and definitions in the method document, not only in a tool.

## When a matrix is not enough

A matrix is weak when risks differ greatly within a cell, when the axes are poorly understood, or when a decision needs a cost comparison. In those cases, supplement the band with a short narrative: the evidence, the plausible worst case, the controls assumed, and the reason for the rating. Narrative often changes a decision that the band alone would have left ambiguous.

For financial decisions, an expected loss estimate may help, but only when the input data is reliable. Where data is thin, present a range and label the assumptions. Do not convert a qualitative band into a precise monetary figure to satisfy a spreadsheet. [[02-Security-vs-Compliance]] explains why an appearance of precision can hide a weak basis.

## Comparing methods across time

A method version is a boundary for comparison. A risk rated high under one set of definitions may be medium under another without anything changing in the environment. When reporting a trend, either show periods separately or recalculate historical risks under the current method with a clear note. Never present a step change in the count as a security improvement when it was caused by a definition change.

Keep a change record for the method. It should state what changed, why, who approved it, and which date it took effect. Where some risks were reassessed under the new method and others were not, mark the mixed state. A register with two method versions is manageable only if every row carries its version. [[22-Risk-Register-with-Python]] shows how a script can refuse to mix them.

Training should be updated with the method. A workshop that uses an old scale produces scores that cannot be compared with the register. Keep the current definitions in one place and reference them from the assessment template.

## Making the matrix usable in workshops

A matrix on a wall helps a workshop only if the participants understand the words. Spend the first ten minutes reading two example risks and placing them together. Discuss why a risk with severe impact and rare likelihood lands where it does. This calibration step reduces later disagreement more than any amount of documentation.

Keep the discussion focused on evidence. When someone proposes a rating, ask what they observed. If the answer is a feeling, record it as expert judgment with a name. If the answer points to a test result or an incident, record that source. Over several workshops the team builds a shared sense of what each level means in practice.

End each workshop by reviewing the cells that contain the most risks. A crowded cell may mean the definitions need refinement. A cell that is never used may be a sign of a scale that does not fit the environment. Record the observation and consider it at the next method review.

Some organizations choose to show a numeric score alongside the band, calculated by a local rule. If so, state that the number is an ordering aid, not a measurement of loss. A score of twelve does not mean twelve times the risk of three unless the organization has defined what that means and validated it. Keep the band as the decision trigger and use the number only for sorting. This prevents a false sense of precision in committee discussions.

Where the organization uses several matrices for different domains, keep a register of which method applies where. A system risk and a privacy risk may use different scales, and mixing them in one chart is misleading. Label each report with its domain and method version. This is a small administrative step that prevents a large interpretation error.

## Summary

A risk matrix maps likelihood and impact to a priority band. Define each level, record the method version, link bands to decision authority, and review the distribution. The scales and thresholds belong to the organization's approved methodology. Illustrative values in this note are not requirements.

> [!success]+ Key takeaways
>
> Write definitions for every level. Use the approved local method and version it. Link bands to approval authority. Watch the distribution and fix vague definitions. Read the risk statement before deciding.

## References

- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-39, Managing Information Security Risk](https://csrc.nist.gov/pubs/sp/800/39/final) — NIST. Accessed 2026-11-27.
- [ISO 31000 risk management public page](https://www.iso.org/standard/65694.html) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Risk Management resources](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
