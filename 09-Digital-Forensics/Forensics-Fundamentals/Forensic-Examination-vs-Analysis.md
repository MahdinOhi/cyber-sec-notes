---
title: Forensic Examination vs Analysis
aliases:
  - Examination and Analysis
  - Difference Between Examination and Analysis
tags:
  - digital-forensics
  - fundamentals
  - evidence-quality
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Quality and Practice
difficulty: beginner
---

# Forensic Examination vs Analysis

> [!info]+ Key idea
>
> Examination makes data visible and organized. Analysis interprets that data to answer a question. Examination answers what is present; analysis answers what it means. Mixing the two hides where observation ends and interpretation begins.

The two words are often used interchangeably, even in professional reports. That habit causes real problems. A reader may think that a tool output is a conclusion, or that a conclusion is a direct observation. This note draws a sharp line between the activities and shows how to keep them separate in practice.

## 1. Fundamentals: Two Different Jobs

### 1.1 Examination defined

Examination is the process of making evidence visible and organized. It includes mounting an image read-only, listing files, parsing file systems, decoding formats, extracting records, recovering deleted data, and exporting logs. Examination produces data: lists, tables, decoded files, and extracted artifacts.

A good examination is systematic and documented. It records which tool was used, with which version and parameters, on which working copy. It does not decide what the data mean.

### 1.2 Analysis defined

Analysis is the process of interpreting examined data to answer a question. It includes comparing artifacts, forming hypotheses, testing alternatives, correlating sources, constructing timelines, and deciding what conclusions are supported. Analysis produces findings with limits.

A good analysis is explicit about reasoning. It separates observation from interpretation and assumption. It states which alternatives remain possible.

### 1.3 A comparison table

| Aspect | Examination | Analysis |
|---|---|---|
| Core question | What is present? | What does it mean? |
| Input | Verified working copy | Examined artifacts |
| Output | Lists, decoded records, exports | Findings with support and limits |
| Tools | Parsers, viewers, carvers | Reasoning, correlation, hypothesis tests |
| Risk | Missing or misreading data | Overclaiming or ignoring alternatives |
| Documentation | Tool version, parameters, commands | Hypotheses, tests, alternatives |

The table shows that the activities use different skills. An examiner can be skilled at both, but the steps should not be collapsed.

### 1.4 A diagram of the boundary

```mermaid
flowchart TD
  A["Verified working copy"] --> B["Examination: parse and extract"]
  B --> C["Examined artifacts with provenance"]
  C --> D["Analysis: interpret and test"]
  D --> E["Findings with alternatives and limits"]
  E --> F["Report"]
```

The boundary lies between examined artifacts and findings. Crossing it is legitimate, but it must be done deliberately and recorded.

## 2. Technical Internals: What Happens in Each

### 2.1 Examination activities

Typical examination tasks include:

- Listing files and directories with metadata.
- Reading file system structures such as records and journals.
- Parsing application databases and caches.
- Decoding encoded content.
- Recovering data from unallocated space.
- Exporting log events and network records.
- Generating hashes of extracted artifacts.

Each task transforms data. A parser reads bytes according to a format. If the format version is wrong, the output may be wrong. Recording tool version and parameters lets a reviewer evaluate the transformation.

### 2.2 Analysis activities

Typical analysis tasks include:

- Asking a focused question.
- Forming competing hypotheses.
- Predicting artifacts for each hypothesis.
- Comparing artifacts from several sources.
- Building a timeline with timezone normalization.
- Weighing reliability of sources.
- Writing findings with explicit limits.

Analysis uses judgment. Two competent analysts may weigh evidence differently. That is why the reasoning must be written down.

### 2.3 The role of metadata

Metadata is often the bridge. Examination extracts a timestamp value. Analysis interprets it. The value is a system record, not a human action. An analyst who says a person acted at that exact time has crossed from interpretation into assumption.

### 2.4 Tool output is not a finding

A parser that lists a process name has performed examination. The output is an artifact with provenance. Saying that the process was malicious is analysis and requires more evidence. Treating tool output as a finding is the most common boundary failure.

