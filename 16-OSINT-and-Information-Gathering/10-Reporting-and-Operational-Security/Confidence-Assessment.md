---
title: "Confidence Assessment"
aliases:
  - Confidence Assessment
  - Confidence Levels in OSINT Reports
tags:
  - osint
  - reporting
  - analysis
  - confidence
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Confidence Assessment

> [!info]+ Key idea
>
> Confidence states how strongly a finding is supported. Build it from source reliability, independent corroboration, and the absence of reasonable alternatives. Define your levels before analysis and never raise confidence to match a preferred answer.

This note explains how to assign and communicate confidence in open-source reports. It builds on [[Confidence-Levels]] and connects to [[Source-Reliability-Reporting]], [[Corroboration-Reporting]], and [[Analytical-Assessments]]. Examples are synthetic or owned. No private person is evaluated.

Confidence is the bridge between evidence and a conclusion. A report without confidence reads as if every statement were equally certain. That is misleading, because a DNS answer and a motive assessment are not equally sure.

## Fundamentals

### What confidence is

Confidence is a statement about the strength of a finding given the available evidence. It is not a measure of how important the finding is. It is not a probability unless you have a model that supports a probability.

A simple three-level scale is enough for most learning reports.

- High. Reliable independent sources agree, and no reasonable alternative fits the evidence.
- Moderate. Sources agree, but important alternatives remain or corroboration is limited.
- Low. A single weak source supports the claim, or the evidence is incomplete.

Define these words in the report so the reader knows what they mean. Avoid false precision such as "92 percent confident" without a model and data. See [[Analytical-Conclusions]].

### Confidence is not reliability

Reliability describes a source. Confidence describes a conclusion. A single high-reliability source can support a low-confidence finding if the claim is narrow and alternatives remain. Two moderate sources can support a moderate or high-confidence finding if they are independent and agree.

Keep the two terms separate in writing. "High reliability source, moderate confidence finding" is a clear sentence. "Highly reliable conclusion" is not clear.

### Three inputs to confidence

Confidence rests on three inputs.

1. Source quality. How trustworthy are the sources for this claim?
2. Corroboration. Do independent sources agree?
3. Alternatives. Have reasonable alternative explanations been considered and rejected?

A weakness in any input lowers confidence. If you cannot assess one input, say so and lower confidence accordingly. An unknown source quality is not the same as high source quality.

### A small example

You find a lab host name in a certificate log and in a public DNS answer. The log is a high-reliability source for the fact that a certificate was issued. DNS is a high-reliability source for the answer at query time. The two are independent. You consider alternatives: a stale certificate, a shared hosting address, and a test host. None is ruled out by the evidence.

A reasonable finding is: "The host name appears in two independent public sources. Confidence moderate, because the sources show records and not current service, and historical use remains a reasonable alternative." That is honest and useful.

## Technical Internals

### Turning inputs into a level

There is no single formula that produces a correct confidence level. A transparent approach uses a small rule set.

- Start from the weakest source reliability among the supporting records.
- Raise one level when two or more independent sources agree.
- Do not raise confidence when sources repeat one origin.
- Lower one level when a reasonable alternative fits the evidence equally well.
- Cap confidence at moderate when the claim depends on inference rather than direct observation.

Write the rule set in the report appendix. The exact words matter less than consistency and transparency.

### Confidence, likelihood, and probability

Confidence is not the same as likelihood. A likelihood statement says how probable an event is. A confidence statement says how well the evidence supports the statement. Professional analytic standards keep them separate. A report might say "high confidence that the record exists" and "low likelihood that the host is in active use". The first is about evidence strength. The second is about the world.

Do not convert plain levels into percentages without a calibrated model. A percentage implies a precision that OSINT evidence rarely supports.

### Confidence at different layers

The five evidence classes sit at different layers, and confidence applies mainly to findings and assessments.

- An observed fact needs a confidence note about the observation itself, such as a clear record and a saved copy.
- A corroborated finding carries confidence from its sources and corroboration.
- An analytical assessment carries confidence from reasoning and alternatives.
- An unverified assumption has no confidence level because it has no support.

A report should not give the same confidence word to a record and to an interpretation of that record. See [[Evidence-Records]] and [[Findings-Writing]].

### The confidence flow

```mermaid
flowchart TD
  A["Source records"] --> B["Reliability ratings"]
  B --> C["Independence check"]
  C --> D["Agreement or conflict"]
  D --> E["Alternative explanations"]
  E --> F["Apply rule set"]
  F --> G["Confidence level"]
  G --> H["Write reason"]
  H --> I["Review for overconfidence"]
```

The last step matters. A second reader should ask whether the level is too high. Overconfidence is more common and more damaging than underconfidence in OSINT reports.

## Verification and Analysis

### Testing a confidence level

Before publishing, ask six questions.

