---
title: OWASP Top 10 2025 Overview
module: Security Standards and Frameworks
category: OWASP
difficulty: Beginner
tags:
  - owasp
  - top-10
  - 2025
  - risk
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/
  - https://owasp.org/Top10/2025/0x00_2025-Introduction/
  - https://owasp.org/www-project-top-ten/
---

# OWASP Top 10 2025 Overview

> [!info]+ Key idea
>
> The OWASP Top 10 2025 is the current edition of the most widely used web application risk awareness list. It names ten categories, adds two new ones, and folds server-side request forgery into Broken Access Control. It is a starting point for a security program, not a complete standard.

## Introduction

The OWASP Top 10 is a standard awareness document for developers and web application security. It represents a broad consensus about the most critical security risks to web applications. The 2025 edition is the eighth installment. It replaces the 2021 edition as the current list.

Teams use the Top 10 to start a conversation. Developers learn the names of common risks. Managers see where to invest. Testers build a baseline test plan. Tools align their finding categories. That shared vocabulary is the main value.

This note gives a map of the 2025 list. Each of the ten categories has its own note in this domain, from [[05-A01-2025-Broken-Access-Control|A01]] to [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]]. [[15-Top-10-2021-to-2025-Comparison|The comparison note]] explains the move from 2021 to 2025. [[16-OWASP-API-Security-Top-10-2023-Overview|The API note]] covers API-specific risks.

> [!warning]+ Use the current names
>
> The 2025 list renamed A07 to Authentication Failures and A09 to Security Logging and Alerting Failures. A10 is new. Older names such as Identification and Authentication Failures belong only to historical discussion.

## The Ten Categories

The table lists each category with its rank, the number of mapped Common Weakness Enumerations (CWEs), and the average incidence rate reported by OWASP. A CWE is a catalog entry describing a software weakness type. Incidence rate is the share of tested applications with at least one instance of a weakness in that category.

| Rank | Category | CWEs | Avg incidence | One-line meaning |
|---:|---|---:|---:|---|
| A01 | Broken Access Control | 40 | 3.74% | Users act beyond their permissions |
| A02 | Security Misconfiguration | 16 | 3.00% | Wrong or weak settings across the stack |
| A03 | Software Supply Chain Failures | 6 | 5.72% | Compromise in dependencies, builds, or distribution |
| A04 | Cryptographic Failures | 32 | 3.80% | Missing or weak protection of data |
| A05 | Injection | 37 | 3.08% | Untrusted input reaches an interpreter |
| A06 | Insecure Design | 39 | 1.86% | Missing or ineffective controls by design |
| A07 | Authentication Failures | 36 | 2.92% | Weak identity proof or session handling |
| A08 | Software or Data Integrity Failures | 14 | 2.75% | Untrusted code or data treated as trusted |
| A09 | Security Logging and Alerting Failures | 5 | 3.91% | Events not recorded or not acted upon |
| A10 | Mishandling of Exceptional Conditions | 24 | 2.95% | Errors and unusual states handled badly |

The numbers are useful but easy to misread. A03 has the highest average incidence among tested applications, yet it has only a handful of mapped CVEs because testing for supply chain compromise is hard. A05 has the largest number of related CVEs because cross-site scripting and SQL injection have been studied for decades. A category's rank combines data and a community survey. It is not a pure count of findings.

## Reading the Score Tables

Each category page includes a score table with eight columns. A reader who understands those columns can compare categories fairly.

Mapped CWEs is the number of weakness entries the team assigned to the category. A larger number does not automatically mean a larger risk. A01 has 40 CWEs because access control weaknesses vary widely across languages and frameworks. A09 has only five because logging failures are harder to observe.

Maximum incidence rate is the highest share of applications with at least one instance among the contributors. Average incidence rate is the mean across contributors. A high maximum with a low average tells us that some environments are much worse than others.

Maximum coverage is the highest share of testing harnesses able to find the weakness. Average coverage shows how often a category is actually tested. A category with low coverage may be underrepresented in the data.

Weighted exploit and impact scores come from CVSS data mapped to the category's CWEs. Exploit score describes how easily the weakness can be triggered. Impact score describes the technical consequence. A high exploit score with a low impact score points to frequent, low-consequence findings. The reverse points to rare but severe ones.

Total occurrences and total CVEs measure volume. Occurrences count findings in contributed data. CVEs count public vulnerability records linked to the CWEs. A05 has more than 62,000 CVEs, far more than any other category, because cross-site scripting alone accounts for tens of thousands.

No single column determines rank. The team combined incidence, exploit, impact, CVE data, and survey input. A reader should keep that combination in mind when comparing two categories.

## A01:2025 Broken Access Control

