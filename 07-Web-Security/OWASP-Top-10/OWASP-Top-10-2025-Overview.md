---
title: OWASP Top 10 2025 Overview
aliases:
  - OWASP Top Ten 2025
  - Top 10 2025
tags:
  - web-security
  - owasp
  - risk-framework
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP Top 10 2025 Overview

The Open Web Application Security Project (OWASP) Top 10 is a standard awareness document for web application security. It lists the ten most critical risks to web applications. The current release is the 2025 edition, the eighth installment of the project. This note explains what the list is, how OWASP builds it, what the 2025 categories are, and how a student or engineer should use it. It is the entry point to the ten category notes in this folder.

> [!info]+ Key idea
>
> The OWASP Top 10 is a prioritized, evidence-informed list of the ten most critical web application security risks. The 2025 release is current. It is a starting point for learning and for building an application security program, not a complete control catalogue or a compliance law.

## Fundamentals

### What the OWASP Top 10 is

OWASP is a nonprofit foundation that works to improve the security of software. It publishes free, openly licensed documentation. The Top 10 is its best-known project. First released in 2003, the list is refreshed roughly every three to four years. Editions appeared in 2003, 2004, 2007, 2010, 2013, 2017, 2021, and 2025. Each edition reflects the data and the expert opinion of that period.

The list groups weaknesses into ten categories. A category is a label for a cluster of related Common Weakness Enumerations (CWEs). A CWE is a standardized description of a software weakness, maintained by MITRE. For example, CWE-89 describes SQL injection, and CWE-79 describes cross-site scripting (XSS). Grouping CWEs helps people reason about root causes instead of isolated bug names.

The purpose of the list is awareness. It tells developers, testers, managers, and executives which risks deserve attention first. It is deliberately short. A short list is memorable and drives conversation. OWASP states that the Top 10 is not a complete list of all web risks. It does not replace testing, threat modeling, or a full control framework such as [[OWASP-ASVS]].

### Why the list matters in cybersecurity

Web applications sit at the boundary between an untrusted internet and valuable internal data. A single flawed request handler can expose customer records, bypass payments, or grant administrator access. The Top 10 focuses attention on the failure patterns that most often lead to those outcomes.

Three groups use the list in different ways. Developers use it to learn which mistakes to avoid. Security testers use it to structure an assessment and to report findings in a common language. Managers use it to communicate risk and to justify investment. A shared vocabulary reduces friction. When a tester reports a broken access control finding, the developer, the manager, and the auditor understand the same idea.

> [!note]+ Related resource
>
> The API Security Top 10 is a separate list for application programming interfaces (APIs). The current release is the 2023 edition, summarized in [[OWASP-API-Security-Top-10-2023-Overview]]. Do not confuse the two lists.

### Terminology you must know

- Vulnerability (a weakness in an application that an attacker can exploit).
- Threat (a potential cause of harm, such as an attacker or a malicious insider).
- Risk (the chance that a threat exploits a vulnerability and causes harm).
- CWE (Common Weakness Enumeration, a catalogue of software weakness types).
- CVE (Common Vulnerabilities and Exposures, an identifier for a specific known vulnerability in a specific product).
- CVSS (Common Vulnerability Scoring System, a method for scoring severity).
- Root cause (the underlying reason a weakness exists, such as a missing authorization check).
- Symptom (the visible outcome, such as exposed data).

OWASP deliberately favors root-cause categories where possible. This is why recent editions use names such as Cryptographic Failures rather than the older symptom name Sensitive Data Exposure. Understanding the difference helps you choose a fix that removes the cause instead of hiding the symptom.

## Technical internals

### How OWASP builds the list

The 2025 edition is data-informed but not blindly data-driven. OWASP collected data from more than 2.8 million applications contributed by organizations including Accenture, Bugcrowd, Contrast Security, Semgrep, Sonar, Veracode, and Wallarm. The dataset covers 589 CWEs, a large increase from roughly 400 in 2021 and about 30 in 2017. OWASP capped each category at 40 CWEs for training clarity. The ten categories contain 248 CWEs in total.

Prevalence is the key metric. OWASP counts the percentage of tested applications with at least one instance of a CWE. It ignores how many times the CWE appears in one application. A single instance and four thousand instances count the same. This choice avoids bias from automated tools that report every occurrence and manual testers who report a class once.

OWASP also uses CVE data to estimate exploitability and technical impact. It extracted CVSS exploit and impact scores from OWASP Dependency Check, mapped them to CWEs, and weighted results across CVSS v2 and v3. It did not use CVSS v4 for the 2025 ranking because that version no longer exposes separate exploit and impact scores in a comparable way. The methodology is documented in the official introduction.