1. Which source records support this finding?
2. What is the reliability of each source for this claim?
3. Are the sources independent, and why?
4. What alternative explanation was considered?
5. Could the evidence fit that alternative equally well?
6. Would a reasonable reader choose a lower level? If yes, lower it.

A finding that survives these questions is defensible. A finding that fails should be rewritten, not defended.

### Handling conflict

When sources conflict, confidence usually falls. Record the conflict, identify the point of disagreement, and look for a third source. If the conflict remains, either split the finding into two statements with separate confidence levels or state the uncertainty in the finding itself. Do not average the sources into a comfortable middle answer. See [[Corroboration-Reporting]].

### Avoiding overconfidence

Overconfidence grows when a researcher spends a long time on one question. Familiarity feels like certainty. A useful habit is to write the strongest case against your own finding before assigning a level. Another is to ask what evidence would change your mind. If nothing would change your mind, the finding is not evidence-based.

### Confidence and limitations

Limitations and confidence work together. A limitation explains what could not be established. Confidence states how strong the remaining conclusion is. A report with strong limitations and high confidence can be perfectly reasonable if the finding is narrow. A report with no limitations is usually hiding them. See [[Limitations-Reporting]].

## Practical Implementation

### A simple confidence rule set in Python

Objective: turn reliability, independence, and alternatives into a transparent level.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
LEVELS = ["low", "moderate", "high"]

def base_from_reliability(levels: list[str]) -> str:
    rank = {"unknown": 0, "low": 0, "moderate": 1, "high": 2}
    return LEVELS[min(rank.get(level, 0) for level in levels)]

def assess(reliabilities: list[str], independent_agreement: bool, alternatives_fit: bool) -> str:
    idx = LEVELS.index(base_from_reliability(reliabilities))
    if independent_agreement:
        idx = min(idx + 1, len(LEVELS) - 1)
    if alternatives_fit:
        idx = max(idx - 1, 0)
    return LEVELS[idx]

print(assess(["high", "high"], True, True))
print(assess(["moderate", "moderate"], True, False))
print(assess(["low"], False, False))
```

Key functions: `base_from_reliability` takes the weakest source as the base, `assess` applies the two adjustments, and `min` and `max` keep the result inside the three levels. This is a rule set, not a truth machine. It makes the reasoning visible and repeatable.

Input: illustrative ratings for a synthetic lab case. Output: three confidence words. Code validation for this example is NOT_TESTED in this environment. Do not treat the printed words as findings.

Common errors: feeding a reliability level into the function when you meant a confidence level, and ignoring the alternatives flag because the answer would be stronger. Limit: the rule set does not judge whether sources are truly independent. A human decides that.

### Record the reason beside the level

```python
finding = {
    "finding_id": "F-001",
    "text": "The lab host name appears in two independent public sources",
    "confidence": "moderate",
    "sources": ["SR-001", "SR-002"],
    "alternatives": ["stale certificate", "historical use"],
    "reason": "Independent agreement, but records show issuance and DNS answers only",
}
for key, value in finding.items():
    print(f"{key}: {value}")
```

The reason field is not optional. A confidence level without a reason cannot be reviewed. Store the finding as JSON beside the evidence register and hash the file. See [[Evidence-Records]].

### Check for unsupported high confidence

```python
HIGH_WORDS = ["clearly", "obviously", "definitely", "proven"]
review_findings = ["The host is clearly malicious", "Two sources agree on the host name"]
for text in review_findings:
    hits = [w for w in HIGH_WORDS if w in text.lower()]
    print(text, "=>", hits or "no overconfidence words")
