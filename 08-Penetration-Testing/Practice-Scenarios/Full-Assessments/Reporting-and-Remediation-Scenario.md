---
title: Reporting and Remediation Scenario
aliases:
  - Reporting Remediation Lab
  - Final Report Scenario
tags:
  - penetration-testing
  - scenario
  - full-assessment
  - reporting
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Full-Assessments
difficulty: intermediate
---

# Reporting and Remediation Scenario

> [!info]+ Key idea
> In this scenario the learner turns a completed lab assessment into a professional report and a remediation plan with verification steps, then rehearses a retest without changing the real environment.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Reporting and Remediation Scenario. This scenario focuses on the final stage of the assessment lifecycle. The learner receives the evidence set from a completed fictional lab assessment and must produce a client-ready report, a remediation plan, and a retest plan. The learner does not perform new technical testing. The work is writing, analysis, and quality control.

A good report is the product that a client keeps. Technical skill has little value if findings are vague, overstated, or impossible to reproduce. This scenario trains the learner to write findings that are accurate, evidence based, business focused, and actionable. The learner also learns to recommend fixes that can be verified.

The deliverable is a complete report with an executive summary, findings, a remediation roadmap, and a retest checklist. The learner should use [[Final-Report-Review]] and [[Quality-Checklist]] as the standard.

## Difficulty Level

Intermediate. No new technical tooling is required. The learner needs the ability to read evidence files, understand CVSS v4.0, and write clear English. The challenge is precision. The learner must avoid exaggeration, must cite every claim, and must separate observed fact from inferred impact.

The learner should read [[Reporting-in-Penetration-Testing]], [[Findings-Structure]], [[Business-Impact]], [[CVSS-Scoring-in-Reports]], and [[Remediation-in-Reports]] before starting. A learner who struggled with earlier reports should review [[Technical-Summary]] and [[Executive-Summary]] first.

## Estimated Completion Time

Three to five hours. Reviewing the evidence set takes forty five minutes. Drafting findings takes ninety minutes. Writing the executive summary and scope takes thirty minutes. Building the remediation roadmap takes forty five minutes. Peer review and revision take forty five minutes. Cleanup and handover take fifteen minutes. The scenario can be done individually or in a peer review pair.

## Learning Objectives

After completing this scenario the learner can:

1. Translate technical evidence into a clear finding.
2. State a precondition and a business impact for every finding.
3. Assign a CVSS v4.0 Base vector with a written justification.
4. Write an executive summary that a non-technical reader understands.
5. Build a remediation roadmap ordered by risk and effort.
6. Define a verification step for each remediation.
7. Perform a peer review using a quality checklist.
8. Mark limitations honestly and avoid overstating results.

Each objective is checked by a reviewer who reads the report as if they were the client.

## Background Story

Northwind Labs completed the fictional infrastructure assessment from the previous scenario. The evidence folder is ready. The company now needs a final report for its training records and a remediation plan for the lab owners. The learner acts as the report author. A second learner acts as the reviewer.

The engagement letter requires that the report describe scope, limitations, findings, and remediation. It requires that all evidence stay fictional and that no credential value appear in the report. The letter also requires a retest plan that uses read-only verification where possible.

The story is fictional. No real client data is involved. The learner should write as if a busy manager will read the executive summary and an engineer will read the technical appendix. Both audiences need different detail.

## Lab Architecture

No new virtual machines are needed. The learner works on the attacker workstation with the evidence folder from [[Full-Infrastructure-Assessment-Scenario]]. The folder contains captured output files, interpretation notes, an activity log, a scanner configuration record, and a cleanup note. The learner may reconnect to the lab only to confirm a baseline fact, with instructor approval, and only with read-only commands.

The fictional infrastructure includes the five in-scope hosts and two out-of-scope assets from the earlier scenario. The report must state that the out-of-scope assets were not tested. The evidence folder is the single source of truth. If a claim is not supported by a file in the folder, it is removed.

Snapshots exist if a baseline check is needed. The virtual switch stays internal only.

## Required Software

The learner needs a Markdown editor and a CVSS v4.0 calculator from the official FIRST source. A spreadsheet tool is useful for the remediation roadmap. No offensive tool is required because no new testing occurs.

