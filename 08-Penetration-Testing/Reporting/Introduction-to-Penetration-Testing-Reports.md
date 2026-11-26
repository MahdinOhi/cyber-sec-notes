---
title: Introduction to Penetration Testing Reports
aliases:
  - PT Reports Introduction
  - Reporting Overview
tags:
  - penetration-testing
  - reporting
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Introduction to Penetration Testing Reports

> [!info]+ Key idea
>
> A penetration testing report is the durable record of an authorized assessment. It turns technical work into evidence-based findings that a business can understand, prioritize, fix, and retest. Without a good report, the testing work has no lasting value.

> [!warning]+ Authorization boundary
>
> This note describes reporting only. Every finding discussed here comes from work performed inside a defined scope with written permission. Use only lab targets, deliberately vulnerable applications, or systems with explicit authorization. Never include real personal data, credentials, or third-party secrets in a report.

---

## 1. What a penetration testing report is

A penetration testing report is a structured document that records what was tested, how it was tested, what was found, how each finding was verified, and what should be done next. It is the final deliverable of the assessment. The technical work may involve scanning, exploitation, and privilege analysis, but the report is what the client keeps.

A report has two jobs at the same time. First, it informs decision makers. A manager who cannot read code must still understand whether a critical system is at risk. Second, it guides technical teams. An engineer must be able to reproduce each finding and verify the fix. These jobs require different writing styles, which is why reports contain an executive summary and technical findings. See [[Executive-Summary]] and [[Technical-Summary]].

A report is not a raw tool dump. A scanner output file lists thousands of lines of data. A report selects the small set of facts that matter and explains them. A report is also not a sales document. It does not exaggerate impact to impress the reader. Accuracy comes before presentation.

The formal basis for reporting practice comes from NIST Special Publication 800-115 (NIST SP 800-115), the Information Security Testing and Assessment Guide. NIST states that assessment results must be documented and that the report should present findings, risks, and recommendations. The Open Web Application Security Project (OWASP) Web Security Testing Guide (WSTG) adds a reporting chapter that describes how to structure findings for web applications. Both sources are listed in the references.

> [!note]+ Terminology note
>
> A finding is a verified weakness together with its evidence, impact, severity, and recommended fix. An observation is something the tester noticed but did not verify. A limitation is a condition that prevented testing. A report separates these three clearly so that readers do not mistake an unverified observation for a confirmed problem.

---

## 2. Depth level 1: fundamentals in practice

At the simplest level, a report answers six questions. A beginner should memorize them before learning any reporting format.

1. What was authorized? The scope names the exact assets, networks, applications, and activities. See [[Scope-and-Methodology-Report]].
2. What did the tester do? The methodology describes the phases and tools used.
3. What was found? Each finding names a weakness and the affected asset.
4. How does the tester know? Evidence supports every claim.
5. Why does it matter? Impact is expressed in both business and technical terms. See [[Business-Impact]] and [[Technical-Impact]].
6. What happens next? Remediation advice and retest criteria give a path forward.

A short lab report can follow this order directly. Imagine a student testing a deliberately vulnerable virtual machine on an isolated network. The report might contain one paragraph on scope, one paragraph on method, and one finding with a screenshot and a fix. That is a complete report at the fundamentals level. It is short, but it is honest and reproducible.

The same six questions scale to a large engagement. A corporate test may contain hundreds of pages, but the structure is unchanged. The only difference is depth and the number of findings.

Beginners often ask how long a report should be. There is no fixed length. A report should be as long as needed to answer the six questions and no longer. Padding a report with tool output reduces clarity. Cutting out evidence makes the report untrustworthy.

> [!important]+ The reader decides the structure
>
> A report written for a board of directors differs from a report written for a development team. Both can describe the same test. The board needs risk, impact, and priority. The development team needs reproduction steps, root cause, and code-level remediation. Good reporting serves both without duplicating every sentence.

---

## 3. Depth level 2: core theory and mechanisms

Reporting is a data transformation process. Raw activity becomes notes, notes become findings, findings become ratings, and ratings become decisions. Understanding this flow prevents common errors such as reporting a scanner guess as a confirmed finding.

```mermaid
flowchart TD
  A["Authorized activity"] --> B["Activity log"]
  B --> C["Evidence capture"]
  C --> D["Verified observation"]
  D --> E["Finding with impact"]
  E --> F["Severity and priority"]
  F --> G["Report sections"]
  G --> H["Client decision"]
  H --> I["Remediation"]
  I --> J["Retest"]
  J --> D
```

