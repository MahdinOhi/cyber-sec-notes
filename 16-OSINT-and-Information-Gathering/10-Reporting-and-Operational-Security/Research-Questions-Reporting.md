---
title: "Research Questions in OSINT Reporting"
aliases:
  - Research Questions (Reporting)
  - Question Design for OSINT Reports
tags:
  - osint
  - reporting
  - planning
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Research Questions in OSINT Reporting

> [!info]+ Key idea
>
> A research question decides what the report will answer, which sources are relevant, and what evidence counts. Write it as a neutral, bounded, answerable question before you collect anything.

This note explains how to design questions for an open-source investigation. It builds on [[Research-Questions]] and [[Investigation-Planning-Reporting]]. It uses public and owned examples only. It does not ask the reader to investigate private people.

A good question is the cheapest quality control in the whole workflow. It prevents scope creep, reduces irrelevant collection, and makes the limitations section short and honest.

## Fundamentals

### What a research question is

A research question is a sentence that states exactly what the investigation will try to find out. It is not a topic. "Domain security" is a topic. "Which host names appear in public certificate records for my lab domain?" is a question.

A question has a subject, a property, and a boundary. The subject is what you examine. The property is what you want to know about it. The boundary says when the answer is complete. For the example, the subject is the lab domain, the property is the set of public host names, and the boundary is the source type and the time of observation.

### Why neutrality matters

A neutral question does not assume the answer. "Prove that this domain is insecure" assumes insecurity. "What public exposure does this domain show?" leaves the answer open. The second version lets the evidence lead.

Neutral questions also protect the reader. A report that begins with a preferred answer often selects evidence to fit it. That is confirmation bias, and it is one of the most common failures in analysis. See [[False-Information-and-Disinformation]] and [[Analytical-Assessments]].

### Characteristics of a good question

A useful OSINT question has five characteristics.

1. Specific. It names a subject and a property.
2. Answerable with public material. It does not require a login, a subpoena, or a private account.
3. Bounded. It names a time, a source type, or a scope.
4. Neutral. It does not contain the expected answer.
5. Useful. The answer changes a decision or a understanding.

If a question fails the second test, it does not belong in an OSINT report. It belongs to another collection discipline. See [[Information-vs-Intelligence]] and [[OSINT-Limitations]].

### Question types

Three types of question cover most beginner work.

- Factual questions ask for a value that exists in a record. "What IP address appears in this public DNS record?" Factual questions are easy to verify and form the base layer of a report.
- Comparative questions ask how two things relate. "Do two sources report the same host name?" Comparative questions produce corroboration and conflict.
- Explanatory questions ask why or how. "Why might a certificate exist for a host that does not resolve?" Explanatory questions produce assessments and carry the most uncertainty.

A report usually contains all three. The factual layer supports the comparative layer, and the comparative layer supports the explanatory layer. Confusing the layers is a common error. An explanatory answer must never be written as a fact.

### A small example

Suppose you own a lab domain. A vague interest is "who is interested in my domain?" That question cannot be answered with public sources and risks drifting toward private individuals. A better set of questions is:

1. Which host names appear for the domain in public certificate records?
2. Which host names appear for the domain in public DNS?
3. Do the two sets disagree, and if so, which names appear in only one set?

These are factual and comparative. They are answerable, bounded, and neutral. They do not touch a person.

## Technical Internals

### Decomposing a main question

A main question often needs decomposition. The technique is to ask what information would be required to answer it, then turn each requirement into a sub-question.

For the question "Is this public host name still in use?", the required information might be: a current DNS answer, a current certificate, a recent archive capture, and a recent public mention. Each becomes a sub-question. The main question is answered only after the sub-questions are reviewed together.

Decomposition has a useful side effect. It exposes missing sources early. If no public source can show current use, the main question must be narrowed to "What public records mention this name?" That is a smaller but honest question.

### Question to source mapping

Every sub-question should map to at least one source type. Write the mapping as a table.

| Sub-question | Source type | What it can prove | What it cannot prove |
|---|---|---|---|
| Which names appear in certificates? | Certificate log | A certificate was issued | The host is live now |
| Which names appear in DNS? | Public DNS | A record existed at query time | Ownership or intent |
| Do sources agree? | Evidence table | Agreement between records | That either record is true |

The last two columns matter for reporting. They force the researcher to state the limit at the same time as the question. See [[Source-Documentation-Reporting]].

### Hypotheses and competing explanations

A hypothesis is a tentative answer. It is not a belief. Write it in a way that evidence can refute it. "The name appears in a certificate log" is a hypothesis. "The attackers own this host" is not a neutral hypothesis and it introduces an unsupported actor.

Competing explanations are alternative hypotheses. For a host name in a certificate, alternatives include a current production host, an old certificate, a shared certificate, and a test system. Listing them before analysis makes the later assessment fairer. See [[Analytical-Assessments]].

### Question identifiers

Give every question a stable identifier, such as Q1, Q1.1, and Q1.2. Use those identifiers in the evidence table and in the report. A reader can then trace each finding back to the question it answers. This is simple and powerful. It also makes gaps visible: a question with no linked evidence is unfinished.