Illustrative CVSS vector text:

```text
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N
```

The learner explains that this is an illustrative Base vector. The metrics follow CVSS v4.0. Attack Requirements is present, User Interaction uses a passive value in a real vector, and there is no Scope metric. The learner should not copy this vector into a report without scoring the actual finding. It is shown only to illustrate format.

The learner should verify vector syntax with the official calculator before including it.

## Network Topology

No active testing is performed, so the diagram describes the information flow from evidence to report rather than network traffic. It shows how raw files become findings and how findings become a roadmap.

```mermaid
flowchart TD
  A["Evidence Folder"] -->|Trace each claim| B["Draft Findings"]
  B -->|Add severity and impact| C["Risk Ranked List"]
  C -->|Summarize| D["Executive Summary"]
  C -->|Define fixes| E["Remediation Roadmap"]
  E -->|Define checks| F["Retest Checklist"]
  D -->|Combine| G["Final Report"]
  F --> G
```

The learner should read the diagram as a production pipeline. Each stage depends on the one before it. A finding without evidence is blocked. A remediation without a verification step is incomplete. The final report contains all parts.

## Scope and Authorization

The fictional letter authorizes report writing from the existing evidence set and read-only baseline confirmation with instructor approval. It prohibits new active testing, credential use, and changes to any lab system. The learner writes the scope at the top of the report and in the review checklist.

Data handling remains strict. The report must not include credential values, session tokens, or real personal data. Names of fictional accounts are used only where necessary and are labeled as lab accounts. The learner follows [[Data-Handling-and-Privacy]] and [[Credential-Handling]].

The report states that results apply to the lab snapshot from a specific date. This limits reuse of the findings and is a standard part of [[Testing-Limitations]].

## Initial Conditions

The evidence folder is complete and the activity log is closed. The learner has read all files. Snapshots exist if a baseline check is needed. The reviewer is assigned. No report draft exists yet.

The learner first creates a claim list. Each claim is a sentence that the report might make. The learner marks each claim as supported, unsupported, or uncertain by looking for an evidence file. Unsupported claims are removed. Uncertain claims are either verified with a read-only check or moved to limitations.

The learner records the date and the report version number. Version control matters because peer review usually produces a second version. The learner names files with a version suffix.

## Starting Information

The learner starts with the evidence folder, the engagement letter, and the inventory from the assessment. The learner does not start with a preferred conclusion. The report is derived from evidence.

A useful first read is the activity log, because it shows what was authorized and what was actually done. The learner then reads each interpretation note alongside its raw file. The learner checks that the interpretation does not add a claim that the raw file does not support. Any mismatch is corrected before drafting.

The learner writes a one paragraph summary of the assessment outcome in plain language. This becomes the seed of the executive summary. The learner revises it after drafting findings so that it stays accurate.

## Reconnaissance Tasks

Reconnaissance here is evidence review. The learner opens every file in the evidence folder and records its purpose. The learner checks that file names match the index and that the index matches the report outline. A file not in the index is either added or removed.

The learner reviews the scanner configuration record to understand which checks ran and which did not. This prevents the report from implying coverage that did not happen. The learner records any gap as a limitation.

The learner reviews the cleanup note to confirm the lab was restored and logs were preserved. This fact belongs in the report appendix. The learner also confirms that no evidence left the lab.

The review ends with a written statement that the evidence set is complete enough to support the report. If it is not, the learner asks the instructor for the missing item rather than inventing one.

## Enumeration Tasks

The learner enumerates the findings. Each finding is entered into a table with columns for title, affected asset, precondition, observation, impact, evidence file, category, CVSS vector, and remediation. The table is the working draft. The learner fills each cell from evidence rather than memory.

The learner checks for duplicates. Two findings that describe the same root cause on two hosts may be merged into one finding with both assets listed. Two findings that share a category but have different causes remain separate. The learner records the merge decision in a change note.

The learner assigns an OWASP Top 10 2025 category where a web component is involved. The learner remembers that SSRF is inside A01:2025. For infrastructure findings the learner uses a plain category such as configuration or information disclosure.