Data alone cannot see new or hard-to-test risks. OWASP therefore ranks eight categories from data and promotes two through a community survey of practitioners. The survey asks what professionals see in real work that automated tests may miss. This balance is why a low-frequency category can still rank highly. A03:2025 Software Supply Chain Failures has the fewest occurrences in the data but the highest average exploit and impact scores, and it was strongly favored in the survey.

### The verified 2025 categories

The table below lists the current categories in rank order, with the 2021 rank where relevant. These names are verified against the official OWASP introduction.

| Rank 2025 | Category | Rank 2021 | Change |
|---:|---|---:|---|
| A01 | Broken Access Control | A01 | Keeps first place; SSRF folded in |
| A02 | Security Misconfiguration | A05 | Moved up three places |
| A03 | Software Supply Chain Failures | A06 (expanded) | Broader scope and new name |
| A04 | Cryptographic Failures | A02 | Fell two places |
| A05 | Injection | A03 | Fell two places |
| A06 | Insecure Design | A04 | Fell two places |
| A07 | Authentication Failures | A07 | Renamed from Identification and Authentication Failures |
| A08 | Software or Data Integrity Failures | A08 | Slight name change |
| A09 | Security Logging and Alerting Failures | A09 | Renamed from Security Logging and Monitoring Failures |
| A10 | Mishandling of Exceptional Conditions | none | New category |

The official introduction reports an average prevalence of 3.73 percent of applications for A01, 3.00 percent for A02, 3.80 percent for A04, and 38 CWEs for A05. A01 holds 40 CWEs, the maximum. A03 and A09 contain five CWEs each. A10 contains 24 CWEs focused on improper error handling, logical errors, failing open, and abnormal conditions.

> [!important]+ Verified fact
>
> Server-Side Request Forgery (SSRF) is not a standalone category in 2025. It was A10:2021. OWASP folded it into A01:2025 Broken Access Control. When you read an older article that calls SSRF a Top 10 category, translate it to A01:2025. The detailed mapping is in [[OWASP-Top-10-2021-to-2025-Comparison]].

### How categories relate to the request lifecycle

A web request crosses several trust boundaries. Different categories tend to appear at different points. The diagram below maps common weaknesses to the stage where they occur.

```mermaid
flowchart TD
  C["Client browser"] --> N["Network and TLS"]
  N --> G["Gateway and routing"]
  G --> M["Middleware authentication"]
  M --> L["Business logic"]
  L --> D["Database and file store"]
  L --> R["Response and browser rendering"]
  N --> A04["A04 Cryptographic Failures"]
  G --> A02["A02 Security Misconfiguration"]
  M --> A07["A07 Authentication Failures"]
  L --> A01["A01 Broken Access Control"]
  L --> A05["A05 Injection"]
  L --> A10["A10 Exceptional Conditions"]
  D --> A08["A08 Integrity Failures"]
  R --> A05b["A05 Injection and XSS"]
  C --> A09["A09 Logging and Alerting"]
```

In the diagram, each arrow points from a normal stage to the risk that can arise there. Transport weaknesses appear under Cryptographic Failures. Routing and deployment mistakes appear under Security Misconfiguration. Authorization mistakes appear under Broken Access Control. Untrusted data that reaches an interpreter appears under Injection. Logging failures span the whole flow because they concern what the system records and reports.

## Security analysis

### What the list does well

The Top 10 converts a large body of weakness data into a memorable set of themes. It is free and openly licensed. It is broad enough to apply to most technologies. It emphasizes root causes, which points toward durable fixes. It is revised as evidence changes, so it does not freeze practice in time.

The category structure also supports tooling and training. Because each category groups CWEs, a team can choose the CWEs relevant to its language or framework. OWASP explicitly created this structure so that part of the list remains usable when some CWEs do not apply to a stack.

### Limitations and common misconceptions

1. The Top 10 is not exhaustive. Many serious risks, such as business logic abuse and denial of service, are outside it.
2. The Top 10 is not a standard with precise pass and fail criteria. It is an awareness document. Do not claim compliance with it in the way you would claim compliance with a formal standard.
3. Rank is not a measure of your own risk. A category ranked tenth can be your highest risk if your application has that weakness.
4. Categories overlap. The introduction acknowledges that ten categories cannot avoid overlap. A single bug can map to more than one CWE.
5. The data is limited to what tools can test. Low-frequency categories may be underrepresented.
6. The list does not tell you how to fix a specific bug. It points you to guidance such as the [[OWASP-Cheat-Sheet-Series]] and to testing methods such as the [[OWASP-WSTG]].

