---
title: Information vs Intelligence
aliases:
  - Data Information Intelligence
  - From Information to Intelligence
tags:
  - osint
  - fundamentals
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Information vs Intelligence

> [!info]+ Key idea
>
> Information is collected material with context. Intelligence is a verified, analysed conclusion that answers a question and states confidence. Collection alone never produces intelligence.

This note explains the transformation from raw data to a usable finding. It uses an owned lab domain and synthetic records.

## Fundamentals

### A three-level model

- Data: isolated values. An address, a date, a string.
- Information: data with context. A name observed in a public record at a given time.
- Intelligence: a conclusion that answers a requirement, supported by evidence, with confidence and limits.

The levels are not about volume. A huge collection of data can still be information only. A single well-supported finding can be intelligence.

### What changes at each step

Data becomes information when a researcher records context: where it came from, when it was seen, and what it refers to.

Information becomes intelligence when a researcher tests it, compares it with other information, interprets it against a question, and states how sure the conclusion is.

The first step needs careful recording. The second step needs judgment.

### A worked chain

Data: the string `osint-lab.example`.
Information: the string appears in a public certificate observed on 2026-11-27.
Corroborated information: the same string appears in a public DNS answer on the same day.
Intelligence: "One public lab name was present in two independent public records on 2026-11-27; confidence high for publication, unknown for current service operation."

The final sentence answers a question, cites evidence, and states a limit. That is intelligence.

### Why the distinction matters

Reports often fail because they present information as intelligence. A list of search results is not an answer. A table of addresses is not a conclusion. Readers need a statement of meaning and strength.

The distinction also protects honesty. It is easy to overstate what a record proves. Naming the level forces the writer to say whether the item is raw, contextualised, or analysed.

## Technical Internals

### The transformation pipeline

```mermaid
flowchart TD
  D["Raw values"] --> C["Add source and time"]
  C --> I["Information records"]
  I --> V["Verify and corroborate"]
  V --> A["Interpret against requirement"]
  A --> L["State confidence and limits"]
  L --> R["Intelligence finding"]
```

Each arrow is a transformation that can fail. Missing context breaks the first arrow. Missing verification breaks the second. Missing interpretation breaks the third. Missing limits breaks the fourth.

### Context fields

A record becomes information when it carries these fields: source identifier, URL or query, observation time, observer, source type, and the exact claim. Add a hash when a file is stored. These fields are described in [[Source-Documentation]] and [[Evidence-Preservation-OSINT]].

### Processing versus analysis

Processing turns raw input into records: extracting fields, normalising dates, translating text, or computing hashes. Processing is mechanical and can be automated.

Analysis interprets records: choosing which claims matter, weighing sources, forming alternatives, and reaching a conclusion. Analysis is human work. Confusing the two leads to reports that are tidy but shallow.

### Value density

Collection often produces low-value material. Many pages repeat the same claim. Many records are irrelevant to the requirement. Processing filters them. Analysis decides what the remainder means. A useful measure is how many collected items actually support a finding.

## Verification and Analysis

### Testing the transformation

Ask four questions about a proposed finding.

1. Does it answer the stated requirement?
2. Can every part be traced to a record?
3. Were sources verified and corroborated where needed?
4. Are confidence and limits stated?

A finding that fails any question stays information.

### Common overstatements

- "The address belongs to the organisation." The record may only show allocation, not use.
- "The page proves the service is active." The page may be archived.
- "The name is owned by the company." Registration may be redacted or handled by a reseller.
- "No result means no exposure." The search may have been narrow.

Rewrite each as an observation with a limit.

### Alternative explanations

Intelligence resists a single easy story. For each important finding, write one alternative explanation and the reason it was rejected or kept open. This is the habit that separates analysis from summary.

### Confidence as part of the product

A conclusion without confidence is incomplete. Confidence is not decoration. It tells a decision maker how much weight to give the finding. Use a defined scale and keep the reason short. See [[Confidence-Levels]].

## Practical Implementation

### Transforming a record in Python

Objective: turn a raw string into an information record, then into a finding with confidence and limits.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic values.

```python
from dataclasses import dataclass
from datetime import datetime, timezone

@dataclass(frozen=True)
class InformationRecord:
    value: str
    source: str
    observed_utc: str
    claim: str

@dataclass(frozen=True)
class Finding:
    statement: str
    evidence_ids: tuple[str, ...]
    confidence: str
    limitation: str

raw_value = "osint-lab.example"
record = InformationRecord(
    value=raw_value,
    source="public DNS answer",
    observed_utc=datetime(2026, 11, 27, 10, 0, tzinfo=timezone.utc).isoformat(),
    claim="the name resolved to a lab address",
)
finding = Finding(
    statement="One public lab name was observed in a DNS record",
    evidence_ids=("SR-001", "SR-002"),
    confidence="high for publication",
    limitation="does not prove the service is active",
)

print(record)
print(finding)
```