Access control enforces policy so users cannot act outside their permissions. Failure leads to unauthorized reading, modification, or destruction of data, or to business functions outside a user's limits. Common forms include insecure direct object references, missing checks on create, update, and delete operations, privilege elevation, metadata tampering, permissive cross-origin resource sharing (CORS), and force browsing. The 2025 edition folds server-side request forgery (SSRF) into this category because both are failures to enforce limits on what a request may reach. OWASP reports that 100% of tested applications had some form of broken access control. See [[05-A01-2025-Broken-Access-Control]].

## A02:2025 Security Misconfiguration

A system is misconfigured when settings leave it exposed. Examples include unnecessary services and ports, unchanged default accounts, enabled debug features, directory listing, verbose error messages, insecure cloud storage permissions, and missing security headers. The category rose from fifth in 2021 to second in 2025 because more application behavior now comes from configuration. OWASP notes 16 CWEs and more than 719,000 occurrences, including CWE-16 Configuration and CWE-611 improper restriction of XML external entity reference. See [[06-A02-2025-Security-Misconfiguration]].

## A03:2025 Software Supply Chain Failures

This category expands the 2021 category Vulnerable and Outdated Components. It now covers compromise across the whole ecosystem of dependencies, build systems, and distribution infrastructure. It ranked first in the community survey. It has few mapped CVEs but the highest average exploit and impact scores. OWASP calls out untracked transitive dependencies, unmaintained components, weak change control, poor separation of duties in pipelines, and CI/CD systems that are weaker than the systems they build. See [[07-A03-2025-Software-Supply-Chain-Failures]].

## A04:2025 Cryptographic Failures

This category covers missing or weak cryptography, key leakage, and related errors. It fell from second to fourth. OWASP reports 32 CWEs and an average incidence of 3.80%. Common issues include cleartext transmission, deprecated hashes such as MD5 and SHA-1, weak random number generation, reused initialization vectors, hard-coded keys, and missing transport layer security (TLS) enforcement. The category often leads to sensitive data exposure or system compromise. See [[08-A04-2025-Cryptographic-Failures]].

## A05:2025 Injection

Injection happens when untrusted input reaches an interpreter and is treated as commands. It fell from third to fifth but remains heavily tested, with 37 CWEs and more than 62,000 related CVEs. Cross-site scripting appears with high frequency and lower impact. SQL injection appears less often with higher impact. Other forms include command, Lightweight Directory Access Protocol (LDAP), Object Relational Mapping (ORM), Expression Language, and XML injection. Prompt injection in large language models is a related class handled in the OWASP LLM Top 10, not in this category. See [[09-A05-2025-Injection]].

## A06:2025 Insecure Design

Insecure design means missing or ineffective security controls. It is a design flaw, not an implementation defect. A perfect implementation cannot fix it. The category slid from fourth to sixth as misconfiguration and supply chain risks overtook it. OWASP calls for threat modeling, secure design patterns, reference architectures, and requirements work before code. Business logic flaws, such as a booking flow that ignores a group size limit, belong here. See [[10-A06-2025-Insecure-Design]].

## A07:2025 Authentication Failures

Authentication failures let an attacker be recognized as an invalid user. The category keeps its rank but changes its name from Identification and Authentication Failures. It has 36 CWEs. Common issues include credential stuffing, brute force, default passwords, weak recovery flows, weak or missing multi-factor authentication, session identifiers in URLs, session reuse after login, and poor token invalidation. Standardized authentication frameworks appear to be reducing occurrences. See [[11-A07-2025-Authentication-Failures]].

## A08:2025 Software or Data Integrity Failures

This category stays eighth with a clarifying name change from Software and Data Integrity Failures. It focuses on trust boundaries and integrity verification at a lower level than A03. Examples include plugins from untrusted sources, unsigned auto-updates, insecure continuous integration and continuous delivery (CI/CD) pipelines, and insecure deserialization. It has 14 CWEs including CWE-502 Deserialization of Untrusted Data. See [[12-A08-2025-Software-or-Data-Integrity-Failures]].

## A09:2025 Security Logging and Alerting Failures

This category stays ninth. The name change emphasizes alerting, because logs that no one reads have little value. It has five CWEs and only 723 related CVEs, yet OWASP notes it can be very impactful for visibility and forensics. Teams reach it through the community survey because it is hard to test automatically. Failures include missing audit events, unclear messages, unprotected log integrity, no monitoring, no alert thresholds, and too many false positives. See [[13-A09-2025-Security-Logging-and-Alerting-Failures]].

## A10:2025 Mishandling of Exceptional Conditions