> [!warning]+ Avoid this mistake
>
> Do not treat the Top 10 as a checklist to complete once. Use it as a lens for design reviews, code reviews, and test planning. Then use ASVS for detailed verification requirements and SAMM for program maturity. Those three resources are linked from this note.

### Where to start in an assessment

A structured approach works best. First inventory the application and its trust boundaries. Then map known findings to categories. Then select test cases from the Web Security Testing Guide. Finally verify fixes against ASVS requirements. This sequence turns a broad list into repeatable work. The [Practical Labs directory](../Practical-Labs/) contains local exercises that follow the same pattern.

## Practical implementation

### Mapping a finding to a category

When you write a report, map the technical finding to a CWE, then to a Top 10 category. For example:

- An endpoint returns another user's invoice when you change an identifier. The CWE is CWE-639 (Authorization Bypass Through User-Controlled Key). The category is A01:2025 Broken Access Control.
- A form concatenates input into a SQL query. The CWE is CWE-89. The category is A05:2025 Injection.
- A debug endpoint is exposed in production with default credentials. Likely CWEs include CWE-1188 (Insecure Default Initialization of Resource) and CWE-16 (Configuration). The category is A02:2025 Security Misconfiguration.

Record the version of the list you used. Write "OWASP Top 10 2025, A01" rather than "OWASP Top 10, A01". This prevents confusion with older reports.

### A simple triage script

The Python snippet below shows a small, illustrative mapping helper. It is not a scanner. It demonstrates how a team might tag findings during a local exercise. Use dummy findings only.

```python
# Illustrative mapping helper for a local lab, not a scanner.
FINDING_TO_CATEGORY = {
    "idor": "A01:2025 Broken Access Control",
    "ssrf": "A01:2025 Broken Access Control",
    "misconfig": "A02:2025 Security Misconfiguration",
    "outdated_dependency": "A03:2025 Software Supply Chain Failures",
    "weak_cipher": "A04:2025 Cryptographic Failures",
    "sql_injection": "A05:2025 Injection",
    "xss": "A05:2025 Injection",
    "missing_threat_model": "A06:2025 Insecure Design",
    "weak_password_policy": "A07:2025 Authentication Failures",
    "unsigned_update": "A08:2025 Software or Data Integrity Failures",
    "no_alerting": "A09:2025 Security Logging and Alerting Failures",
    "fail_open": "A10:2025 Mishandling of Exceptional Conditions",
}

def tag(finding: str) -> str:
    return FINDING_TO_CATEGORY.get(finding.lower(), "Map manually to a CWE first")

for item in ["idor", "sql_injection", "fail_open"]:
    print(item, "->", tag(item))
```

Purpose and dependencies: the code uses only the Python standard library, so Python 3.11 or newer is enough. The dictionary maps a short finding label to the verified 2025 category name. The `tag` function returns a mapped label or a prompt to map manually. Expected output is three lines, each showing a label and its category. The security implication is that consistent tagging improves reporting, but a naive keyword map can misclassify real findings, so always confirm the CWE. A common error is forgetting that SSRF now maps to A01, not to a separate category. Verify by checking that the `ssrf` entry returns the A01 string.

### Using curl to observe a header-related misconfiguration

The command below inspects response headers from a local development server. It never contacts a public host.

```bash
curl -i -sS http://127.0.0.1:8000/ | head -n 20
```

Purpose: `-i` includes response headers, `-sS` keeps output quiet but shows errors, and the pipe to `head` limits output for reading. Prerequisites are a local server bound to `127.0.0.1` and the curl tool. The expected output is an HTTP status line followed by headers such as `Server`, `Content-Type`, and any security headers. The security implication is that verbose server banners or missing headers can indicate A02:2025 weaknesses. A common error is pointing the command at a remote host; keep it on localhost in a lab. Verify by confirming the status line and header block appear.

## Advanced topics

### Using the Top 10 in a secure development lifecycle

A mature program uses the list at several points. During design, threat modeling asks which categories could apply. During coding, linters and dependency scanners catch A03 and A05 issues early. During testing, the WSTG provides cases. During operations, logging and alerting address A09. Management reports track categories over time to show improvement. This is program thinking, and it connects to [[OWASP-SAMM]].

Supply chain risk deserves special attention in modern systems. A03:2025 now covers compromises across dependencies, build systems, and distribution infrastructure, not only known vulnerable libraries. Defenses include pinned and hashed dependencies, software bills of materials (SBOMs, inventories of components), signed artifacts, reproducible builds, and provenance checks such as SLSA (Supply-chain Levels for Software Artifacts, a framework for build integrity).

