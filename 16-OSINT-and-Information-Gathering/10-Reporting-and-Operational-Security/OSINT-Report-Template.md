---
title: "OSINT Report Template"
aliases:
  - OSINT Report Template
  - Reusable OSINT Report
tags:
  - osint
  - reporting
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OSINT Report Template

> [!info]+ Key idea
>
> This template gives a reusable structure for an OSINT report. Copy it, fill every section from evidence records, and keep the labels for facts, claims, corroborated findings, assessments, and assumptions.

This note is a working template. It does not describe a real investigation. All values shown are placeholders or synthetic examples for a lab domain. Use it with [[Report-Writing]], [[Investigation-Planning-Reporting]], and [[Evidence-Records]].

> [!warning]+ Fill from records
>
> Never complete this template from memory. Every finding must cite an evidence ID from your register. Every confidence level must have a reason. Delete placeholders before sharing the report.

## Fundamentals

### How to use the template

Copy the template in the Practical Implementation section into a new note. Replace each bracketed placeholder with a value from your records. If a section does not apply, write "Not applicable" and give the reason. Do not delete the section silently, because a reader may expect it.

Keep the section order. It follows the logic of the work: question, scope, method, evidence, findings, assessments, limitations, appendices, and references. See [[Report-Writing]].

### What the template guarantees

The template guarantees that five things are present. First, a research question with an identifier. Second, a scope with forbidden actions and a stop condition. Third, a method that names source types. Fourth, findings with evidence IDs, confidence, and limits. Fifth, limitations and appendices.

It does not guarantee accuracy. Accuracy comes from collection and verification habits described in earlier notes. See [[Source-Documentation-Reporting]] and [[Corroboration-Reporting]].

### Placeholder conventions

Text in square brackets is a placeholder. For example, `[TARGET]` means the exact target string. Replace it with the owned or authorised target. Text such as `[YYYY-MM-DDTHH:MM:SS+00:00]` means a UTC timestamp in RFC 3339 style. See [[URL-and-Timestamp-Records]].

Do not leave a placeholder in a shared report. A leftover bracket is a sign that the report was not reviewed.

## Technical Internals

### Section fields and their sources

Each field in the template comes from a specific record type. Knowing the source of a field prevents invented values.

| Template field | Comes from |
|---|---|
| Research question | Question registry with a stable ID |
| Scope | Investigation plan in [[Investigation-Planning-Reporting]] |
| Source list | Source registry in [[Source-Documentation-Reporting]] |
| Evidence table | Evidence register in [[Evidence-Records]] |
| Confidence and reason | Confidence rule set in [[Confidence-Assessment]] |
| Assessments | Analysis register in [[Analytical-Assessments]] |
| Limitations | Limitations register in [[Limitations-Reporting]] |
| Digests | Hash manifest in [[Hashing-Collected-Files]] |

### Generated versus handwritten parts

Tables should be generated from structured files. Prose should be written by the analyst. Mixing the two by hand creates drift. When you regenerate a table, replace the whole table rather than editing individual cells. See [[Report-Writing]] for a Python example.

### Integrity of the template output

After filling the template, save the report and hash the file. Record the version and date. If the report is regenerated, keep the old version and add a change note. See [[Hashing-Collected-Files]] and [[Investigation-Planning-Reporting]].

### The template flow

```mermaid
flowchart TD
  A["Copy template"] --> B["Fill question and scope"]
  B --> C["Import source and evidence tables"]
  C --> D["Write findings with confidence"]
  D --> E["Write assessments and limits"]
  E --> F["Add references"]
  F --> G["Remove placeholders"]
  G --> H["Hash and store report"]
```

The flow ends with hashing and storage. A report that is not stored under a retention rule may be lost or kept too long. See [[Data-Retention-OSINT]].

## Verification and Analysis

### Checks before sharing

Run these checks on a filled template.

1. No square bracket placeholders remain.
2. Every finding cites at least one evidence ID.
3. Every evidence ID exists in the evidence table.
4. Every confidence level has a reason.
5. Assessments are in their own section.
6. Unverified assumptions appear only under open questions.
7. Limitations are linked to findings or questions.
8. References are real sources with access dates.
9. No private individual is identified.
10. The report is stored under the retention rule.

### Class discipline in the template

The findings section must contain only statements that are supported. The assessments section contains interpretation. The open questions section contains assumptions and unanswered questions. Keeping three separate sections makes class mixing much harder. See [[Findings-Writing]] and [[Analytical-Assessments]].