### The question refinement loop

```mermaid
flowchart TD
  A["Vague interest"] --> B["Neutral main question"]
  B --> C["Sub-questions with IDs"]
  C --> D["Source mapping"]
  D --> E{"Answerable with public sources"}
  E -->|No| F["Narrow or rephrase"]
  F --> C
  E -->|Yes| G["Collect evidence"]
  G --> H["Review answers"]
  H --> I{"New question"}
  I -->|Yes| C
  I -->|No| J["Findings"]
```

The loop shows that refinement is normal. A question that fails the answerability test is narrowed, not abandoned. A new question found during collection is added with a new identifier and a dated note. The final report should match the current question set.

## Verification and Analysis

### Testing question quality

Before collection, apply a short test to each question.

1. Can it be answered without private data or a credential?
2. Does it name a subject and a property?
3. Does it have a boundary such as a source type or time window?
4. Could a reasonable reader disagree about what it asks? If yes, rewrite it.
5. Does it contain a preferred answer? If yes, rewrite it.

A question that passes this test will produce evidence that can be classified. A question that fails it will produce material that is hard to cite.

### Detecting loaded and leading questions

A leading question contains its answer. "How much damage did the misconfiguration cause?" assumes both a misconfiguration and damage. The neutral version is: "What does public evidence show about this configuration and its exposure?" Loaded questions are common in security reporting because incident language is often dramatic. Calm language is more accurate.

Another trap is the double question. "Who owns the domain and where is it hosted?" contains two questions. Split them so each can be answered and cited separately.

### Answerability and gaps

Some questions cannot be answered with public sources. When that happens, record the gap instead of guessing. A gap becomes a limitation in the report. For example, "We could not determine current use because no public source shows live service." This is a stronger statement than an unsupported answer. See [[Limitations-Reporting]].

### From answers to evidence classes

When evidence arrives, keep the answer separate from the statement type. A DNS answer is an observed fact about what a resolver returned. A page statement is a source claim. Two independent records agreeing is a corroborated finding. A judgment about likely use is an analytical assessment. A guess with no support is an unverified assumption and must not be reported as an answer. See [[Evidence-Records]] and [[Findings-Writing]].

A question can be answered at different levels. "Which names appear?" has a factual answer. "Why do they appear?" has only an assessment. Do not let the second answer borrow certainty from the first.

### Avoiding scope creep

Scope creep happens when each answer suggests a more interesting question. It is natural, but it can turn a small audit into an unbounded investigation. Use the plan's stop condition. A new question is added only if it serves the original purpose or the scope is formally extended and dated. See [[Investigation-Planning-Reporting]].

## Practical Implementation

### Build a question registry

Objective: store questions with identifiers, type, and source mapping in a structured file.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, field
import json

@dataclass
class Question:
    qid: str
    text: str
    qtype: str
    sources: list[str]
    answerable: bool = True
    notes: str = ""

@dataclass
class Registry:
    questions: list[Question] = field(default_factory=list)

    def to_json(self) -> str:
        return json.dumps([q.__dict__ for q in self.questions], indent=2, sort_keys=True)

    def gaps(self) -> list[str]:
        return [q.qid for q in self.questions if not q.answerable or not q.sources]

registry = Registry([
    Question("Q1", "Which host names appear in certificate records for my lab domain?", "factual", ["certificate log"]),
    Question("Q1.1", "Which host names appear in public DNS?", "factual", ["public DNS"]),
    Question("Q1.2", "Do the two sets disagree?", "comparative", ["evidence table"]),
    Question("Q2", "Who owns the hosting account?", "explanatory", [], answerable=False, notes="Not public"),
])
print(registry.to_json())
print("GAPS:", registry.gaps())
```

Key functions: `dataclass` stores each question, `gaps` returns questions that lack a source or are not answerable, and `json.dumps` makes a stable file. The `answerable=False` example shows how an out-of-scope question is recorded honestly instead of silently dropped.

Input: the literal questions above. Output: a JSON registry and a gap list. Code validation for this example is NOT_TESTED in this environment.

Common errors: marking an unanswerable question as answerable to make the gap list empty, and forgetting to give a question a stable identifier. Limit: the registry does not judge whether a question is neutral. That still needs a human read.

### Export a question table to CSV

Objective: produce a table that can be pasted into a plan.

```python
import csv
from io import StringIO

rows = [
    ["Q1", "factual", "Which names appear in certificates?", "certificate log"],
    ["Q1.1", "factual", "Which names appear in DNS?", "public DNS"],
]
buffer = StringIO()
writer = csv.writer(buffer)
writer.writerow(["qid", "type", "question", "source"])
writer.writerows(rows)
print(buffer.getvalue())
```

The `csv.writer` line writes a header and then the data. `StringIO` keeps the result in memory. A real script writes to a file and hashes it. See [[Hashing-Collected-Files]].

### Check for loaded wording

Objective: flag questions that contain warning words.

```python
LOADED = ["prove", "obviously", "clearly", "malicious", "damage"]
for q in ["Prove the domain is malicious", "Which names appear in DNS?"]:
    hits = [w for w in LOADED if w in q.lower()]
    print(q, "=>", hits or "neutral wording")