```

This is a simple language check. It flags dramatic words that often hide overconfidence. A human must still read the finding.

## Advanced Practice

### Competing hypotheses and confidence

Advanced analysis compares hypotheses. For each hypothesis, list the evidence that supports it and the evidence that refutes it. Confidence rises for the hypothesis that fits all evidence best and whose alternatives fit poorly. This is more reliable than assessing each finding in isolation. See [[Analytical-Assessments]].

### Calibration over time

Keep a record of confidence levels and later outcomes across a series of reports. If high-confidence findings often fail, the scale is too generous. If low-confidence findings are always correct, the scale is too cautious. Calibration improves judgment. It needs only a simple table and honesty.

### Institutional practice

Professional analytic communities publish standards for confidence and likelihood. They require analysts to state uncertainty and explain reasoning. A learning report does not need those systems, but it should follow the same principles: define terms, separate evidence from judgment, and explain what would change the conclusion. See the references.

### Automation limits

A rule set can make confidence consistent, but it cannot replace judgment. Automated collection changes what sources are available, and a source that was independent last year may not be independent today. Date the rating and the confidence level. See [[Tool-Maintenance-Status]] and [[Tool-Limits-and-API-Costs]].

### Operational security and privacy

Confidence text can reveal how close an investigation is to a sensitive conclusion. Store drafts with restricted access and use a research identity separate from personal accounts. Do not publish working notes that name private individuals. See [[Investigator-OPSEC]] and [[Privacy-Protection-OSINT]].

### Enterprise self-audit

An organisation can apply confidence levels to its own exposure review. A finding that a public page exposes a support address may be high confidence. A finding about the impact of that exposure is likely moderate or low. The exercise trains the habit of matching confidence to evidence. See [[Report-Writing]].

### A worked confidence review of four findings

A full review shows how the rule set behaves on different cases. The synthetic report has four findings. The analyst applies the same rule to each and writes the reason beside every level. The goal is consistency, not a particular answer.

Finding one says that a lab host name appears in two independent public sources. Both sources are high reliability for the narrow claim. The sources are independent because they are operated by different organisations and use different methods. A reasonable alternative remains: the records show issuance and answers, not current service. The base is high, independence raises it to the cap, and the alternative lowers it to moderate. The analyst writes moderate with the reason that the two sources agree but neither shows live service. See [[Corroboration-Reporting]].

Finding two says that a blog post describes the host as old. The blog is a single low-reliability source. It quotes the log, so it does not add an origin. The base is low, there is no independent agreement, and an alternative fits. The level stays low. The analyst writes the reason and notes that a first-hand dated record would raise it.

Finding three says that the host is likely a legacy test system. This is an assessment. Even though two strong sources support the underlying pattern, the inference cap keeps the level at moderate. An alternative fits equally well. The analyst writes low rather than moderate because the assessment adds a purpose claim that the sources do not make. See [[Analytical-Assessments]].

Finding four says that two pages repeat the same certificate entry. The analyst nearly raises this to high because two pages support it. The independence check stops that. Both pages quote one log entry. The base is high for the log, but there is no second origin. The level stays high for the narrow claim that the log contains the entry, and the analyst explicitly states that the second page adds nothing. This is an important distinction. A finding can keep a high level from one strong source if the claim is narrow and alternatives are weak. It cannot gain a second level from a relay.

The analyst then reviews the four levels together. Two moderate, one low, one high. The high level belongs to the narrowest claim. That pattern is healthy. If the broadest claim had the highest level, the analyst would suspect that confidence was tracking interest rather than evidence. See [[Findings-Writing]].

A second worked case involves conflict. Registry A gives one date and registry B gives another. Both are high reliability. The sources disagree, so there is no agreement to raise confidence. The base is high but the conflict lowers it to moderate or low depending on whether a third source resolves it. The analyst writes an unresolved conflict limitation and assigns low. See [[Limitations-Reporting]].

A third case involves time. A source was highly reliable last year but is now republished by a new operator. The analyst lowers the rating with a dated reason. Confidence in a finding based on that source falls with it. A confidence level is not permanent. It is tied to the sources as they were at the time of observation. See [[Source-Reliability-Reporting]] and [[Tool-Maintenance-Status]].

These cases lead to a habit. Write the level, then write the sentence that justifies it. If the justification mentions only how much you believe the claim, the level is not evidence-based. Replace it with a reference to source quality, independence, or alternatives. A reader should be able to reconstruct the level from the written reason alone.

### Explaining confidence to a reader

A report should define its scale near the beginning. A short table with three rows is enough. Then each finding repeats the level and the reason. A reader who skips the table can still understand the finding. A reader who wants precision can look up the definition. Avoid a separate hidden scoring system, because a reader will assume the words mean what the table says. If you change the scale between reports, state the change in the change log. See [[Report-Writing]] and [[Research-Questions-Reporting]].

### Final review of confidence levels

Before publication, read only the confidence column. The levels should vary with evidence strength. The narrowest claims should often be the strongest. The broadest claims should be weaker. If the pattern is the reverse, confidence is tracking interest rather than evidence. See [[Findings-Writing]].

Then read each reason. It should mention source quality, independence, or alternatives. It should not mention how much the analyst believes the claim. If a reason is missing, assign the level again from the evidence or lower it. A level without a reason cannot be reviewed.

Finally, check the scale definition near the start of the report. It should match the words used in the findings. If you changed the scale during the project, write a dated note. A reader should never have to guess what moderate means. See [[Report-Writing]] and [[Limitations-Reporting]].

## Common Mistakes

- Using confidence to mean importance.
- Giving a percentage without a model.
- Raising confidence because a source supports a preferred answer.
- Treating copies of one source as corroboration.
- Ignoring a reasonable alternative.
- Writing "high confidence" without a reason.
- Giving the same confidence level to a fact and an interpretation.
- Removing limitations to make confidence look higher.

## Key Takeaways

1. Confidence states evidence strength, not importance or probability.
2. Use high, moderate, and low, and define them in the report.
3. Build confidence from source reliability, independent corroboration, and alternatives.
4. Write the reason beside every confidence level.
5. Check for overconfidence before publishing.

## References

- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [FM 2-22.3 — Human Intelligence Collector Operations](https://irp.fas.org/doddir/army/fm2-22-3.pdf) — US Army. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