## 3. Forensic Analysis: Keeping the Boundary Visible

### 3.1 Observation, interpretation, assumption

- Observation. The working copy contains a file record with a name and a timestamp.
- Interpretation. A system wrote that record.
- Assumption. A person created the file at that time.

Examination produces the first statement. Analysis produces the second and may test the third. The report should label each.

### 3.2 Alternative explanations

During analysis, the examiner considers several explanations for an artifact. Normal user action, automated process, copy operation, clock error, parsing error, and deliberate concealment are common candidates. Each predicts different additional artifacts. The examiner looks for discriminators.

### 3.3 Correlation

Correlation is analysis. A single artifact may be weak; three independent sources that agree are stronger. Correlation requires normalized time and specific links, such as matching content hashes. Disagreement demands investigation.

### 3.4 Forensic soundness

[[Forensic-Soundness]] depends on this boundary. A sound process shows exactly how a finding was derived from an artifact. If examination and analysis are mixed, a reviewer cannot tell which parts were observed and which were inferred.

> [!important]+ Reporting rule
>
> In the report, describe examination outputs in one section and interpretations in another. Do not embed conclusions in tool-output descriptions.

## 4. Practical Implementation: Separating the Two

### 4.1 Objective

Build a synthetic record that separates examination outputs from analysis findings.

### 4.2 Dependencies

Python 3 standard library. Invented data only.

### 4.3 Code

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class ExamOutput:
    artifact: str
    value: str
    tool: str


@dataclass(frozen=True)
class AnalysisFinding:
    finding: str
    support: str
    alternative: str


OUTPUTS = [
    ExamOutput("file record", "name=alpha.txt; mtime=2026-11-20T14:32:10+03:00", "parser 1.0"),
    ExamOutput("recent-file entry", "path=/docs/alpha.txt", "parser 1.0"),
]

FINDINGS = [
    AnalysisFinding(
        "The system recorded the file name in two artifacts",
        "two independent records agree",
        "records may originate from a copy operation",
    )
]


def render(exam: list[ExamOutput], findings: list[AnalysisFinding]) -> str:
    lines = ["EXAMINATION OUTPUT"]
    lines += [f"{o.artifact}: {o.value} [{o.tool}]" for o in exam]
    lines.append("ANALYSIS FINDING")
    lines += [f"{f.finding}; support={f.support}; alternative={f.alternative}" for f in findings]
    return "\n".join(lines)


if __name__ == "__main__":
    print(render(OUTPUTS, FINDINGS))
