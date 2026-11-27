---
title: "Report Writing"
aliases:
  - Report Writing
  - Writing an OSINT Report
tags:
  - osint
  - reporting
  - writing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Report Writing

> [!info]+ Key idea
>
> An OSINT report answers a question with supported findings, stated confidence, and honest limitations. Build it from evidence records rather than from memory, and let the reader trace every claim back to a source and a time.

This note explains how to assemble a complete open-source report. It connects the planning, documentation, verification, and analysis ideas from earlier notes in this module. A reusable structure is provided in [[OSINT-Report-Template]]. All examples are synthetic or owned.

A report is the product of the whole workflow. If the collection was careful but the report is vague, the work loses value. Writing is where discipline becomes communication.

## Fundamentals

### What an OSINT report is

An OSINT report is a document that answers a research question using public evidence. It contains findings, the evidence behind them, confidence levels, limitations, and references. It is not a list of links and it is not a story.

A good report lets a reader do three things. The reader can understand the answer, check the support, and see where the answer stops. Those three needs shape every section.

### Audiences and tone

Write for a reader who did not do the work. Define terms at first use. Use short sentences and active voice. Avoid dramatic language. Say what was done and what was not done.

A defensive self-audit for your own domain is the safest practice audience. It needs no permission beyond ownership and it trains the same writing habits as an authorised investigation. See [[OSINT-Use-Cases]].

### The parts of a report

A practical report has these parts.

1. Title and metadata, including date and author role.
2. Research question and purpose.
3. Scope, including allowed and forbidden activity.
4. Method and sources.
5. Findings with evidence IDs and confidence.
6. Analytical assessments, separated from findings.
7. Limitations and open questions.
8. Source and evidence appendices.
9. References.

Not every report needs every part in full. A small lab report may combine sections. The order stays the same because it follows the logic of the work.

### A small example

A lab report asks which host names appear in public records for an owned domain. The method section names a certificate log and public DNS, both passive. The findings section lists two names with evidence IDs and moderate confidence. The assessments section says the names are consistent with legacy test hosts and names one alternative. The limitations section states that only two source types were used. The appendices list the source records and evidence records. That is a complete small report.

## Technical Internals

### Building from records, not memory

Write the report from the evidence register and the source registry, not from recollection. Generate tables from structured files so the report cannot drift from the records. See [[Evidence-Records]] and [[Source-Documentation-Reporting]].

A useful rule is that no sentence in the findings section may appear unless it cites an evidence ID. This rule sounds strict but it prevents the most common failure: a conclusion that slipped in without support.

### Section dependencies

Sections depend on each other. The question determines the scope. The scope determines the method. The method determines the sources. The sources produce evidence. Evidence produces findings. Findings produce assessments. Limitations qualify everything.

```mermaid
flowchart TD
  A["Question"] --> B["Scope"]
  B --> C["Method and sources"]
  C --> D["Evidence records"]
  D --> E["Findings with confidence"]
  E --> F["Assessments"]
  E --> G["Limitations"]
  F --> H["Report"]
  G --> H
```

If a section is missing, the sections after it weaken. A report with no method section leaves the reader unable to judge the findings.

### Tables and appendix design

Use a table for source records and another for evidence records. Keep columns stable across reports. A reader who reads several reports should find the same columns in the same order. See [[Source-Reliability-Reporting]] for the rating column and [[Confidence-Assessment]] for confidence wording.

Do not put long prose in a table. Use the table for structured fields and prose for explanation. A timeline is a special table with time as the first column. See [[Timeline-Creation-OSINT]].

### Version and integrity

Record the report version, the date, and a hash of the report file. If the report is regenerated from structured data, hash both the report and the data files. This shows which version a reader reviewed. See [[Hashing-Collected-Files]].

## Verification and Analysis

### A pre-publication check

Before finishing, run through this list.

1. Does every finding answer a question?
2. Does every finding cite an evidence ID?
3. Does every confidence level have a reason?
4. Are assessments labeled and separate from facts?
5. Are assumptions moved to open questions?
6. Is every source record reachable by a source ID?
7. Are limitations specific and linked to findings?
8. Are conflicts documented rather than hidden?
9. Are references real and dated?
10. Does the report avoid naming private individuals?

A failed check is cheaper to fix now than after distribution.

### Consistency review

Check that reliability, confidence, and evidence class are used consistently. A common error is to call a source "confirmed" in one section and "uncorroborated" in another. Use one vocabulary. If you use the Admiralty scale, apply it to all sources, not only the weak ones. See the Admiralty code entry in the reference list.

### Reading as a sceptic

Read the report as if you disagreed with the conclusion. Mark every sentence that feels too strong. For each one, look at the evidence. Either add support, add a limit, or soften the wording. This habit is more effective than rereading for typos.

### Class discipline in the final text

Keep the five classes visible in the final text. An observed fact says what was seen. A source claim says who said what. A corroborated finding says who agrees. An assessment says what is likely and why. An unverified assumption appears only as an open question. See [[Findings-Writing]] and [[Analytical-Assessments]].

## Practical Implementation

### Generate a report skeleton in Python