Key functions: `InformationRecord` adds context to a raw value. `Finding` adds interpretation, evidence links, confidence, and a limitation. The two types are separate because the jobs are separate.

Expected output: two dataclass representations showing the fields above. Output is illustrative; code validation is NOT_TESTED.

Common errors: putting a claim into a finding without an evidence identifier. Limits: the script cannot assess whether the statement is true. It enforces structure only.

### A finding statement template

```text
Finding: One public lab name was observed in two source types on 2026-11-27.
Requirement: IR-01
Evidence: SR-001 certificate log, SR-002 public DNS
Confidence: High for publication, unknown for current operation
Limitation: Publication does not show that a service is running.
Alternative: A name may be certified or registered without being used.
```

Explain the fields: Requirement links the finding to a question. Evidence lists source records. Limitation and Alternative keep uncertainty visible. A reader can judge the finding without reading the whole report.

## Advanced Practice

### Production workflows

Teams often separate collectors, processors, and analysts. Each hands a defined object to the next stage. Collectors produce source records. Processors normalise and index them. Analysts produce findings. This division keeps roles clear and makes review easier.

### Automation limits

Automation is strong at processing and weak at intelligence. A script can extract fields from a thousand records. It cannot decide which of them matters to a decision maker. Do not call automated output intelligence until a person has interpreted it and stated confidence.

### OPSEC and privacy

Findings can expose what an organisation knows about its own exposure. Keep them inside the authorised team. Do not include personal data about private individuals. If a source contains such data, record only the system-level fact.

### Enterprise self-audit

An organisation can turn its own public data into intelligence by asking a decision question: "which published details should we change?" The answer combines records, verification, and a recommendation. This is the clearest example of information becoming intelligence.

### Research findings

Analytic training emphasises that evidence does not speak for itself. The analyst supplies the question and the frame. Two analysts can read the same records and reach different conclusions. Writing the interpretation, confidence, and alternatives makes those differences visible and reviewable.

## Common Mistakes

- Presenting a list of links as a report.
- Skipping source context.
- Treating processing as analysis.
- Reporting a conclusion without confidence.
- Hiding limitations to sound decisive.
- Letting a tool write conclusions without review.

## Key Takeaways

1. Data plus context becomes information.
2. Information plus verification, interpretation, confidence, and limits becomes intelligence.
3. Processing is mechanical; analysis is human.
4. Volume does not create intelligence.
5. A finding without confidence and limits is unfinished.

## Following One Item Through Every Level

This walkthrough takes a single invented value from data to intelligence. It shows exactly what is added at each step. No live source is used.

### Level one: data

The value is the string `osint-lab.example`. At this level it has no context. It could be a domain, a username, or a line in a document. Nothing can be concluded from it. Writing it in a report without context is not useful.

### Level two: information

Add four things: where the string came from, when it was seen, who saw it, and what it meant in that source. The result is a record. "A public certificate log listed this string as a name in a certificate, observed on 2026-11-27 by lab-student." The value is now information. It is still not intelligence. It answers no question and makes no judgment.

Add a source identifier, such as `SR-001`. The identifier lets a reader find the record later. Without it, the sentence is only a claim in a report.

### Level three: processed information

Processing adds mechanical transformations. The trailing dot is removed. Letter case is folded. The certificate's own dates are extracted. The value is compared with another record. Processing is repeatable and can be automated. It still does not decide what anything means.

A common error is to stop here and call the output intelligence. A normalised dataset is a tidy set of information. It is not an answer.

### Level four: verification and correlation

Check whether the source is original and dated. Check whether a second source has a different upstream. The DNS answer agrees on the exact name and the same day. Mark the records as related through the name, and mark the two claims as separate: one about issuance, one about mapping. Record an alternative: DNS may have been configured from the same certificate data.

### Level five: interpretation

Now ask the requirement. The requirement was which names were published on 2026-11-27. The answer is one name, supported by two records. Interpret the alternative. It does not change the answer about publication; it limits what can be said about independence of origin.

### Level six: intelligence

Write the final statement with all four parts.

```text
Finding: One lab name was published in two public source types on 2026-11-27.
Requirement: IR-01
Evidence: SR-001 certificate log, SR-002 public DNS
Confidence: High for publication; unknown for current operation
Alternative: DNS may share configuration origin with the certificate
Limit: No active check was authorised outside the lab
```

This statement is intelligence. It answers a question, traces to records, states confidence, and keeps a limit visible. A reader can accept or challenge it without guessing.

### What was added at each arrow

| Step | Added | Automated |
|---|---|---|
| Data to information | Source, time, observer, meaning | Partly |
| Information to processed | Normalisation, extraction, comparison | Yes |
| Processed to verified | Reliability, upstream, alternatives | No |
| Verified to intelligence | Answer, confidence, limits | No |

