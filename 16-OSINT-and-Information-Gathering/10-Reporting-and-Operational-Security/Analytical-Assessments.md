---
title: "Analytical Assessments"
aliases:
  - Analytical Assessments
  - Writing Analytic Judgments in OSINT
tags:
  - osint
  - reporting
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Analytical Assessments

> [!info]+ Key idea
>
> An analytical assessment is a reasoned judgment about what evidence means. It carries a confidence level, names the alternatives considered, and never borrows certainty from the facts that support it.

This note explains how to write analytical assessments in open-source reports. It builds on [[Analytical-Conclusions]] and connects to [[Findings-Writing]], [[Confidence-Assessment]], and [[Corroboration-Reporting]]. All examples use a synthetic lab domain. No private person is assessed.

Facts tell a reader what was seen. Assessments tell a reader what it might mean. The second job is harder and more dangerous, because it invites the analyst to fill gaps with intuition. This note sets rules for doing it honestly.

## Fundamentals

### What an assessment is

An assessment is a conclusion that goes beyond the direct evidence. It interprets a pattern, explains a cause, or estimates a likely state. Examples include "the host is likely a legacy test system" and "the change is consistent with a routine renewal".

An assessment is not a fact. It is not a source claim. It is the analyst's judgment, and it must be labeled as such. See [[Information-vs-Intelligence]].

### Why assessments are needed

Evidence rarely answers the whole question. A certificate log shows issuance, not use. A DNS answer shows a record, not ownership. A search result shows a page, not intent. The report must still answer the question, so the analyst reasons from the evidence to a likely answer. That reasoning is the assessment.

The alternative is a report that lists raw observations and leaves the reader to draw conclusions. That is not intelligence. It is a data dump.

### The boundary rule

The most important boundary is that an assessment never becomes a fact because it is well written. A finding can combine a corroborated fact and an assessment, but the two must be separate sentences with separate labels. See [[Evidence-Records]] and [[Findings-Writing]].

> [!warning]+ Indicators are not proof
>
> A reputation flag, a geolocation result, or a matching username is an indicator. It is not proof of malicious activity or identity. Never turn an indicator into an accusation about a person or organisation.

### A small example

Evidence: a lab host name appears in a certificate log and in public DNS. Assessment: "The name is consistent with a legacy test host that was never removed." Confidence low or moderate, because the evidence shows records and not purpose. Alternative: the host may be a current service with an unusual name. An unverified assumption would be "the developer was careless". That has no support and must stay out.

## Technical Internals

### How to build an assessment

A defensible assessment follows five steps.

1. State the evidence pattern in plain words.
2. State the interpretation that best fits the pattern.
3. List at least two reasonable alternatives.
4. Explain why the chosen interpretation fits better.
5. Assign confidence and name what would change your mind.

Missing step three is the most common failure. An assessment with no alternatives is a guess with a confident tone.

### Competing hypotheses

A competing hypothesis is an alternative explanation that could also fit the evidence. Good analysis tests hypotheses against all evidence, not just the evidence that supports a favourite. A hypothesis that explains more of the evidence with fewer assumptions is usually stronger. This is a simple form of abductive reasoning, often called inference to the best explanation.

Write hypotheses neutrally. "The name is a legacy host" and "the name is a current host" are neutral. "The attacker left the name behind" introduces an actor and intent that the evidence does not support.

### Confidence in assessments

Confidence in an assessment depends on three things. First, how well the evidence fits. Second, how poorly the alternatives fit. Third, how complete the evidence is. An assessment based on two source types with three plausible alternatives is unlikely to deserve high confidence. See [[Confidence-Assessment]].

Say what would change your mind. A statement such as "a current HTTP response from the host would raise confidence" shows that the judgment is open to evidence. It also guides future work.

### The assessment flow

```mermaid
flowchart TD
  A["Evidence pattern"] --> B["Interpretation"]
  B --> C["Alternative one"]
  B --> D["Alternative two"]
  C --> E["Fit test"]
  D --> E
  E --> F["Choose best fit"]
  F --> G["Assign confidence"]
  G --> H["Name disconfirming evidence"]
```