Objective: assemble a report from structured records with citations intact.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from datetime import datetime, timezone

question = {
    "id": "Q1",
    "text": "Which host names appear in public records for my lab domain?",
}
findings = [
    {
        "id": "F-001",
        "text": "Two host names appear in both a certificate log and public DNS",
        "evidence": ["EV-001", "EV-003"],
        "confidence": "moderate",
        "reason": "Independent sources agree but show records rather than live service",
        "limits": "No source establishes current service or ownership",
    }
]

lines = [
    "# OSINT Report: Lab Domain Public Host Audit",
    "",
    f"Generated: {datetime.now(timezone.utc).isoformat()}",
    "",
    "## Research Question",
    f"{question['id']}: {question['text']}",
    "",
    "## Findings",
]
for finding in findings:
    lines.append(
        f"- {finding['text']} ({', '.join(finding['evidence'])}). "
        f"Class: corroborated finding. Confidence: {finding['confidence']}, "
        f"because {finding['reason']}. Limit: {finding['limits']}."
    )
report = "\n".join(lines)
print(report)
```

Key functions: the `datetime` with `timezone.utc` writes a clear generation time, and the loop builds findings from records. The report text is illustrative and uses synthetic data only.

Input: illustrative question and finding. Output: a short markdown report. Code validation for this example is NOT_TESTED in this environment.

Common errors: writing findings by hand after generating them, which creates drift, and forgetting the time zone. Limit: this skeleton has no appendix. A full report adds them from the registries.

### Export a report file and hash it

```python
from pathlib import Path
import hashlib