The table answers a common question. Automation is strong in the middle rows and weak at both ends. The first row needs human context; the last two need human judgment.

### Applying the model to a second case

Take a reputation flag on an address. Data: the flag value. Information: the source, time, and the source's own description. Processed: the flag joined with a DNS answer for the lab name. Verification: the flag source is original for its assessment, but the address is shared and the assessment cannot be inspected. Interpretation: the flag is a lead about infrastructure, not a claim about the lab. Intelligence: "A public source flagged this address on this date; the address is shared, so no conclusion about the lab is supported." A large amount of raw material produces a small, honest answer. That is normal.

## Questions Beginners Ask

Where does a screenshot sit? It is data until you record where and when it was displayed and what it shows. Then it is information. It becomes intelligence only when it supports an answer.

Is a long report more intelligent? No. Length is not a measure. A short answer with clear evidence is better than a long list of unverified pages.

Can a single record be intelligence? Yes, if the requirement is narrow and the record is authoritative. "The record existed on this date" can answer a question completely.

Why separate processing from analysis? Because it shows which steps a tool can do. A tool that normalises data has not analysed it.

Can intelligence be wrong? Yes. Confidence states the risk. A finding can be high confidence and still be overturned by new evidence.

Does uncertainty make a finding useless? No. A limited finding is often the most useful kind, because a reader knows how far it extends.

Who writes the interpretation? The person responsible for the report. A tool can draft text, but a human must own the claim.

## Practice Exercises

1. Take one invented value and write it at all three levels: data, information, intelligence.
2. Mark which steps in a short workflow can be automated and which need a human. Give one reason per step.
3. Rewrite an overstated finding so that its confidence and limit match the evidence.

Invent all values. Do not collect live data.

## Recognising the Levels in Real Notes

Students often write notes that mix the three levels in one paragraph. This section shows how to separate them after the fact.

Take a note that reads: "The lab domain appears online, the certificate shows a name, the address is shared, so the lab is probably exposed and someone should fix it." Four different things are happening here.

"The lab domain appears online" is a vague claim with no source. Remove it or replace it with an observation.

"The certificate shows a name" is information if the note also says where and when. Add a source identifier and a timestamp.

"The address is shared" is an interpretation of a record. It belongs in the verification part, with the reason that shared hosting exists.

"So the lab is probably exposed and someone should fix it" is a conclusion plus a recommendation. It needs a requirement, confidence, a limit, and a named decision maker.

Rewrite the note as three lines. Line one: information records with identifiers. Line two: verified findings with confidence. Line three: conclusion answering the requirement with a limit. A recommendation goes in a separate line because it depends on the owner's criteria, not on the evidence alone.

### What a Reviewer Should See

A reviewer should be able to mark each sentence of a report as information, finding, conclusion, or recommendation. If a sentence cannot be marked, it is probably vague. If a conclusion appears before the findings that support it, reorder the report.

This test is useful in short reports too. A one-page note can still have the four layers. The layers may be one sentence each: one observation, one finding, one conclusion, one action. The point is not length. It is that a reader knows which sentence is evidence and which is judgment.

### A Note on Recommendations

A recommendation is not intelligence. It is a proposal for action that uses intelligence plus values. "Reduce the published detail" is a recommendation. It depends on the owner's tolerance for exposure, which is not in the public records. Keep recommendations in their own section and attribute them to the writer, not to the evidence.

### Practice Pattern

Write three columns in your notebook: observed, assessed, proposed. Put every line from a session into one column. At the end, read the observed column and check that each line has a source. Read the assessed column and check that each line points to observed lines. Read the proposed column and check that it follows from the assessed lines. This simple sort catches most overstatements before a report is written.

## Why the Distinction Protects the Reader

A reader who cannot tell evidence from judgment has no way to disagree precisely. If a report mixes them, the only options are to accept everything or reject everything. Separate layers let a reader accept the observations and question the conclusion. That is how trust is built in technical work.

The separation also protects the writer. When a conclusion is challenged, the writer can point to the records and to the reasoning. If the records are sound, the argument can focus on interpretation. If the records are weak, the writer knows where to fix the work.

Make the layers visible with labels. Use "observed", "assessed", and "proposed" in notes. Use "finding", "conclusion", and "recommendation" in reports. The words cost nothing and remove ambiguity.

## Closing Note

The three levels are a tool for clean thinking. When a sentence feels confusing, ask which level it belongs to. If it mixes data with judgment, split it. Most unclear reports become clear after that one question.

Keep the layers visible in every artefact, from a one-page lab note to a full report. A reader who can see the boundary between observation and interpretation will trust the conclusion more, not less.

Keep a short list of the claims you set aside as out of scope. It shows that you noticed them and chose not to act. A list of exclusions is part of good analysis, because it explains what the report does not cover.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