### Handling a section that does not apply

Write "Not applicable" with a reason. For example, "No conflicts were found between independent sources." This is different from leaving the section blank. A reader can see that you considered it.

## Practical Implementation

### The reusable template

Objective: provide a complete markdown skeleton that can be copied into a new note.

Dependencies: none. This is a text template, not executable code.

```markdown
# OSINT Report: [TITLE]

Generated: [YYYY-MM-DDTHH:MM:SS+00:00]
Version: [N]
Author role: [ROLE, NOT PERSONAL IDENTITY]
Report hash: [SHA-256 OF SAVED FILE]

> [!info]+ Key idea
>
> [One or two sentences stating the answer and the overall confidence.]

## Research Question

- Question ID: [Q1]
- Question: [NEUTRAL BOUNDED QUESTION]
- Purpose: [WHY THE ANSWER MATTERS]

## Scope

- Target: [EXACT AUTHORISED TARGET]
- Allowed activity: [PASSIVE COLLECTION FROM NAMED SOURCE TYPES]
- Forbidden activity: [NO ACTIVE SCANNING, NO PRIVATE DATA, NO IMPERSONATION]
- Stop condition: [WHEN WORK STOPS]

## Method and Sources

- Method: [PASSIVE OR DIRECT, WITH LIMITS]
- Source types: [LIST OF SOURCE TYPES]
- Tools and versions: [TOOL NAME AND VERSION IF USED]
- Collection window: [START UTC TO END UTC]

## Findings

- [STATEMENT] ([EVIDENCE IDs]). Class: [OBSERVED FACT / SOURCE CLAIM /
  CORROBORATED FINDING]. Confidence: [LEVEL], because [REASON].
  Limit: [WHAT THE EVIDENCE DOES NOT ESTABLISH].

## Analytical Assessments

- Assessment [A-001]: [INTERPRETATION]. Alternatives considered:
  [ALT ONE]; [ALT TWO]. Best fit reason: [REASON]. Confidence: [LEVEL].
  Would change if: [DISCONFIRMING EVIDENCE].

## Limitations

- [TYPE] ([L-ID]): [SPECIFIC LIMIT]. Affects [FINDING OR QUESTION ID].
  Effect: [CONSEQUENCE].

## Open Questions

- [QUESTION]. Evidence that would answer it: [SOURCE OR METHOD].
  Status: [UNVERIFIED ASSUMPTION OR UNANSWERED QUESTION].

## Appendix A: Source Records

| ID | Type | Publisher | URL or locator | Observed UTC | Reliability | Reason |
|---|---|---|---|---|---|---|

## Appendix B: Evidence Records

| ID | Source ID | Method | Observed UTC | Class | File | SHA-256 |
|---|---|---|---|---|---|---|

## Appendix C: Corroboration

| Claim | Primary | Supporting | Independence reason | Relation |
|---|---|---|---|---|

## References

- [TITLE] — [ORGANISATION]. [DATE OR VERSION]. [URL]. Accessed [DATE].
```

The sections are deliberately short. A long paragraph in a template invites filler. Add detail in the report itself, not in the skeleton.

### Fill a small synthetic example

The following shows how one finding looks when filled for a lab domain. It is illustrative and uses no real captured data.

```markdown
- Two host names appear in both a certificate log and public DNS
  (EV-001, EV-003). Class: corroborated finding. Confidence: moderate,
  because the sources are independent but show records rather than live
  service. Limit: no source establishes current service or ownership.
```

Notice the four parts in one entry: statement, citation, class, confidence with reason, and limit. Copy this shape for every finding.

### Store the template as a file

Objective: keep a plain text copy that can be versioned.

```python
from pathlib import Path
import hashlib

path = Path.home() / "osint-lab" / "report-template.md"
path.write_text("# OSINT Report: [TITLE]\n", encoding="utf-8")
print(hashlib.sha256(path.read_bytes()).hexdigest())
```

This writes only a stub so the example stays short. A real workspace stores the full template. The hash lets you detect an accidental edit to the template. See [[Hashing-Collected-Files]].

## Advanced Practice

### Specialised variants

Keep variants for recurring work. A domain audit variant may add a section for DNS and certificate records. An image verification variant may add a section for EXIF tags and reverse search results. Keep the core sections unchanged so readers can navigate between reports. See [[Timeline-Creation-OSINT]] and [[Screenshots-OSINT]].

### Machine-readable annex