The diagram shows a loop from retest back to verified observation. This loop is important. After remediation, a retest produces new evidence, and that evidence either closes the finding or reopens it. Reporting is therefore part of a lifecycle, not a one-time document. The full testing lifecycle is described in [[Penetration-Testing-Lifecycle]].

Three mechanisms make a report trustworthy. The first is traceability. Every finding must link back to a piece of evidence: a screenshot, a log line, a captured response, or a command output. The second is reproducibility. Another tester must be able to follow the steps and see the same result. The third is consistency. The same severity rule must apply to every finding, so that a high rating in one section means the same thing as a high rating in another. See [[Evidence-and-Screenshots]], [[Reproduction-Steps]], and [[Severity-Classification]].

The flow also explains why note-taking during the test matters. A tester who waits until the end to write the report will forget details. Timestamps, asset names, and exact commands disappear. Good testers write findings while the evidence is fresh. The Reporting workflow is covered in [[Report-Writing-Workflow]].

> [!note]+ Evidence is not the same as proof of exploitation
>
> A screenshot of a scanner alert proves that the scanner produced an alert. It does not prove that the weakness is real. Evidence must show the behavior itself: the unexpected response, the access gained, or the data returned. This distinction is the difference between a list of alerts and a professional report.

---

## 4. Depth level 3: technical internals

A report contains several technical structures that must be precise. The first is the finding record. A complete finding includes an identifier, a title, a severity, a scoring vector, the affected asset, the affected component, a description, a technical explanation, a root cause, preconditions, reproduction steps, evidence, impact, likelihood, remediation, references, and a retest status. The reusable structure is defined in [[Vulnerability-Finding-Template]] and [[Findings-Structure]].

The second structure is the severity model. Severity is not a guess. It comes from a defined scoring system. FIRST Common Vulnerability Scoring System version 4.0 (CVSS v4.0) is the current standard. It uses four metric groups: Base, Threat, Environmental, and Supplemental. Scores are labeled CVSS-B (Base only), CVSS-BT (Base plus Threat), CVSS-BE (Base plus Environmental), and CVSS-BTE (all three scoring groups). Scope is retired in v4.0, and impact is split into Vulnerable System and Subsequent System values. The details are in [[CVSS-Scoring-in-Reports]] and [[Severity-Classification]].

The third structure is the priority model. Severity answers how bad a weakness is in general. Priority answers what the organization should fix first. Priority adds business context: asset value, exposure, regulatory duty, and exploitation intelligence such as the CISA Known Exploited Vulnerabilities (KEV) catalog and FIRST Exploit Prediction Scoring System (EPSS). A Medium finding on an internet-facing system with a known exploited vulnerability can outrank a High finding on an isolated test server. See [[Risk-Prioritization-Report]].

The fourth structure is the limitations section. It records what the tester could not do: assets excluded from scope, maintenance windows, rate limits, unavailable credentials, and controls that blocked traffic. Limitations prevent readers from overclaiming. A clean report from a limited test must say so. See [[Testing-Limitations]].

> [!warning]+ Never fabricate output
>
> Use only real captured evidence in a report. If a proof of concept was not executed, say so and label it as untested. If a command was not run, do not paste invented output. This vault marks untested material as illustrative. In a client report, invented evidence is a serious professional failure and can invalidate the entire engagement.

---

## 5. Depth level 4: practical implementation

A working report can be assembled with simple tools. Markdown is sufficient for drafting, and a script can convert it to a document format. The following example shows how a tester might keep a structured finding file during an engagement. It uses only fictional data.

```python
# Purpose: create a skeleton for each finding during an engagement.
# Environment: local working directory, no network access required.
# Status: NOT_TESTED - illustrative example, not executed for this note.

from pathlib import Path

FIELDS = [
    "Finding ID", "Title", "Severity", "CVSS vector and score",
    "Affected asset", "Affected endpoint or component", "Description",
    "Technical explanation", "Root cause", "Preconditions",
    "Reproduction steps", "Evidence", "Impact", "Likelihood",
    "Remediation", "References", "Retest status",
]

def new_finding(finding_id: str, directory: str = "findings") -> Path:
    folder = Path(directory)
    folder.mkdir(exist_ok=True)
    path = folder / f"{finding_id}.md"
    if path.exists():
        raise FileExistsError(f"Finding already exists: {path}")
    body = "\n".join(f"## {name}\n\nTODO\n" for name in FIELDS)
    path.write_text(f"# {finding_id}\n\n{body}", encoding="utf-8")
    return path

if __name__ == "__main__":
    created = new_finding("PT-2026-001")
    print(f"Created {created}")
```