```

Purpose. Show the structural separation between the two activities.

Structure. Two dataclasses represent the two products. `render` prints them under separate headings. Expected output. Two labeled sections. Interpretation. The finding refers to outputs but is not one of them. Limitations. Real cases need evidence identifiers and hypothesis records. Validation status: NOT_TESTED.

### 4.4 Examination command example

```bash
fls -r case001.raw | head -40
```

Purpose. List file names recursively from an image using The Sleuth Kit.

Dependencies. The Sleuth Kit installed. Privileges. Read access to the image. Expected output. A list of file entries. Interpretation. This is examination output. It says what the image contains. It does not say what the files mean. Limitations. `fls` reads file system structures with defined rules; a damaged image may produce partial output.

## 5. Advanced: Boundary Management at Scale

### 5.1 Automated examination

Scripts can parse thousands of artifacts. Their output remains examination output. A human must analyze it. Automation logs tool versions and parameters so that the examination step is reproducible.

### 5.2 Analytical layers

Complex cases use layers of analysis. First, describe artifacts. Then correlate them. Then form findings. Then write the report. Each layer has its own record. This structure prevents analysis from leaking backward into examination notes.

### 5.3 Review

A reviewer checks whether findings are traceable to examined artifacts. If a finding has no artifact behind it, it is unsupported. If an artifact is described as a conclusion, the boundary has been crossed.

### 5.4 Communication

In reports and testimony, use different verbs. Examination verbs include listed, parsed, extracted, and decoded. Analysis verbs include suggests, indicates, is consistent with, and supports. The verbs signal which activity produced the statement.

## 6. Common Mistakes and Misconceptions

- Calling a tool output a finding.
- Embedding conclusions in examination notes.
- Forgetting to record tool versions during examination.
- Treating a timestamp as a human action during analysis.
- Skipping alternatives because one story fits.
- Using proof language for interpretive statements.

## 7. Relationship to Other Notes

[[Digital-Forensic-Investigation-Lifecycle]] places both activities in the workflow. [[Scientific-Method-in-Digital-Investigations]] and [[Forensic-Hypothesis-Development]] explain analysis. [[Forensic-Documentation]] records both. [[Forensic-Reporting]] presents them clearly. [[Forensic-Soundness]] requires the boundary.

## 8. Summary

Examination makes data visible. Analysis interprets it. Keep the two separate in notes, tools, and reports. Record tool versions for examination and hypotheses for analysis. Separate observation from interpretation from assumption. A reader who can see the boundary can evaluate the finding.

## 9. Worked Scenario: One Artifact, Two Sections

### 9.1 The artifact

A synthetic image contains a text file with a recorded modification value. The question is whether the file was handled during a stated window. The examiner writes two report sections for the same artifact: one examination section and one analysis section.

### 9.2 Examination section

The examination section states that the working copy was mounted read-only. It states that a parser with a recorded version listed a file with the target name. It gives the modification value as recorded by the file system and the timezone setting from the source system. It states that a recent-file entry referenced the same path. No conclusion is drawn.

### 9.3 Analysis section

The analysis section asks what the two records mean. It states a hypothesis that the file was handled by an application and an alternative that the entry came from a copy operation. It predicts that an application artifact would support the first and a transfer log would support the second. It reports which artifacts were found and which were absent.

### 9.4 Observation, interpretation, assumption

- Observation. Two artifacts contain the name and a value.
- Interpretation. The system recorded the name in two places.
- Assumption. A person opened the file.

The third statement is not made. It would turn an interpretation into an unsupported claim.

### 9.5 Alternative explanations

A copy operation, a synchronization service, or a background scan could produce similar records. The examiner looks for discriminators. No transfer log exists, but the log configuration did not collect transfers, so absence is not meaningful. The hypothesis remains only weakly supported.

### 9.6 Finding

The report states that two artifacts reference the file name. It states that the records are consistent with handling during the window but that the available data do not identify the cause. This finding is traceable to examination output and bounded in analysis.

### 9.7 What would have gone wrong

If the examiner had written the conclusion inside the examination section, a reader might think the parser produced it. If the examiner had skipped the analysis section, the reader would receive raw values with no guidance. Both failures are common. The two-section structure prevents them.

### 9.8 Lessons

Keep tool output and interpretation in separate sections. Use different verbs for each. Refer to evidence identifiers in both. Make the analysis refer back to examination output rather than repeating it.

## 10. Boundary Checklist

### 10.1 Examination verbs

Use listed, parsed, extracted, decoded, recovered, and exported. These describe actions on data.

### 10.2 Analysis verbs

Use suggests, indicates, is consistent with, supports, and cannot be excluded. These describe interpretation.

### 10.3 Questions to ask before writing

1. Did this statement come from a tool or from reasoning?
2. Is the tool version recorded?
3. Is there an evidence identifier behind the statement?
4. Have alternatives been considered?
5. Is an assumption being presented as a fact?

### 10.4 Final note

The boundary between examination and analysis is also a boundary between what the evidence shows and what the examiner believes. Keeping it visible is one of the simplest and most effective ways to make a report trustworthy.

## 11. More on Keeping the Boundary

### 11.1 Why the boundary is easy to cross

Tools produce output that looks like answers. A table of processes, a list of files, or a decoded database can feel conclusive. The examiner may write a sentence that begins with a tool output and ends with an interpretation in the same breath. The reader then cannot tell which part came from the tool. This is the most common way the boundary is crossed.

### 11.2 A sentence-level discipline

Write two sentences instead of one. The first reports the observation with an identifier. The second offers the interpretation with a support statement. For example, the parser listed a process named X in the working copy. That record is consistent with the process existing at capture time. The second sentence does not claim who started it or why.

### 11.3 Boundaries in automation

Scripts can combine examination and analysis. A script may parse a log and flag an anomaly. The parse is examination; the flag is analysis. The flag must be understood as a rule-based output, not a conclusion. Record the rule and its parameters. A reviewer should be able to see why the flag appeared.

### 11.4 Boundaries in review

A reviewer asks two questions. First, does each examination output have a tool, version, and evidence identifier? Second, does each finding have a reasoned path from those outputs? If the first fails, the examination is undocumented. If the second fails, the analysis is unsupported. Both failures are common in reports written quickly.

### 11.5 Boundaries in testimony

In testimony, the examiner may be asked whether an artifact proves an event. The answer should separate the layers. The artifact shows that a system recorded a value. Whether that value reflects a particular event is an interpretation supported to a degree. The examiner should not accept a question that collapses observation into conclusion. Restating the distinction is appropriate.

### 11.6 Teaching the boundary

New learners benefit from labeling tool outputs and interpretations in different colours during training. The habit becomes internal with practice. Over time, the examiner automatically asks which activity produced each sentence. That habit is the practical value of this note.

### 11.7 Final self-check

1. Why does tool output feel like a conclusion?
2. How can two sentences preserve the boundary?
3. How should an automated flag be described?
4. What does a reviewer check for examination and analysis?
5. How should an examiner answer a question that collapses the two?

Answers. Tool output is structured and authoritative-looking. One sentence for observation and one for interpretation keeps them apart. A flag is a rule-based output with recorded parameters. Reviewers check tool records and reasoning paths. The examiner restates the distinction in plain language.

## 12. More Boundary Examples

### 12.1 File listing versus file history

An examiner runs a tool that lists all files with their timestamps. That output is examination. The examiner then notices that one file has a timestamp much older than the others and proposes that it was copied from another system. That is analysis. The prediction is that copy metadata or a transfer log should exist. The examiner tests this. If no supporting artifact exists, the idea is weakened. If a transfer log exists, support rises. Notice that the listing itself never says copied. The interpretation is added by reasoning.

### 12.2 Process list versus intent

A memory plugin lists a running process with a name associated with a security tool. The listing is examination. Saying that the process was used to conceal activity is analysis and needs far more evidence. A legitimate administrator may run the same tool. The examiner must look for context such as command line, parent process, and related artifacts. Without those, the finding stops at the observation.

### 12.3 Log export versus event meaning

Exporting log lines is examination. Deciding that a line records a failed login is usually examination too, because the log format defines the field. Deciding that a person attempted unauthorized access is analysis. The examiner needs account records, source addresses, and possibly other sources. Each step up the ladder of meaning requires more support.

### 12.4 Recovered fragment versus document identity

Carving a fragment from unallocated space is examination. Identifying it as part of a specific document is analysis. Matching a hash to a known file strengthens the identification. Without a match, the examiner can describe content but cannot claim which document it came from. This boundary is especially important in recovery work, where fragments are incomplete.

### 12.5 Timeline entry versus event sequence

Sorting timestamps into order is examination. Claiming that one event caused another is analysis. A timeline shows order, not causation. The examiner needs additional evidence to link events. Time values also depend on clock accuracy and timezone handling. A timeline with unverified clocks is a weak analytical foundation.

### 12.6 Practical habits

Write tool outputs in a section labeled examination. Write reasoning in a section labeled analysis. Use different verbs. Refer to identifiers in both. Ask at the end of each sentence which activity produced it. These habits take little time and make a report much easier to review.

### 12.7 Closing thought

The boundary is not bureaucracy. It is the difference between reporting what the evidence shows and reporting what the examiner thinks it means. Both are necessary. Keeping them separate lets a reader see where judgment entered the case.

## 13. Closing Reminder

Before finalizing a report, read each sentence and ask whether it came from a tool or from reasoning. Write the answer into the structure. Examination and analysis are both necessary, but they must be visible as separate activities.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — The Sleuth Kit Project. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