This is a new category for 2025. It contains 24 CWEs covering improper error handling, logical errors, failing open, and other abnormal conditions. OWASP notes that some of these CWEs were previously treated as general code quality issues and that a specific category gives better guidance. Examples include verbose error messages, unhandled missing parameters, null pointer dereference, and failure to roll back a partial transaction. See [[14-A10-2025-Mishandling-of-Exceptional-Conditions]].

## Category Evolution at a Glance

The table below shows where each 2025 category came from. Exact mapping is covered in [[15-Top-10-2021-to-2025-Comparison|the comparison note]].

| 2025 category | 2021 origin | Change type |
|---|---|---|
| A01 Broken Access Control | A01 Broken Access Control | Same name, SSRF absorbed |
| A02 Security Misconfiguration | A05 Security Misconfiguration | Renumbered upward |
| A03 Software Supply Chain Failures | A06 Vulnerable and Outdated Components | Expanded scope and renamed |
| A04 Cryptographic Failures | A02 Cryptographic Failures | Renumbered downward |
| A05 Injection | A03 Injection | Renumbered downward |
| A06 Insecure Design | A04 Insecure Design | Renumbered downward |
| A07 Authentication Failures | A07 Identification and Authentication Failures | Name shortened |
| A08 Software or Data Integrity Failures | A08 Software and Data Integrity Failures | Name clarified |
| A09 Security Logging and Alerting Failures | A09 Security Logging and Monitoring Failures | Name changed to stress alerting |
| A10 Mishandling of Exceptional Conditions | No direct 2021 category | New, with CWEs from several places |

The table shows why old reports cannot be compared directly with new ones. A 2021 report with an A10 finding refers to Server-Side Request Forgery. A 2025 report with an A10 finding refers to Mishandling of Exceptional Conditions. The identifier A10 means something different in the two editions. Any trend report must translate categories before comparing counts.

## How the Categories Relate

The categories are not independent. The diagram below groups them by where they usually originate.

```mermaid
flowchart TD
  DESIGN["Design and requirements"] --> A06["A06 Insecure Design"]
  DESIGN --> A01["A01 Broken Access Control"]
  CODE["Implementation"] --> A05["A05 Injection"]
  CODE --> A04["A04 Cryptographic Failures"]
  CODE --> A10["A10 Exceptional Conditions"]
  CODE --> A08["A08 Integrity Failures"]
  IDENTITY["Identity"] --> A07["A07 Authentication Failures"]
  RUNTIME["Deployment and operation"] --> A02["A02 Security Misconfiguration"]
  RUNTIME --> A09["A09 Logging and Alerting"]
  ECOSYSTEM["Ecosystem"] --> A03["A03 Supply Chain Failures"]
  A01 --> SSRF["SSRF inside A01"]
```

The diagram shows four origins. Design choices drive A06 and often A01. Code drives A05, A04, A10, and A08. Identity handling drives A07. Deployment and operation drive A02 and A09. The ecosystem drives A03. The arrow from A01 to SSRF marks the 2025 consolidation.

Overlap is expected. An insecure design can produce an injection flaw. A misconfiguration can expose data that cryptography should have protected. The categories organize guidance; they do not create sharp boundaries in real systems.

## What Changed in 2025

Three structural changes define the edition.

1. Two new categories. A03 Software Supply Chain Failures expands a narrower 2021 category. A10 Mishandling of Exceptional Conditions replaces a general code-quality view with a specific risk category.
2. One consolidation. SSRF moved into A01 Broken Access Control. It was A10 in the 2021 list.
3. Two renames. A07 became Authentication Failures. A09 became Security Logging and Alerting Failures.

Several rank changes followed. A02 rose from fifth to second. A03 rose from ninth to third. A04 fell from second to fourth. A05 fell from third to fifth. A06 fell from fourth to sixth. A01, A07, A08, and A09 kept their positions.

Data collection also changed. The team analyzed 589 CWEs, up from almost 400 in 2021. It capped categories at 40 CWEs. It counted the share of applications with at least one instance of a weakness instead of raw frequency. Contributors supplied data for more than 2.8 million applications. Eight categories came from data and two from the community survey.

## How to Use the Top 10

A practical sequence looks like this.

1. Publish the current list so everyone uses the same names.
2. Map existing findings from scanners and tests to the ten categories.
3. Pick the two or three categories most relevant to the application's data and exposure.
4. Write security requirements for those categories using ASVS; see [[27-ASVS|ASVS]].
5. Add test cases from WSTG; see [[28-WSTG|WSTG]].
6. Track fixes and re-test. Use the list for reporting, not for scoring individual developers.

The Top 10 works poorly as a checklist with boxes to tick. It works well as a curriculum and a reporting structure. A team that eliminates A05 injection but ignores A01 access control is not secure.

