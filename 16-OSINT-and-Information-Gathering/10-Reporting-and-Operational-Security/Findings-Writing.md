---
title: "Findings Writing"
aliases:
  - Findings Writing
  - Writing OSINT Findings
tags:
  - osint
  - reporting
  - writing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Findings Writing

> [!info]+ Key idea
>
> A finding answers a research question with a supported statement, a confidence level, and limits. Write facts, claims, corroborated findings, assessments, and assumptions as separate sentences with separate labels.

This note explains how to write findings for an open-source report. It builds on [[Analytical-Conclusions]] and connects to [[Evidence-Records]], [[Confidence-Assessment]], and [[Report-Writing]]. All examples use a synthetic lab domain. No private person is described.

Findings are the part of the report that readers remember. They must be the part that is most carefully worded. A single unlabeled sentence can turn a source claim into what looks like a fact.

## Fundamentals

### What a finding is

A finding is a statement that answers a research question and is supported by evidence records. It has four parts.

1. The answer itself, written as a short sentence.
2. The evidence that supports it, cited by evidence ID.
3. A confidence level with a reason.
4. The limits that qualify it.

A sentence without evidence is an assertion. A sentence without confidence hides uncertainty. A sentence without limits overstates reach. All four parts belong together.

### Findings are not raw data

A raw DNS answer is not a finding. It is evidence. A finding interprets the answer in relation to the question. For example: "The lab host name appeared in a public DNS answer captured at this time. Confidence high for the observation, low for current service." That sentence answers a question about public records and states what it does not answer.

### The five statement classes in writing

Use these labels whenever a paragraph could be misread.

- Observed fact. "The public resolver returned this value at this UTC time."
- Source claim. "The page states that the service began in 2020."
- Corroborated finding. "Two independent sources report the same host name."
- Analytical assessment. "The host is likely a legacy test system."
- Unverified assumption. "The owner probably forgot to remove it." This belongs in an open questions list, not in findings.

Write the class in the sentence or in a column beside it. A reader should never have to guess whether a statement is measured, reported, inferred, or guessed. See [[Evidence-Records]].

### A small example

Question: "Which host names appear in public records for my lab domain?" A good finding reads: "Two host names appear in both a certificate log and public DNS. Confidence moderate because both sources show records rather than live service, and historical use remains a reasonable alternative. Evidence EV-001 and EV-003." A poor finding reads: "The lab has two live servers." The poor version adds live status and ownership that the evidence does not support.

## Technical Internals

### Sentence structure for a finding

A reliable pattern is: observation, source, confidence, limit.

"Public DNS returned address A for the lab host at this UTC time (EV-003). Confidence high for the answer; the source is a public resolver and the response was saved with a digest. This does not establish that the host is currently serving traffic."

The first sentence states the fact and cites. The second states confidence and why. The third states the limit. Three sentences are enough for most findings.

### Citing evidence IDs

Every finding cites at least one evidence ID. If two sources support it, cite both. If sources conflict, cite both and say so. A citation is not a link to a tool. It is a pointer to a record that contains source, time, method, and digest. See [[Source-Documentation-Reporting]].

Keep citation format consistent. For example, use parentheses with evidence IDs, such as (EV-001, EV-003). Avoid vague phrases such as "as seen online".

### Word choice and hedging

Use plain language. Short sentences are easier to check. Avoid dramatic words such as clearly, obviously, and definitively. They often signal overconfidence.

Hedge only where evidence is weak, and say why. "Likely" is useful when you can name the reason. "Possibly" is useful when you cannot. Never use a hedge to avoid stating a conclusion that the evidence does support. See [[Confidence-Assessment]].

### Claim scope

Keep the scope of the finding equal to the scope of the evidence. If you examined a certificate log and a DNS answer, you can say what those sources show. You cannot say what the whole internet shows. Add a boundary phrase when needed: "in the two sources examined".

### The writing flow

```mermaid
flowchart TD
  A["Answer the question"] --> B["Cite evidence IDs"]
  B --> C["Assign confidence and reason"]
  C --> D["State limits"]
  D --> E["Check evidence class"]
  E --> F{"Class mixed"}
  F -->|Yes| G["Split the sentence"]
  F -->|No| H["Add to report"]
  G --> E
```

The loop at the class check is important. If a sentence mixes a fact and an assessment, split it. Two short clear sentences beat one long ambiguous one.

## Verification and Analysis

### Editing for class mixing

Read each finding and look for two statements joined by a conjunction. "The page says the service started in 2020 and it is reliable" mixes a source claim with a reliability judgment. Split it: "The page states a 2020 start date (source claim). Reliability for that claim is low because no date field is present."

Common mixing patterns include a claim plus a confidence word, a fact plus a motive, and an observation plus a prediction. Break all of them.

### Checking that evidence supports the words

Compare each finding with its evidence records. Ask whether every noun and verb in the finding appears in, or follows directly from, the records. Words such as "production", "malicious", "intentional", and "coordinated" often appear without support. Replace them or remove them.