For large reports, keep a JSON annex with the same records as the tables. Generate the tables from the JSON. This ensures that the human-readable report and the machine-readable data agree. See [[Evidence-Records]] for a register structure.

### Handling markings and distribution

If an organisation uses handling markings, place them at the top of the template and on each page. Markings control distribution, not evidence quality. Do not let a marking replace a limitation. See [[Investigator-OPSEC]] and [[Data-Retention-OSINT]].

### Automation limits

A template cannot judge whether a finding is supported. Scripts can fill tables and check placeholders, but the reasoning stays human. Tools and sources change, so date every filled report. See [[Tool-Maintenance-Status]].

### Operational security and privacy

Do not put personal identities in the author field. Use a role. Do not include research account names in the report. Store the filled report with restricted access. See [[Account-Separation]], [[Browser-Isolation]], and [[Privacy-Protection-OSINT]].

### Enterprise self-audit

An organisation can keep a filled copy of this template for each public-exposure review. Over time the reports form a history. Compare confidence levels and limitations across reports to see what improved. See [[Report-Writing]].

### A filled example for a lab domain

The most useful way to learn a template is to read a filled version. The excerpt below uses the same synthetic lab domain used elsewhere in this module. It is not a real report. No URL resolves and no digest is real. Copy the structure, not the values.

The header names a role rather than a person. The generated time carries a UTC offset. The key idea callout states the answer and the overall confidence in two sentences. A reader can see the conclusion before reading the detail.

```markdown
# OSINT Report: Lab Domain Public Host Audit (Synthetic Exercise)

Generated: 2026-11-27T14:00:00+00:00
Version: 1
Author role: OSINT lab student
Report hash: [placeholder, replace with real digest]

> [!info]+ Key idea
>
> A lab host name appears in two independent public sources. Confidence is
> moderate because the sources show records rather than live service.

## Research Question

- Question ID: Q1
- Question: Which host names appear in public records for the lab domain?
- Purpose: Defensive self-audit of an owned synthetic domain.

## Scope

- Target: osint-lab.example (synthetic, reserved suffix).
- Allowed activity: passive record review.
- Forbidden activity: active scanning, private data, contact with people.
- Stop condition: any personal data or loss of access control.
```

The scope section is deliberately explicit. It names the target string, the allowed activity, the forbidden activity, and the condition that stops work. A reader who never met the investigator can see that the work stayed inside a boundary. The same four fields appear in [[Investigation-Planning-Reporting]].

The method section follows. It states that collection was passive and names the source types. It does not list tool names without source types, because a tool is a relay rather than an origin. It also states that no network request was made in this synthetic exercise. That sentence prevents a reader from assuming live data.

The findings section contains one entry. Each entry has five parts. The statement answers the question. The citation names evidence IDs. The class says what kind of statement it is. The confidence carries a reason. The limit says what the evidence does not establish. Removing any one part makes the entry weaker.

```markdown
## Findings

- A lab host name appears in both a certificate log and a public DNS answer
  (EV-001, EV-003). Class: corroborated finding. Confidence: moderate,
  because the sources are independent but show records rather than live
  service. Limit: no source establishes current service or ownership.
```

The assessment section is separate. It interprets the pattern without promoting the interpretation to a fact. It names two alternatives and a disconfirming condition. The disconfirming condition is the most valuable sentence in the section, because it shows that the judgment is open to evidence. See [[Analytical-Assessments]].

```markdown
## Analytical Assessments

- Assessment A-001: the name is consistent with a legacy test host.
  Alternatives: current service with an unusual name; stale certificate.
  Best fit reason: both sources show records only. Confidence: low.
  Would change if a current response from the host were observed.
```

The limitations section contains short specific entries. Each entry names a type, an identifier, the limit, the affected finding, and the effect. That structure is more useful than a general paragraph about incomplete information. The open questions section then lists two questions with the evidence that would answer them and a status label.

```markdown
## Limitations

- Source (L-001): certificate records show issuance, not live service.
  Affects F-001. Effect: cannot claim the host answers today.
- Coverage (L-002): two source types only. Affects Q1.
  Effect: other public names may exist.

## Open Questions

- Would an archive capture show the name earlier? Evidence needed: an
  archive query with capture time. Status: unanswered question.
- Is the name a current service? Evidence needed: an authorised live
  response. Status: unverified assumption.
```