The learner ends with a findings table that has no empty cells. An empty cell shows that evidence is missing and the finding is not ready.

## Vulnerability Analysis Tasks

The learner scores each finding with CVSS v4.0 using the official calculator. The learner reads [[CVSS-v4.0]] and [[CVSS-Metric-Groups-and-Calculation]] and applies the current metric names. The learner writes a justification that explains the key metrics in words. A vector without a justification is not acceptable.

The learner ranks findings by combining the Base score with business context. The learner records the context factors, such as whether the affected host is reachable from a user network and whether the exposed data is sensitive in a real deployment. The learner does not inflate a score to make a finding look important.

The learner checks threat context. The learner consults the CISA Known Exploited Vulnerabilities catalog and EPSS where a product version is involved, without quoting a fixed catalog count. The learner records these as prioritization inputs, not as proof of exploitability.

The learner marks any finding that relies on low confidence evidence as a lead in an appendix rather than a formal finding. This protects the report from weak claims.

## Exploitation Validation Tasks

No exploitation occurs in this scenario. Validation is report level. The learner checks that each finding's reproduction steps use only commands that appear in the activity log. If a step is not in the log, it is removed. The learner checks that no reproduction step requires a credential value that was not provided.

The learner verifies that impact statements match observations. If a finding observed a verbose banner, the impact is information disclosure, not remote code execution. The learner rewrites any statement that overstates the result. This is the most common quality failure in student reports.

The learner verifies that remediation advice is proportional. A recommendation to rebuild the whole domain for a header disclosure would be rejected. The learner recommends the smallest change that removes the risk.

The learner records a validation note that lists each finding checked and the result. The note is part of the peer review package.

## Privilege Analysis Tasks

Privilege analysis in the report means stating whether a finding changes access level. The learner classifies each finding as no privilege change, horizontal exposure, or vertical escalation potential. The learner uses only evidence to decide. A finding that exposed configuration detail is no privilege change. A finding that allowed access to a peer user's data is horizontal exposure.

The learner states that no privilege escalation was performed during the assessment. If a finding could enable escalation in a real deployment, the learner writes that as potential impact with an explicit precondition. The report does not claim that escalation was demonstrated.

The learner recommends privilege related remediation where evidence supports it, such as removing an unnecessary group membership or restricting a management interface. Each recommendation includes a read-only verification step. See [[Privilege-Boundary-Analysis]] and [[Demonstrating-Access-vs-Impact]].

## Evidence Collection Tasks

The learner does not collect new technical evidence. The learner packages the existing evidence for handover. The package contains the evidence folder, the activity log, the scanner configuration, the cleanup note, and this report. The learner records a table of contents for the package.

The learner verifies that no file in the package contains a credential value or a session token. The learner checks for common label words and reviews matches by context. If a value is found, the learner removes it and records the removal in a change note. The learner never reproduces the value in the note.

The learner records hashes of the report files if the instructor requires them. The learner explains that hashes detect accidental edits during review. The learner does not claim that a hash proves authenticity.

The package is complete when a reviewer can open any finding, follow its evidence reference, and see the supporting output. The learner follows [[Evidence-Management-ROE]] and [[Evidence-and-Screenshots]].

## Reporting Tasks

This section is the main work. The learner writes the final report in the structure of [[Network-Penetration-Test-Report-Template]] adapted to the infrastructure scenario. The executive summary is one page and uses business language. It states what was tested, the main risks, and the next steps. It does not include technical jargon.

The scope section names the five in-scope hosts and the two excluded assets. The methodology section lists the phases and the tools at a high level. The limitations section states that no credential access, destructive action, or out-of-scope testing occurred. The findings section uses the working table. Each finding has reproduction steps drawn from the activity log.

The remediation roadmap orders actions by risk and effort. The learner uses four bands: immediate, short term, medium term, and long term. Each row names the action, the owner role, the affected asset, and the verification method. The learner reads [[Remediation-in-Reports]] and [[Risk-Prioritization-Report]].

The retest checklist lists one read-only check per remediation. For a header change the check is a header request. For a permission change the check is a listing. For a service restriction the check is a connection attempt from the lab attacker. The learner states that a retest requires a new authorization letter.