If a term is needed, define it and show the evidence that justifies it. A reputation flag supports "flagged by this provider", not "malicious". See [[Reputation-vs-Proof]].

### Handling conflict in findings

When sources disagree, write two findings or one finding with a conflict note. Do not choose the source you prefer. State the disagreement, give both evidence IDs, and lower confidence. If a third source resolves it, cite that too. See [[Corroboration-Reporting]].

### Assumptions and open questions

An unverified assumption is not a finding. Put it in an open questions section with a note about what evidence would resolve it. This keeps the report honest and gives the next investigation a starting point. See [[Limitations-Reporting]].

## Practical Implementation

### Store findings as records

Objective: keep findings structured so citations and confidence cannot be lost.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
import json

@dataclass
class Finding:
    finding_id: str
    question_id: str
    statement: str
    evidence_class: str
    evidence_ids: list[str]
    confidence: str
    reason: str
    limits: str

finding = Finding(
    finding_id="F-001",
    question_id="Q1",
    statement="Two host names appear in both a certificate log and public DNS",
    evidence_class="corroborated finding",
    evidence_ids=["EV-001", "EV-003"],
    confidence="moderate",
    reason="Independent sources agree, but they show records rather than live service",
    limits="No source establishes current service or ownership",
)
print(json.dumps(asdict(finding), indent=2, sort_keys=True))
```

Key functions: `dataclass` fixes the fields, and `json.dumps` writes a stable record. The structure forces a reason and limits, which are the two fields most often omitted in handwritten notes.

Input: an illustrative finding for a synthetic lab. Output: a JSON record. Code validation for this example is NOT_TESTED in this environment.

Common errors: leaving limits empty, and putting a source claim in the statement field with the class set to observed fact. Limit: the code cannot check whether the evidence IDs exist.

### Render findings as markdown

```python
text = (
    f"{finding.statement} ({', '.join(finding.evidence_ids)}). "
    f"Class: {finding.evidence_class}. "
    f"Confidence: {finding.confidence}, because {finding.reason}. "
    f"Limit: {finding.limits}."
)
print(text)
```

This produces one finding paragraph with all four parts. Generate it from the record so the report cannot drift from the register.

### Flag empty limits

```python
issues = []
if not finding.limits.strip():
    issues.append("missing limits")
if not finding.reason.strip():
    issues.append("missing reason")