```

This is a simple helper, not a judgment. It catches common dramatic words. A human must still read the question. Limit: it can flag a legitimate use of the word malicious in a report about reputation indicators, so review every hit.

## Advanced Practice

### Question trees and hypothesis testing

Advanced investigations use a tree of questions and competing hypotheses. Each branch records what evidence would support it and what would refute it. This structure prevents a single result from becoming the whole conclusion. It also helps when a source disappears, because the branch shows which other sources could answer the same question.

### Ranking questions by value

Not all questions deserve equal effort. Rank them by decision value and by cost. A question whose answer changes the report is high value. A question that needs many sources for a small detail is high cost. Answer high-value, low-cost questions first. This is a practical form of the priority information requirement idea described in [[Investigation-Planning-Reporting]].

### Question drift across a series of reports

When a series of reports covers the same subject, questions should stay stable so results can be compared. If wording changes, record the change and explain it. A comparison across reports is only valid when the questions and methods match.

### Automation limits

Scripts can store, number, and check questions. They cannot tell whether a question is worth asking. Search tools also change what is answerable. A question that was answerable through one provider last year may not be answerable today. Record the provider and the date with each answer. See [[Tool-Maintenance-Status]].

### Operational security and privacy

Question text can reveal the direction of an investigation. Store the registry in an access-controlled folder and use a research identity separate from personal accounts. Do not write questions that target a private person, even as a hypothetical exercise. See [[Investigator-OPSEC]] and [[Privacy-Protection-OSINT]].

### Enterprise self-audit

An organisation can use question design for a defensive review of its own public exposure. The questions are bounded by owned assets. The answers produce a report that needs no permission beyond ownership. This is the safest way to practise.

### A worked rewrite of three questions

A rewrite shows the difference between a vague interest and a report-ready question. The starting interest is "domain exposure". It names a topic and nothing else. The analyst rewrites it into three questions.

The first rewrite is factual. "Which host names appear in public certificate records for my owned lab domain?" It names a subject, a property, a source type, and a boundary. It is answerable with public material. It does not assume an answer. See [[Evidence-Records]].

The second rewrite is comparative. "Do the host names in the certificate source agree with the host names in public DNS?" It asks about agreement between two source types. It can produce a corroborated finding or a documented conflict. It does not ask the analyst to guess why they differ. See [[Corroboration-Reporting]].

The third rewrite is explanatory. "What plausible explanations account for a name that appears in certificates but not in DNS?" It is deliberately worded with the word plausible. The answer will be an assessment with confidence, not a fact. The analyst writes the alternatives before collecting. See [[Analytical-Assessments]].

The analyst then gives each question an identifier and maps it to sources. Q1 maps to a certificate log. Q2 maps to the two evidence sets. Q3 maps to reasoning about the records. Each mapping goes into the collection matrix. A question with no mapping is marked as a gap. See [[Investigation-Planning-Reporting]].

A second rewrite involves an unanswerable question. "Who runs the host?" cannot be answered from public records in this case. The analyst does not delete it. They mark it answerable false and write the reason. It becomes a limitation in the report. See [[Limitations-Reporting]].

A third rewrite involves drift. During collection the analyst wants to ask about a person whose name appears in a host string. That question targets a private individual and is outside scope. The analyst records the impulse as a scope note and does not pursue it. See [[Privacy-Protection-OSINT]] and [[Legal-and-Ethical-Boundaries]].

These rewrites lead to a habit. Write the question, then test it against five criteria: specific, answerable with public material, bounded, neutral, useful. Rewrite until it passes. The time spent here saves hours of unfocused collection. See [[Research-Questions]] and [[Report-Writing]].

### Final review of the question set

Read the question set once more before collection. Each question should have an identifier, a single idea, a boundary, and a mapping to at least one source. Questions that cannot be answered with public material should be marked as gaps. Questions that contain a preferred answer should be rewritten. A question set that passes this review keeps collection focused.

Then check the relationships between questions. Sub-questions should support the main question. No sub-question should ask for private data. If a new question appears during collection, give it a new identifier and a dated note. Do not quietly replace an old question, because a reader comparing reports needs stable wording.

Store the question set with the plan and hash the file. The report should cite the same identifiers. A reader can then trace a finding back to the exact question it answers. That chain is small but it makes the report auditable. See [[Investigation-Planning-Reporting]] and [[Findings-Writing]].

## Common Mistakes

- Writing a topic instead of a question.
- Asking a question that needs private data.
- Using a leading or loaded question.
- Combining two questions into one sentence.
- Forgetting to give questions stable identifiers.
- Dropping unanswerable questions instead of recording them as gaps.
- Letting new questions expand scope without a dated change.
- Reporting an explanatory answer as a fact.

## Key Takeaways

1. A good question is specific, answerable with public material, bounded, neutral, and useful.
2. Break the main question into sub-questions and map each to a source type.
3. Give questions stable identifiers and link findings back to them.
4. Record unanswerable questions as gaps, not as guesses.
5. Keep explanations at the assessment level and never promote them to facts.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — csv](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