The objective is consistency. The script creates the same fields for every finding, so no field is forgotten. The dependency is only the Python standard library, so no installation is needed. The key function is `new_finding`, which refuses to overwrite an existing file and writes an empty placeholder for each field. Run it with `python new_finding.py` in a local folder. Expected output is a line such as `Created findings/PT-2026-001.md`. A common error is a permission problem on the target folder; fix it by choosing a writable directory. Security implication: keep finding files on an authorized, encrypted workspace because they may contain sensitive evidence. Limitation: a skeleton does not validate the content, so peer review is still required. See [[Quality-Checklist]] and [[Final-Report-Review]].

A second practical habit is to store evidence with a stable name that references the finding. A simple convention is `PT-2026-001-evidence-01.png`. This makes it easy to insert the image into the report and to find it again during a retest. Every image must be labeled with the date, the asset, and what it shows. A screenshot without a caption is weak evidence.

> [!note]+ Command and code documentation pattern
>
> Every command and code example in this vault is documented with purpose, prerequisites, syntax, flags, example, expected output, output interpretation, common errors, limitations, and defensive relevance. Tool documentation from Module 05 is not repeated here; use path text such as `05-Linux-and-Ethical-Hacking-Tools/` when referring to it.

---

## 6. Depth level 5: advanced practice

At an enterprise level, reporting becomes a managed process. Several mature practices appear.

Templates and style guides. Organizations keep a set of approved templates so that every tester produces the same structure. The nine templates in this module cover a single vulnerability finding, network tests, web applications, APIs, internal infrastructure, external infrastructure, executive readers, technical findings, and retests. These templates are reusable starting points, not finished reports.

Automated evidence handling. Some teams hash evidence files so that a reviewer can verify that an image was not altered. A hash is a fixed-length value calculated from file contents. This supports chain of custody when a report may be used in a dispute.

Structured data. Reports can be generated from a machine-readable format such as JSON (JavaScript Object Notation, a text format for data). This allows severity counts, asset lists, and trend charts to be produced automatically. The human narrative still needs a tester to write it.

Threat-informed prioritization. Mature teams combine CVSS with KEV and EPSS, asset criticality, and compensating controls. This moves prioritization from a technical score to an organizational decision. FIRST and CISA both publish guidance on using these sources.

Peer review and sign-off. Before delivery, a second tester reads every finding. The reviewer checks accuracy, reproducibility, evidence, and tone. This is the subject of [[Final-Report-Review]]. A report that has not been reviewed should not be delivered.

Presentation and disclosure. Some clients want a live walkthrough of the results. Others need a public disclosure process for flaws in third-party products. These topics are covered in [[Client-Presentation]] and [[Responsible-Disclosure]].

> [!important]+ Business focus is a professional requirement
>
> A report that lists only technical details fails its audience. Business impact translates a technical consequence into an organizational outcome: lost revenue, regulatory exposure, operational downtime, reputational harm, or safety risk. A tester documents the plausible outcome; the business decides the final risk decision.

---

## 7. Common mistakes and how to avoid them

- Reporting unverified scanner output as a confirmed finding. Fix: reproduce the issue manually and capture direct evidence.
- Using vague language such as "possibly vulnerable." Fix: state what was observed and what was not tested.
- Mixing severity with priority. Fix: give both, and explain the business factors that change priority.
- Omitting scope and limitations. Fix: include both in every report so readers know the boundary.
- Including real personal data or credentials. Fix: redact all sensitive values and use fictional examples in training material.
- Writing one finding that combines several unrelated weaknesses. Fix: split them so each has one root cause and one fix.
- Forgetting a retest section. Fix: define what a fixed state looks like before remediation begins. See [[Retesting-Reports]].

---

## 8. How this note connects to the rest of Module 09

This note is the entry point. The next notes divide the module into three groups. The practice group covers [[Executive-Summary]], [[Technical-Summary]], [[Scope-and-Methodology-Report]], [[Testing-Limitations]], [[Findings-Structure]], [[Vulnerability-Description]], [[Severity-Classification]], [[CVSS-Scoring-in-Reports]], [[Business-Impact]], [[Technical-Impact]], [[Evidence-and-Screenshots]], [[Reproduction-Steps]], [[Proof-of-Concept]], [[Root-Cause-Analysis]], [[Remediation-in-Reports]], [[References-in-Reports]], [[Risk-Prioritization-Report]], [[Retesting-Reports]], [[Final-Report-Review]], [[Client-Presentation]], [[Responsible-Disclosure]], [[Report-Writing-Workflow]], and [[Quality-Checklist]]. The template group contains the nine reusable documents. Supporting concepts live in [[Reporting-in-Penetration-Testing]] and [[Evidence-Collection]] in Module 01.