print(issues or "finding complete")
```

A small check like this catches the most common review failure. Extend it to check that every evidence ID exists in the evidence register.

## Advanced Practice

### Finding hierarchies

Advanced reports group findings by question. A main finding answers the primary question. Supporting findings answer sub-questions. Each finding keeps its own evidence IDs and confidence. A reader can see which supporting findings carry the main conclusion and which are context. See [[Research-Questions-Reporting]].

### Conflicting findings

When evidence supports two different answers, write both and label the conflict. Assign confidence to each. Do not average them. A clear conflict is more useful than a false agreement. See [[Corroboration-Reporting]].

### Narrative and evidence balance

A report needs a narrative, but the narrative must follow the evidence. Write the findings first, then the connecting paragraphs. If a connecting paragraph needs a fact that no finding supports, either collect more evidence or remove the paragraph. See [[Report-Writing]].

### Automation limits

Scripts can render findings, check citations, and flag empty fields. They cannot judge whether a statement is supported. Automated tool output is evidence of tool output; the finding still needs a human judgment. See [[Tool-Limits-and-API-Costs]].

### Operational security and privacy

Findings about an organisation can still include personal data, such as a named contact in a public record. Include it only if the question needs it. Redact where possible and note the redaction. Store drafts with restricted access. See [[Privacy-Protection-OSINT]], [[Investigator-OPSEC]], and [[Data-Retention-OSINT]].

### Enterprise self-audit

An organisation can write findings about its own public exposure. Each finding still needs evidence and confidence. This practice trains the discipline without any risk to a third party. See [[Report-Writing]].

### A worked editing pass on a draft finding

A raw draft often contains several statements mixed together. Consider this sentence: "The lab is clearly running an old server that someone forgot to remove, as shown by the certificate and confirmed by the page." It contains a fact, an assessment, a motive, an overconfidence word, and a misuse of the word confirmed. An editing pass separates them.

The first pass extracts the observed material. The certificate log produced an entry with an identifier and a time. The page displayed a sentence with a URL and a time. Those are two source records, not a single fact. The analyst writes them as two lines with evidence IDs. See [[Source-Documentation-Reporting]].

The second pass checks corroboration. Do the two sources say the same thing? The log says a certificate was issued. The page says the service started in a certain year. Those are different claims. The word confirmed was wrong. The analyst removes it and writes "the log and the page address different claims". See [[Corroboration-Reporting]].

The third pass extracts the assessment. "The host is consistent with an old server" is a judgment about meaning. It moves to the assessment section with confidence and alternatives. The alternatives are a current service with an unusual configuration and a stale certificate. See [[Analytical-Assessments]].

The fourth pass handles the motive. "Someone forgot to remove it" has no evidence. It moves to open questions with the evidence that would answer it. The analyst does not delete it entirely, because it may guide future work. It is simply no longer a finding. See [[Limitations-Reporting]].

The fifth pass removes the dramatic word. "Clearly" becomes nothing. If the evidence supports the statement, the statement stands without it. If the evidence does not support it, the word was hiding a gap. Either way the edit improves the report.

The rewritten finding reads: "A certificate entry exists for the lab host (EV-001). A lab page states a start year (EV-002). Class: two observed facts from separate sources. Confidence high for the observations; the files and times are recorded. Limit: neither source establishes current service." That is less exciting and far more useful.

A second worked case involves a conflict. Source A says a value is 2019. Source B says 2021. The draft says "the correct date is 2019". The edit produces two source claims with their IDs, a note that the sources disagree, and a finding with low confidence. The analyst does not decide which source is correct without evidence. If a third source resolves it, the finding is updated with a dated revision. See [[Confidence-Assessment]].

A third case involves scope. The draft says "the whole domain is exposed". The collection examined two source types. The edit narrows the sentence to "two public source types show these host names". The word whole implied coverage that was never achieved. Narrowing the finding keeps it supported. See [[OSINT-Limitations]].

These passes share a principle. Editing a finding is not polishing prose. It is checking that each sentence has the right class, the right scope, and the right support. A plain sentence with a citation is better than a compelling sentence without one. See [[Report-Writing]].

### A short checklist for every finding

Read the finding aloud. Ask four questions. What was seen? Who said what? What do independent sources agree on? What is the judgment? If two answers appear in one sentence, split it. Then check that a citation follows the facts, a reason follows the confidence, and a limit follows the conclusion. A finding that survives this checklist is short, plain, and defensible.

### A short set of sentence patterns

Patterns help a beginner write consistent findings. They are not templates to copy word for word. Adapt the words to the evidence.

For an observed fact: "The public resolver returned this value at this UTC time (EV-003). Class: observed fact. Confidence high for the answer because the response was saved with a digest. Limit: the answer does not establish current service." See [[Evidence-Records]].

For a source claim: "The page states a start year (EV-002). Class: source claim. Reliability low because no author or publication date is shown. The claim is recorded, not endorsed." See [[Source-Reliability-Reporting]].

For a corroborated finding: "The host name appears in two independent public sources (EV-001, EV-003). Class: corroborated finding. Confidence moderate because the sources agree but show records rather than service." See [[Corroboration-Reporting]].

For an analytical assessment: "The pattern is consistent with a legacy test host. Alternatives: a current service with an unusual name, a stale certificate. Confidence low. Would change if a live response were observed." Keep this in the assessment section, not the findings section. See [[Analytical-Assessments]].

For an unverified assumption: "The owner may have forgotten the host." This does not go in findings. It goes in open questions with the evidence that would answer it. See [[Limitations-Reporting]].

Each pattern keeps four things visible. The statement is short. The citation is explicit. The class is named. The limit or reason follows. A reader can scan a list of findings and know where each one stands. That consistency is worth more than elegant prose.

A final habit is to read the findings section without the rest of the report. If any sentence is unclear on its own, rewrite it. A finding should not depend on a paragraph three sections earlier for its meaning. See [[Report-Writing]].

### Final review of findings

Before publication, read the findings section on its own. Each entry should answer a question. Each should cite an evidence ID. Each should name a class, a confidence with a reason, and a limit. If a sentence is unclear without the surrounding sections, rewrite it. See [[Report-Writing]].

Then search for dramatic words. Clearly, obviously, definitely, and proven usually hide a gap. Replace them with a reason or remove them. Search also for motive words such as intentional and careless. If the evidence does not support a motive, move the statement to open questions. See [[Analytical-Assessments]].

Finally, check scope. A finding that says the whole domain was examined when only two sources were used is overstated. Narrow the wording to match the evidence. See [[OSINT-Limitations]] and [[Limitations-Reporting]].

## Common Mistakes

- Writing an assertion with no evidence citation.
- Mixing a source claim and a judgment in one sentence.
- Giving a confidence level without a reason.
- Omitting limits to make the finding sound stronger.
- Using words such as malicious without evidence for them.
- Treating a reputation flag as proof.
- Hiding a conflict between sources.
- Moving an assumption into the findings section.

## Key Takeaways

1. A finding has an answer, evidence IDs, confidence with reason, and limits.
2. Keep the five statement classes separate in every sentence.
3. Match the scope of the finding to the scope of the evidence.
4. Split any sentence that mixes a fact with an assessment.
5. Put unverified assumptions in open questions, never in findings.

## References

- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [FM 2-22.3 — Human Intelligence Collector Operations](https://irp.fas.org/doddir/army/fm2-22-3.pdf) — US Army. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