> [!important]+ Awareness, not assurance
>
> OWASP describes the Top 10 as an awareness document. Passing a Top 10 based review does not prove an application is secure. Verification needs ASVS-level requirements and WSTG-level testing.

## A Local Findings Parser

The script below reads a local JSON file of security findings and groups them by Top 10 category. It demonstrates how a team can produce a simple report without a commercial tool.

Purpose: summarize local findings by OWASP Top 10 2025 category. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
import json
from collections import Counter
from pathlib import Path

FINDINGS = Path("findings.json")

SAMPLE = [
    {"title": "IDOR on account endpoint", "category": "A01"},
    {"title": "Verbose stack trace", "category": "A02"},
    {"title": "Old dependency", "category": "A03"},
    {"title": "IDOR on document endpoint", "category": "A01"}
]

def main():
    if not FINDINGS.exists():
        FINDINGS.write_text(json.dumps(SAMPLE, indent=2), encoding="utf-8")
    data = json.loads(FINDINGS.read_text(encoding="utf-8"))
    counts = Counter(item["category"] for item in data)
    for code, count in sorted(counts.items()):
        print(f"{code}: {count}")

if __name__ == "__main__":
    main()
```

The `Counter` built-in counts findings per category code. The script creates a synthetic file on first run. Expected output format is one line per category with a count, so the sample prints A01: 2, A02: 1, and A03: 1. Error handling is minimal; a missing category key raises an exception. Security considerations: findings may reveal sensitive system details, so store the file in a controlled location. Limitations: the script trusts the category labels and does not validate them against the official list. Testing method: add a finding with an invalid category and confirm the script still counts it, then decide whether validation is needed.

## Building a Training Program from the List

The Top 10 is often used as a training curriculum. A good program moves from awareness to practice.

For awareness, run a short session on each category. Use the definition, one attack scenario, and one prevention measure. Keep the session under 30 minutes. New developers can then recognize the vocabulary in code reviews and tool reports.

For practice, use a local vulnerable application. [[33-Juice-Shop-and-WebGoat|Juice Shop and WebGoat]] provide exercises mapped to common weaknesses. Ask learners to find one instance of each category in the local application, then write the fix. A learner who has changed vulnerable code understands the control far better than one who has only read about it.

For reinforcement, add questions to code review. A reviewer who sees a new database query asks whether it is parameterized. A reviewer who sees a new URL parameter asks whether the object is checked against the caller. Over time these questions become habits.

Management reporting should use the same categories. A dashboard that groups findings by 2025 category gives a stable view across quarters. It must also state the tool coverage, because a drop in findings may mean a scanner was turned off rather than a flaw fixed.

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, the OWASP Top 10 2025 is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of the OWASP Top 10 2025 commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[15-Top-10-2021-to-2025-Comparison|Comparison]], [[16-OWASP-API-Security-Top-10-2023-Overview|API overview]].

## Common Mistakes

- Using 2021 names in a 2025 report. State the edition and use exact names.
- Treating SSRF as a separate current Top 10 category. It is inside A01:2025.
- Ranking teams by finding counts. Counts reflect testing effort as much as security.
- Assuming a low incidence rate means low danger for a specific system.
- Treating the list as a regulation. It is guidance.
- Skipping the community survey context. Some important risks are hard to test automatically.

## Limitations of the List

The Top 10 has real limits. First, ten categories cannot cover every weakness. An application may fail because of a business logic flaw that maps awkwardly to any category. Second, the list is biased toward what tools can test. Design flaws and novel attacks appear late in the data. Third, categories overlap. A single root cause can produce findings in two categories, which complicates metrics.

Fourth, the list says nothing about severity thresholds for a particular organization. The same category can be critical for a bank and minor for a personal site. Fifth, the ranked order invites misuse. A team may celebrate moving from A01 to A02 without noticing that both are severe. OWASP itself describes the ranking as data-informed rather than blindly data-driven and uses a survey to correct gaps.

The right response is not to dismiss the list. It is to use it for what it is: a shared, maintained map of common risks. Combine it with ASVS for requirements, WSTG for testing, and threat modeling for design.

## Summary

The OWASP Top 10 2025 names ten categories and reflects changes in how software is built. A01 stays first, A02 and A03 rise, A10 is new, SSRF moves into A01, and two names change. Use the list to frame requirements, testing, and reporting, then go deeper with the individual notes in this domain.

## References

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 project page](https://owasp.org/www-project-top-ten/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025 GitHub repository](https://github.com/OWASP/Top10) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [MITRE Common Weakness Enumeration](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-27.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. Accessed 2026-11-27.