The flow ends with disconfirming evidence. An assessment that cannot name any such evidence is not analytical. It is a belief.

## Verification and Analysis

### Testing your own assessment

Ask six questions before publishing.

1. Does the assessment follow from cited evidence?
2. Did I write at least two alternatives?
3. Did I test each alternative against the same evidence?
4. Did I choose the best fit rather than the most interesting story?
5. Is the confidence level justified by the fit and completeness?
6. What evidence would change my mind?

A no to any question means revision. See [[Limitations-Reporting]] for how to state what remains unknown.

### Common reasoning failures

Confirmation bias is searching for evidence that supports a preferred answer. Anchoring is relying too heavily on the first piece of evidence. Availability bias is overvaluing material that is easy to find. Narrative fallacy is preferring a good story to a careful fit.

Counter these with habits, not willpower. Write alternatives before choosing. Use a table to compare fit. Ask another person to read the assessment without your explanation. See [[False-Information-and-Disinformation]].

### Assessments and the five evidence classes

An observed fact is what was seen. A source claim is what a source said. A corroborated finding is independent agreement. An analytical assessment is your interpretation with confidence. An unverified assumption has no evidence.

A common error is to promote an assessment into a finding by dropping the confidence language. Guard against this in editing. Search for sentences that state a cause or purpose without a hedge or a reason. See [[Findings-Writing]].

### Ethics and indicators

An assessment about a system or a domain is different from an assessment about a person. Do not infer identity, motive, or location for a private individual from public fragments. Do not turn a geolocation clue into a home address. See [[Geolocation-Clues-Social]], [[Account-Authenticity]], and [[Ethical-Boundaries-Social]].

## Practical Implementation

### Store an assessment with alternatives

Objective: keep the reasoning visible in a structured record.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
import json

@dataclass
class Assessment:
    assessment_id: str
    question_id: str
    interpretation: str
    alternatives: list[str]
    best_fit_reason: str
    confidence: str
    disconfirming_evidence: str