path = Path.home() / "osint-lab" / "report.md"
path.write_text(report, encoding="utf-8")
print(hashlib.sha256(path.read_bytes()).hexdigest())
```

Hash the saved file, not the in-memory string, because line endings may change on write. Record the digest in the report log. See [[Hashing-Collected-Files]].

### Check citation coverage

```python
cited = {e for f in findings for e in f["evidence"]}
registered = {"EV-001", "EV-002", "EV-003"}
print("cited:", sorted(cited))
print("uncited records:", sorted(registered - cited))
```

An uncited record is not an error by itself, but it should be explained. Maybe it was collected and found irrelevant. Note that in the appendix so the reader knows it was considered.

## Advanced Practice

### Executive summary

A longer report may start with a short summary of the answer and the confidence. Keep it faithful to the findings. Do not add conclusions that are not in the body. A summary is a view of the report, not a new analysis.

### Classified or sensitive handling

Some reports need handling markings and restricted distribution. Use the organisation's rules. Markings do not change evidence quality. They only control who may read the report. See [[Investigator-OPSEC]] and [[Data-Retention-OSINT]].

### Multi-report series

When reports are issued on a schedule, keep the question set and vocabulary stable. Add a change log that lists what differs from the previous report. This prevents readers from treating a wording change as a real-world change. See [[Research-Questions-Reporting]].

### Automation limits

Scripts can assemble sections and check citations. They cannot write an honest assessment or spot a plausible alternative that nobody considered. Automation also changes the sources available over time, so record the observation date beside every claim. See [[Tool-Maintenance-Status]] and [[Tool-Limits-and-API-Costs]].

### Operational security and privacy

A report can reveal research methods and interests. Store drafts with restricted access. Use a research identity separate from personal accounts. Redact personal data that the question does not need. Do not distribute a draft to a shared folder. See [[Browser-Isolation]], [[Account-Separation]], and [[Privacy-Protection-OSINT]].

### Enterprise self-audit

An organisation can write a full report about its own public exposure. It can then compare reports over time to see what changed. This is a safe and repeatable practice. See [[OSINT-Report-Template]] for a reusable structure.

### A worked assembly from records to report

A concrete assembly shows why the sections follow one order. The example uses a synthetic lab audit with three questions, four sources, five evidence records, two findings, one assessment, and three limitations. All values are invented. The analyst works from the registers, not from memory.

The analyst begins with the question register. Q1 asks which host names appear in public records. Q2 asks about current service. Q3 asks whether an archive shows older names. The report will answer Q1, partly answer Q3, and leave Q2 as a gap. Writing that plan in the first paragraph prevents a reader from expecting answers that are not there. See [[Research-Questions-Reporting]].

Next comes the scope. The target string is written exactly. The allowed activity is passive record review. The forbidden list names active scanning, private data, and contact with people. The stop condition is a personal data exposure or loss of access control. These four lines are copied from the plan, so the report and the plan cannot drift apart. See [[Investigation-Planning-Reporting]].

The method section names source types, not tool names. It says certificate log, public DNS, and archive capture. It records the collection window in UTC. It states that no direct interaction with the target occurred. A reviewer can now judge what the report can and cannot support. If a tool was used, its name and version appear as a separate field, but the source type remains the primary description. See [[Source-Documentation-Reporting]].

The findings section has two entries. Each is generated from a structured record. The first cites EV-001 and EV-003 and carries moderate confidence. The second cites EV-005 and carries low confidence because it rests on one archive capture. The analyst does not merge the two, because they answer different questions and have different confidence levels. See [[Findings-Writing]].

The assessments section has one entry. It interprets the pattern across the two findings. It lists two alternatives and a disconfirming condition. The analyst keeps it out of the findings section even though it is interesting. A reader who wants facts can stop at findings. A reader who wants interpretation can continue. See [[Analytical-Assessments]].

The limitations section has three entries. One is a source limit about issuance versus service. One is a coverage limit about the narrow time window. One is an access limit because a provider blocked an automated query. The blocked query is recorded as a limitation, not hidden. The analyst also writes a sentence saying that no conflicting sources were found. See [[Limitations-Reporting]].

The appendices are generated from the registers. The source table has fixed columns. The evidence table has fixed columns. The corroboration table shows one claim with two independent supporters and one claim with a single supporter. The reader can follow a citation from the finding to the evidence to the source to the locator. That chain is the deliverable. See [[Evidence-Records]] and [[Corroboration-Reporting]].

The references section lists eight real sources with access dates. The analyst checks that no reference was added solely to make a claim look supported. A claim with no source stays in limitations as a gap. That discipline is easier to state than to follow, but it is what separates a report from an argument.

After assembly, the analyst runs the pre-publication check. Every finding cites an evidence ID. Every confidence level has a reason. No assessment appears in the findings section. No assumption appears outside open questions. No placeholder remains. The report file is hashed and the digest is recorded in the log. See [[Hashing-Collected-Files]].

### Common assembly errors and their fixes

A frequent error is writing the narrative first. The narrative then pulls evidence into place to support it. The fix is to generate the structured sections first and write the narrative last. If a connecting sentence needs support that no finding provides, collect more evidence or delete the sentence.

Another error is treating the executive summary as a place for stronger claims. A summary must be a faithful view of the body. If the summary says high confidence and the finding says moderate, the report contradicts itself. Generate the summary from the same confidence fields.

A third error is leaving out the method section because it feels obvious. It is not obvious to a reader. Without it, a reader cannot tell whether the work was passive or direct, which is central to the ethics of the exercise. Keep the method section even in a short report.

### Common questions about report writing

How long should a report be? As long as the question needs. A small lab report may be two pages. A larger report adds appendices. Length is not a quality measure. A short report with clear citations is better than a long one with none. See [[OSINT-Report-Template]].

Should I include every source I examined? Include sources that support findings and sources that are important negative results. A source that was examined and found irrelevant can appear in a short appendix note. That prevents a reviewer from assuming it was overlooked. See [[Source-Documentation-Reporting]].

Where do tool outputs go? Into evidence records with the underlying source named. A tool is a relay. The report cites the source type and the evidence ID, not the tool alone. Tool name and version appear as collection metadata. See [[Evidence-Records]].

How do I write about a conflict? State both source claims with their IDs, name the point of disagreement, and look for a third source. If unresolved, lower confidence and write a limitation. Do not pick the more convenient source. See [[Corroboration-Reporting]].

Can I update a report after publication? Yes, with a version number and a dated change note. Keep the old version. A silent edit makes a reviewer's earlier reading invalid. See [[Investigation-Planning-Reporting]] and [[Hashing-Collected-Files]].

What if the reader wants a stronger conclusion than the evidence supports? Do not provide one. Restate the finding and the limit. A report that gives a reader a confident answer they can misuse has failed its purpose. See [[Limitations-Reporting]] and [[Confidence-Assessment]].

These answers share a habit. Write from the registers, check the classes, and keep the scope of each finding equal to the scope of its evidence. The result may be less dramatic than a narrative, but it is useful and checkable. See [[Findings-Writing]].

### Final review of the whole report

Before sharing, read the report once as a supporter and once as a sceptic. The supporter checks that the question is answered. The sceptic checks that every answer has evidence, a confidence reason, and a limit. The two readings catch different problems. See [[Findings-Writing]] and [[Limitations-Reporting]].

Then run the mechanical checks. No placeholders. No broken evidence IDs. No empty reasons. No assessment in the findings section. No assumption outside open questions. Real references with access dates. A hashed saved file. See [[OSINT-Report-Template]].

Finally, check metadata and distribution. Inspect the exported file, remove identifying fields in a derivative, and keep the original restricted. A report that is accurate but leaks personal data has still failed. See [[Metadata-Leakage-OSINT]] and [[Investigator-OPSEC]].

## Common Mistakes

- Writing from memory instead of from records.
- Including a conclusion with no evidence citation.
- Giving confidence without a reason.
- Mixing assessments into the findings section.
- Omitting the limitations section.
- Leaving unresolved conflicts out of the report.
- Inventing a reference to make a claim look supported.
- Distributing a draft that names private individuals.

## Key Takeaways

1. Build the report from records, not memory.
2. Order sections from question to scope, method, evidence, findings, assessments, and limits.
3. Require a citation and a confidence reason for every finding.
4. Keep assessments and assumptions separate from facts.
5. Run a sceptical pre-publication check before sharing.

## References

- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [FM 2-22.3 — Human Intelligence Collector Operations](https://irp.fas.org/doddir/army/fm2-22-3.pdf) — US Army. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Python 3 documentation — datetime](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