The learner performs peer review with [[Quality-Checklist]]. The reviewer checks accuracy, evidence traceability, severity justification, and clarity. The learner revises the report and saves a final version.

## Expected Observations

A well written finding looks like the following illustrative example. Actual content must come from the learner's evidence.

```text
### Verbose Server Header on lab-web

Affected asset: 192.168.56.61
Precondition: An attacker can send an HTTP request to the host.
Observation: The response header disclosed the framework name.
Impact: Technology detail is exposed, which can reduce an attacker's reconnaissance effort.
Evidence: web-headers-lab-web.txt
Severity: CVSS v4.0 Base, low, vector justified in appendix.
Remediation: Remove or genericize the header. Verify with curl -I.
```

The learner interprets this as a complete finding. Every factual sentence cites a file. The impact matches the observation. The remediation is small and has a verification step. A finding that claimed remote code execution from a header would fail review.

## Hints

If a claim has no evidence file, remove it. If two findings look similar, check whether they share a root cause before merging. If a CVSS vector feels hard, write the metrics in words first and then map them to symbols with the official calculator.

If the executive summary uses a technical term, rewrite it in plain language. If the remediation advice is expensive, look for the smallest change that removes the risk. If the reviewer finds an error, fix it and save a new version rather than editing silently.

When in doubt, state less. A short accurate report is better than a long exaggerated one.

## Common Mistakes

The first mistake is copying tool output into the report without interpretation. The second mistake is claiming impact that the evidence does not support. The third mistake is using an old CVSS v3 vector in a v4.0 report.

A fourth mistake is writing an executive summary full of acronyms. A fifth mistake is giving generic remediation such as patch everything. A sixth mistake is forgetting the limitations section. A seventh mistake is omitting the retest authorization requirement.

Learners also forget to redact session values from evidence. Finally, some learners treat peer review as a formality. A reviewer who finds no issues may not have looked closely. The learner should invite specific checks rather than asking whether the report is good.

## Cleanup Instructions

No technical lab changes occur in this scenario. The learner closes the report package and confirms that all files are in the lab folder. The learner verifies that no credential value appears in the package. The learner records the final report version and the review date.

If a baseline read-only check was performed with approval, the learner confirms the session is closed. The virtual switch remains internal only. The learner does not clear logs. The handover note states that the report and evidence package are complete and that the lab was already restored during the earlier scenario.

The learner follows [[Cleanup-and-Restoration]] for the handover record even though no active test occurred in this scenario.

## Discussion Questions

1. Why must every finding cite an evidence file?
2. How does a precondition change the way a reader interprets a finding?
3. What is the difference between observed impact and potential impact?
4. Why should remediation advice include a verification method?
5. How does business context change a risk ranking when two findings have the same CVSS score?
6. What belongs in the limitations section and why does it build trust?
7. Why does a retest need a new authorization letter even for read-only checks?

## Further Learning Resources

The learner should read [[Reporting-in-Penetration-Testing]], [[Executive-Summary]], [[Findings-Structure]], [[Business-Impact]], [[CVSS-Scoring-in-Reports]], [[Remediation-in-Reports]], [[Risk-Prioritization-Report]], [[Retesting-Reports]], [[Final-Report-Review]], and [[Quality-Checklist]]. The source assessment is [[Full-Infrastructure-Assessment-Scenario]].

For standards, consult FIRST CVSS v4.0, NIST SP 800-115, and the OWASP Web Security Testing Guide. The learner should also review [[Responsible-Disclosure]] for the handling of sensitive findings. Repeating the peer review with a different reviewer is a safe way to improve writing quality.

## Cross-References

- Reporting: [[Reporting-in-Penetration-Testing]], [[Findings-Structure]], [[Business-Impact]], [[Final-Report-Review]]
- Scoring: [[CVSS-v4.0]], [[CVSS-Scoring-in-Reports]], [[Risk-Prioritization-Report]]
- Follow up: [[Remediation-in-Reports]], [[Retesting-Reports]], [[Responsible-Disclosure]]
- Source: [[Full-Infrastructure-Assessment-Scenario]]

## References

- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/) - FIRST. Accessed 2026-11-26.