assessment = Assessment(
    assessment_id="A-001",
    question_id="Q2",
    interpretation="The lab host name is consistent with a legacy test system",
    alternatives=["The host is a current service with an unusual name", "The certificate is stale"],
    best_fit_reason="Both sources show records; neither shows current service",
    confidence="moderate",
    disconfirming_evidence="A current response from the host would favour the current-service alternative",
)
print(json.dumps(asdict(assessment), indent=2, sort_keys=True))
```

Key functions: `dataclass` fixes the fields, and `json.dumps` writes a stable record. The alternatives field is a list, which makes it hard to write an assessment with only one explanation. The final field forces a disconfirming test.

Input: an illustrative assessment for a synthetic lab. Output: a JSON record. Code validation for this example is NOT_TESTED in this environment.

Common errors: listing an alternative that is obviously false, which is not a real test, and leaving disconfirming evidence blank. Limit: the code cannot judge whether the fit reason is sound.

### Render the assessment as a paragraph

```python
text = (
    f"Assessment ({assessment.assessment_id}): {assessment.interpretation}. "
    f"Alternatives considered: {'; '.join(assessment.alternatives)}. "
    f"Reason: {assessment.best_fit_reason}. "
    f"Confidence: {assessment.confidence}. "
    f"This would change if: {assessment.disconfirming_evidence}."
)
print(text)
```

Generating the paragraph from the record keeps the report aligned with the analysis register.

### Flag single-alternative assessments

```python
print("OK" if len(assessment.alternatives) >= 2 else "NEEDS MORE ALTERNATIVES")
```

A tiny check with a useful effect. An assessment with one explanation is rarely a real comparison.

## Advanced Practice

### Hypothesis tables

A hypothesis table lists rows for hypotheses and columns for evidence items. Each cell says supports, contradicts, or no data. The hypothesis with the most support and least contradiction is the best fit. This is more transparent than prose alone. See [[Corroboration-Reporting]] for a similar matrix.

### Calibration and feedback

Keep a record of assessments and later outcomes. When an assessment proves correct, note why. When it fails, note which alternative was right. Over time this calibrates confidence. It needs no special software, only a dated table.

### Analytical traditions

Professional analytic communities teach structured methods such as analysis of competing hypotheses and the key assumptions check. You do not need those formal systems for a learning report. The core ideas are the same: list alternatives, test them against evidence, and expose assumptions. See the references.

### Automation limits

Scripts can store assessments and check for alternatives. They cannot judge fit. Automated correlation tools can produce thousands of links, but a correlation is not an explanation. See [[SpiderFoot]] and [[Tool-Limits-and-API-Costs]].

### Operational security and privacy

Assessment drafts can reveal a sensitive line of reasoning. Store them with restricted access. Do not publish working hypotheses about people. Use a research identity separate from personal accounts. See [[Investigator-OPSEC]] and [[Privacy-Protection-OSINT]].

### Enterprise self-audit

An organisation can write assessments about its own exposure, such as "this host is likely a forgotten test system". The same rules apply. The organisation owns the systems, so the risk of harm is low, and the habit transfers to authorised work. See [[Report-Writing]].

### A worked competing-hypothesis exercise

A full example shows how the five steps work in practice. The synthetic question is why a lab host name appears in a certificate log but not in a current DNS answer. The evidence register holds three records. EV-001 is the log entry. EV-002 is the observed view of that entry. EV-003 is a DNS query that returned no answer for the name on the observation date. All three are observed facts about records. None says why the name exists.

Step one is stating the pattern. The analyst writes: "One public record shows issuance. One current query shows no answer." That sentence contains no interpretation. It is short and checkable. See [[Evidence-Records]].

Step two is stating the interpretation that best fits. The analyst writes: "The name is consistent with a historical host that is no longer configured." The word consistent is a hedge. It signals that this is one explanation, not a measurement.

Step three is listing alternatives. The analyst writes three. First, the DNS query used the wrong resolver or the wrong name form. Second, the host is internal and was never meant to resolve publicly. Third, the certificate was issued by mistake and never deployed. Each alternative is neutral. None introduces an actor or a motive. See [[False-Information-and-Disinformation]].

Step four is testing fit. The analyst compares each alternative with the evidence. The first alternative is weakened because the resolver and name form were recorded in the evidence note. The second fits the evidence but cannot be confirmed from public sources. The third also fits and cannot be ruled out. The chosen interpretation fits all three records, but so do two alternatives. That is a signal to keep confidence low.

Step five is assigning confidence and naming disconfirming evidence. The analyst writes: "Confidence low. A public answer for the name from a second independent resolver would weaken the historical-host interpretation." The sentence is specific. It names an action and a provider type. A future investigator can act on it.

The analyst then writes the assessment in the register with all fields. The interpretation, alternatives, best fit reason, confidence, and disconfirming condition sit side by side. A reviewer can see the whole chain. If the reviewer disagrees, they can point to the exact field where the reasoning failed. See [[Findings-Writing]].

A second exercise shows where confidence rises. Suppose a second independent resolver also returns no answer, and an archive capture from an earlier date shows the name resolving. The pattern now includes time. The historical-host interpretation fits all records. The wrong-resolver alternative fits poorly. Confidence can rise to moderate, but not high, because an internal host that never resolved publicly remains possible. The analyst writes that alternative in the record even though it is less likely. Keeping a weak alternative visible prevents overconfidence. See [[Corroboration-Reporting]].

A third exercise shows the ethics boundary. Suppose the host name contains a person's name. The analyst is tempted to infer who ran the test system. That inference is an assessment about a person from a fragment. It is not supported. The analyst removes it and records a question instead: "Does the name refer to a person or a service?" The evidence needed would be a first-hand statement from the owner. See [[Privacy-Protection-OSINT]] and [[Geolocation-Clues-Social]].

These exercises share a rule. An assessment is stronger when more evidence fits it and fewer alternatives fit equally well. It is weaker when the evidence is thin or when several explanations remain. Confidence should follow that rule, not the analyst's enthusiasm. If you catch yourself wanting to write high confidence, look for the alternative you have not written yet.

### Using a hypothesis table

A table is often clearer than prose. Put hypotheses in rows and evidence items in columns. Each cell says supports, contradicts, or no data. The chosen hypothesis should have the most supports and the fewest contradictions. A hypothesis with many no-data cells is weak, even if nothing contradicts it. This is because absence of contradiction is not the same as support.

The table also exposes missing collection. If every hypothesis has no data for the same evidence item, that item was not useful. If one hypothesis has many no-data cells, a new source might resolve the question. That observation turns the table into a collection plan. See [[Investigation-Planning-Reporting]] and [[Research-Questions-Reporting]].

### Questions readers often ask

Why not just report the evidence and let the reader decide? Because a pile of records does not answer the question. The report exists to answer something. Evidence tells the reader what was seen; assessment explains what it likely means. Leaving the interpretation out hands the hardest part to a reader who has not seen the records. The honest approach is to write the interpretation, label it, and show the alternatives. See [[Information-vs-Intelligence]].

Does an assessment need a confidence level? Yes. Without one, the reader cannot tell whether the analyst is nearly certain or merely guessing. A plain level with a reason is enough. Avoid percentages because the evidence rarely supports that precision. See [[Confidence-Assessment]].

Can an assessment be high confidence? Yes, but rarely. High confidence requires that the evidence fits the interpretation, alternatives fit poorly, and the claim does not rest on a chain of inference. A direct observation can be high confidence. A motive almost never can. If you find yourself writing high confidence about intent, reread the evidence. See [[Findings-Writing]].

What if two analysts disagree? Write both interpretations with their reasons and the evidence each one fits. A documented disagreement is useful. It shows where the evidence is weak. Do not resolve it by choosing the more senior analyst's view. Resolve it by finding more evidence or by lowering confidence. See [[Corroboration-Reporting]].

What if an alternative cannot be tested with public sources? Say so. An untestable alternative is a limitation, not a reason to hide the assessment. Write that the alternative cannot be ruled out with the available sources and keep confidence moderate or low. See [[Limitations-Reporting]].

These answers point to one habit. An assessment is a service to the reader, not a display of cleverness. Write it plainly, show the alternatives, and state what would change it. A reader who disagrees can then argue with the evidence instead of with your tone.

### Final review of assessments

Before publication, check that every assessment has at least two alternatives and a disconfirming condition. An assessment with one alternative is not a comparison. An assessment with no disconfirming condition is a belief. Fix either before sharing. See [[Confidence-Assessment]].

Then check the language for actor and motive. An assessment about a system is different from an assessment about a person. If a sentence infers identity, intent, or a home location from a fragment, remove it and write a question instead. See [[Privacy-Protection-OSINT]] and [[Geolocation-Clues-Social]].

Finally, confirm that the assessment sits in its own section. If it has migrated into findings during editing, move it back. A reader should be able to stop at findings for facts and continue for interpretation. See [[Findings-Writing]].

## Common Mistakes

- Writing an assessment with no alternative.
- Choosing the most interesting explanation instead of the best fit.
- Promoting an assessment into a fact during editing.
- Giving high confidence on thin evidence.
- Failing to name evidence that would change the mind.
- Inferring identity or motive from an indicator.
- Treating a geolocation result as proof of a location.
- Ignoring an alternative that fits equally well.

## Key Takeaways

1. An assessment interprets evidence and carries confidence, not certainty.
2. List at least two reasonable alternatives and test them against the same evidence.
3. Choose the best fit and explain why.
4. Name what evidence would change your mind.
5. Never infer identity or motive about a person from public fragments.

## References

- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [FM 2-22.3 — Human Intelligence Collector Operations](https://irp.fas.org/doddir/army/fm2-22-3.pdf) — US Army. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