Prerequisite domains use path text: `07-Web-Security/`, `05-Linux-and-Ethical-Hacking-Tools/`, and `01-Networking-Fundamentals/`.

---

## 9. A worked reporting example from a lab engagement

The following fictional example shows how the reporting workflow touches every phase of an assessment. It uses a lab network only. No real address, account, or data appears.

The engagement begins with a signed request. A fictional organization, Northwind Labs, asks a tester to assess one customer portal and one supporting API on an isolated internal network. The rules of engagement name the two assets, exclude the finance network, set a five-day window, and allow one low-privilege lab account. The tester copies those facts into the report skeleton on day one. The scope section is therefore written before any technical action, and it comes from the agreement rather than from memory. See [[Scope-and-Methodology-Report]].

On day two, the tester enumerates services and records output in a lab notebook. Each item gets a stable name. When a service looks interesting, the tester does not write a finding yet. The tester writes an observation with the command used, the timestamp, and the asset. This distinction matters because many observations are later rejected. An observation becomes a finding only after manual verification produces direct evidence.

On day three, the tester verifies the first weakness. A low-privilege lab account can request an order identifier belonging to another lab account and receive the record. The tester captures the response in a text file, takes a screenshot of the proxy view, and opens a finding file with the identifier PT-2026-001. The finding is filled immediately while the details are fresh: the asset, the endpoint, the observed behavior, the expected behavior, the preconditions, and four numbered reproduction steps. The tester writes "not demonstrated" for bulk extraction, modification, and access to other services. That single line prevents a later reader from overclaiming. See [[Vulnerability-Description]] and [[Reproduction-Steps]].

On day four, more findings are added and the tester scores each one. For PT-2026-001, the tester selects network attack vector, low attack complexity, no attack requirements, low privileges, no user interaction, and high confidentiality impact on the vulnerable system with no other impact. The vector is pasted into the FIRST calculator and the resulting score and label are recorded together. The tester does not round the score or choose a friendlier number. See [[CVSS-Scoring-in-Reports]].

On day five, the finding set is stable. The tester generates the findings index from the finding files, writes the technical summary, and then writes the executive summary. The executive summary says that six findings were confirmed, that one is High, and that the most important consequence is privacy exposure if the same flaw exists in production. It names PT-2026-001 by identifier. It states that the finance network was excluded and that no production system was tested. It asks the reader to approve a fix window and an owner. See [[Executive-Summary]] and [[Technical-Summary]].

Before delivery, an independent reviewer checks the draft. The reviewer opens every evidence file and confirms that each caption matches the content. The reviewer pastes every vector into the calculator and confirms the score and label. The reviewer finds two blockers: one finding has no reproduction steps, and the executive summary says six findings while the index has five. The author fixes both, and the reviewer confirms the corrections. The report is then delivered through the agreed channel with a delivery record. See [[Final-Report-Review]] and [[Quality-Checklist]].

Weeks later, the client deploys fixes and requests a retest under a new authorization. The tester repeats the original steps verbatim, captures fresh evidence with a retest identifier, and assigns statuses. PT-2026-001 is Verified Fixed because the second account now receives an authorization error. PT-2026-003 is Still Present because the verbose error remains. PT-2026-004 is Not Retested because its host was outside the retest window. The retest report closes the loop. See [[Retesting-Reports]].

This example shows why reporting is a process rather than a document. Each phase produces an input for the next. Scope frames evidence. Evidence supports findings. Findings produce scores and summaries. Review protects accuracy. Retest proves change. A tester who understands this chain can write a report that survives scrutiny.

---

## 10. Completion criteria and self-check

You have understood this note when you can answer the following questions without looking back.

1. What are the six questions every report answers?
2. Why is a report not the same as a scanner output file?
3. What is the difference between a finding, an observation, and a limitation?
4. Why must the executive summary and the technical summary be written differently?
5. Which three properties make a report trustworthy?
6. Why must a score always be displayed with a vector and a nomenclature label?
7. What does the retest loop add to the reporting process?
8. Why is it wrong to include real personal data in a training example?

Common mistakes made by beginners were listed earlier. A useful final habit is to read your own report as if you were a reviewer who was not present during the test. Ask whether every claim has evidence, whether every identifier matches, and whether every limitation is stated. If a sentence cannot be supported, remove it. If a field is blank, fill it or explain why it is not applicable. This habit is the fastest way to improve report quality.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 User Guide](https://www.first.org/cvss/v4.0/user-guide) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2025 edition. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