The appendix tables are generated from the registries. The source table lists an ID, type, observed UTC, reliability, and reason. The evidence table lists an ID, source ID, method, observed UTC, class, file, and digest. The corroboration table lists a claim, primary source, supporting source, independence reason, and relation. Each table is a view of structured data. See [[Source-Documentation-Reporting]] and [[Evidence-Records]].

The references section closes the report. Each entry names a real source, an organisation, a date or version, a URL, and an access date. Never invent a reference to make a claim look supported. If a source cannot be found, say so in limitations instead. See [[Report-Writing]].

A reader can now check any claim in a few steps. The finding cites an evidence ID. The evidence record names a source ID. The source record gives a locator and a time. The appendix shows the digest of the saved copy. That chain is the whole point of the template. When the chain breaks, the finding is an assertion, and assertions do not belong in a report.

### Adapting the template without losing discipline

Specialised variants are useful, but change only what you must. Add a section for DNS and certificate records in a domain audit. Add a section for EXIF tags in an image review. Keep the core sections and their order. A reader who reads several of your reports should know where to find the findings every time.

Before you add a section, ask whether it answers a question that the standard sections cannot hold. If the answer is no, put the material in an appendix instead. Extra sections are cheap to create and expensive to maintain. A stable structure is part of the quality of the work.

### A short guide to filling each section

The title line names the subject and says synthetic or owned when relevant. The generated time uses UTC with an offset. The version helps a reviewer know which copy they read. The author role avoids personal identity. The hash makes the saved bytes checkable. See [[Hashing-Collected-Files]].

The key idea callout states the answer and the overall confidence. It is not a sales pitch. A reader who reads only that callout should still get an accurate summary. If the callout says high confidence and the findings say moderate, fix the callout.

The research question section repeats the question ID and wording from the question registry. Do not rephrase it in the report without a dated note. A reader comparing reports needs the wording to stay stable. See [[Research-Questions-Reporting]].

The scope section names the target, allowed activity, forbidden activity, and stop condition. These four lines come from the plan. If the plan changed during the investigation, include the current version and note the change. See [[Investigation-Planning-Reporting]].

The method section names source types and the collection window. It says whether collection was passive. It lists tools and versions as secondary information. A reviewer judges the findings by the method, so this section cannot be skipped. See [[Source-Documentation-Reporting]].

The findings, assessments, limitations, and open questions sections follow the rules in their own notes. Generate the tables from the registers. Do not paste output from a tool without recording the source behind it. See [[Findings-Writing]], [[Analytical-Assessments]], and [[Limitations-Reporting]].

The references section lists real sources with access dates. A reference is not a decoration. If a claim has no reference and no evidence record, move it to limitations. See [[Report-Writing]].

### Final review before sharing

Run a last pass. No placeholders remain. Every finding cites an evidence ID. Every confidence level has a reason. No assessment sits in the findings section. No assumption sits outside open questions. The report file is hashed. Personal data is redacted where the question does not need it. The shared copy is a clean derivative. See [[Metadata-Leakage-OSINT]] and [[Browser-Isolation]].

### Final review of a filled report

A filled template passes five checks. The question is answered or marked as a gap. Every finding cites an evidence ID. Every confidence level has a reason. Every limitation has an effect. Every reference is real and dated. If any check fails, fix the structured register and regenerate the section. Do not patch the report alone. See [[Report-Writing]].

Then check the sections that are easy to forget. The method section names source types. The scope section names forbidden activity and a stop condition. The open questions section contains assumptions, not answers. The appendix tables come from the registers. See [[Evidence-Records]] and [[Source-Documentation-Reporting]].

Finally, hash the saved report and record the version. If you regenerate it, keep the old copy and add a change note. A reader who reviewed version one can then find what changed. See [[Hashing-Collected-Files]] and [[Investigation-Planning-Reporting]].

## Common Mistakes

- Leaving placeholders in a shared report.
- Filling the findings section from memory.
- Deleting a section that does not apply instead of marking it.
- Giving confidence without a reason.
- Mixing assessments into findings.
- Listing assumptions as facts.
- Omitting references or access dates.
- Publishing a report that names a private person.

## Key Takeaways

1. Copy the template and fill it from records, not memory.
2. Keep every finding with a citation, class, confidence reason, and limit.
3. Use separate sections for findings, assessments, limitations, and open questions.
4. Remove all placeholders before sharing.
5. Hash and store the finished report under the retention rule.

## References

- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [GitHub Markdown documentation](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) — GitHub. Accessed 2026-11-27.
- [Mermaid documentation](https://mermaid.js.org/) — Mermaid project. Accessed 2026-11-27.