### Trade-offs and prioritization

Teams often ask which category to fix first. Use real risk, not rank. Combine prevalence in your own testing with impact and exploitability. A single exposed administrator endpoint may matter more than a hundred low-impact XSS instances. Conversely, a widespread missing header is cheap to fix across many services and may be a quick win.

Automated scanning finds some categories well, such as Injection and Misconfiguration. It finds others poorly, such as Insecure Design and Supply Chain Failures. Pair automation with manual review. Record what was not tested so that a clean scan is not mistaken for safety.

### Research and current practice

OWASP states that the 2025 edition used data from more than 2.8 million applications and 589 CWEs, with eight categories from data and two from the community survey. The lead authors were Andrew van der Stock, Brian Glas, Neil Smithline, Tanya Janca, and Torsten Gigler. The project is openly licensed under Creative Commons Attribution 3.0. Keep an eye on the official GitHub repository for corrections, because the list evolves.

## Summary

The OWASP Top 10 2025 is the current, evidence-informed awareness list of ten critical web risks. It groups CWEs by root cause, uses prevalence and survey data, and is meant to start conversations, not end them. Learn the verified names, map findings carefully to the correct edition, and pair the list with ASVS, the Cheat Sheet Series, WSTG, and SAMM.


## Review questions with worked answers

Question one. How many CWEs are in A01:2025? Forty, which is the cap used in this edition. It is the largest category and holds first place.

Question two. Which 2021 category became A03:2025? A06:2021 Vulnerable and Outdated Components. The 2025 edition broadened it into Software Supply Chain Failures.

Question three. Is SSRF a standalone 2025 category? No. It was A10:2021 and is now inside A01:2025 Broken Access Control.

Question four. What is the new category in 2025? A10 Mishandling of Exceptional Conditions, with 24 CWEs covering improper error handling, logical errors, and failing open.

Question five. Which category moved from fifth to second? Security Misconfiguration. OWASP attributes the rise to the growing role of configuration in software behavior.

Question six. How many categories come from the community survey? Two. Eight come from contributed data. The survey covers risks that automated testing undercounts.

Question seven. Is the Top 10 a compliance standard? No. It is an awareness document. Use ASVS for verification requirements and SAMM for program maturity.

## Extended scenario: using the list in a code review

A reviewer sees a new endpoint that accepts a URL and fetches it. The developer says the URL is validated. The reviewer maps the issue to A01:2025 because the fetch can reach internal services, which is the SSRF path folded into Broken Access Control. The reviewer asks about allowlists, address validation, redirect handling, and egress rules. The finding is recorded with the 2025 category name.

In the same review, the endpoint uses a JSON Web Token but the verifier accepts any algorithm from the token header. That maps to A07:2025 Authentication Failures. A verbose error page reveals file paths on failure. That maps to A02:2025 Security Misconfiguration when the cause is a debug setting, or to A10:2025 when the cause is an error handler that fails open. The reviewer explains the distinction instead of listing all three.

## Extended scenario: building a training curriculum

A team trains new developers with the Top 10. Start with the overview so that everyone knows the verified names and the edition. Then teach each category with a vulnerable and secure code pair. Use the Cheat Sheet Series for implementation detail and the Testing Guide for exercises. Finish with ASVS so learners can verify their work.

Avoid teaching the 2021 names as current. Keep the comparison note beside the curriculum so that an old article can be translated. When a learner says SSRF is A10, correct it to A01:2025 and explain the consolidation. This habit prevents stale labels from entering reports.

## Extended scenario: reporting to management

Management does not need every CWE. Present the ten categories with current ranks and a short statement of business impact. Show change over time using your own findings, not the global rank. If access control findings fall after a policy project, that is your improvement. Global rank changes describe the industry, not your application.

Record the edition in every dashboard. A chart that mixes 2021 and 2025 labels is misleading. When the edition changes, keep both series with clear labels so trends remain interpretable. Cite the official introduction as the source of the category names.

## Final notes

The Top 10 is a map, not a destination. It organizes knowledge you already have from the vulnerability chapters. Use it to prioritize, communicate, and verify coverage. Pair it with the detailed resources in this folder, and always state the edition.

## References

- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Home](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10 Project](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 GitHub Repository](https://github.com/OWASP/Top10) — OWASP. Accessed 2026-11-26.
- [CWE — Common Weakness Enumeration](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [NVD — National Vulnerability Database](https://nvd.nist.gov/) — NIST. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
