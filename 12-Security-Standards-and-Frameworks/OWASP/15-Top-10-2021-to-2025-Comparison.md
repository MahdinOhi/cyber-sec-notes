---
title: Top 10 2021 to 2025 Comparison
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - top-10
  - comparison
  - versioning
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/0x00_2025-Introduction/
  - https://owasp.org/Top10/2021/
  - https://owasp.org/Top10/2025/
---

# Top 10 2021 to 2025 Comparison

> [!info]+ Key idea
>
> The 2025 edition keeps eight category themes, adds two categories, renames two, and moves server-side request forgery into A01. Reports that compare years must translate categories first, because an identifier such as A10 means something different in each edition.

## Introduction

The OWASP Top 10 is revised periodically. The 2021 edition held sway for several years. The 2025 edition is now current. Teams often need to compare findings across the two editions. That comparison is not a simple matter of matching letters and numbers.

This note gives the exact mapping, explains each change, and shows how to translate a report safely. It complements [[04-OWASP-Top-10-2025-Overview|the 2025 overview]] and the individual category notes.

> [!warning]+ Never present 2021 names as current
>
> A07 is Authentication Failures, not Identification and Authentication Failures. A09 is Security Logging and Alerting Failures, not Security Logging and Monitoring Failures. A10:2025 is Mishandling of Exceptional Conditions, not Server-Side Request Forgery.

## Side-by-Side Mapping

The table lists both editions in order. An empty cell means the theme has no direct counterpart.

| Rank | OWASP Top 10 2021 | OWASP Top 10 2025 | Change |
|---:|---|---|---|
| A01 | Broken Access Control | Broken Access Control | Same name; SSRF absorbed |
| A02 | Cryptographic Failures | Security Misconfiguration | Different categories; see note below |
| A03 | Injection | Software Supply Chain Failures | Different categories |
| A04 | Insecure Design | Cryptographic Failures | Different categories |
| A05 | Security Misconfiguration | Injection | Different categories |
| A06 | Vulnerable and Outdated Components | Insecure Design | Different categories |
| A07 | Identification and Authentication Failures | Authentication Failures | Name shortened |
| A08 | Software and Data Integrity Failures | Software or Data Integrity Failures | Name clarified |
| A09 | Security Logging and Monitoring Failures | Security Logging and Alerting Failures | Name changed |
| A10 | Server-Side Request Forgery | Mishandling of Exceptional Conditions | Old category folded into A01; new category added |

Readers should not match categories by rank. A02 in 2021 is Cryptographic Failures; A02 in 2025 is Security Misconfiguration. The ranks were reassigned. A trend chart that plots rank 2 across years would compare unrelated risks.

## Change by Change

### A01 Broken Access Control

A01 keeps its name and its first position. The 2025 edition folds Server-Side Request Forgery into it. OWASP shows this with a dashed line in its mapping figure. The rationale is root cause: SSRF is a failure to enforce what a server request may reach. [[05-A01-2025-Broken-Access-Control|A01]] covers both themes.

The practical effect is that a 2021 finding of A10 SSRF becomes a 2025 finding of A01. A report that keeps SSRF as a separate top-level category is using the old edition.

### A02 Security Misconfiguration

The 2021 category A05 Security Misconfiguration rises to A02 in 2025. OWASP reports that misconfigurations are more prevalent in the new data. More application behavior now comes from configuration, including cloud permissions and framework options. [[06-A02-2025-Security-Misconfiguration|A02]] explains the change.

### A03 Software Supply Chain Failures

This is the most significant expansion. The 2021 category A06 Vulnerable and Outdated Components covered known vulnerabilities in components. The 2025 category covers compromises across the whole ecosystem: dependencies, build systems, developer tools, artifact repositories, and distribution. It ranked first in the community survey. [[07-A03-2025-Software-Supply-Chain-Failures|A03]] gives the full scope.

A team migrating a report should place old vulnerable-component findings into A03, then check whether any findings belong more precisely in A08, which handles integrity checks at a lower level.

### A04 Cryptographic Failures

The 2021 A02 becomes 2025 A04. It falls two places. The category keeps the same focus on missing or weak protection of data. [[08-A04-2025-Cryptographic-Failures|A04]] covers it.

### A05 Injection

The 2021 A03 becomes 2025 A05. It falls two places but remains heavily tested. Cross-site scripting and SQL injection stay in the category. Prompt injection is handled in the LLM Top 10. [[09-A05-2025-Injection|A05]] covers it.

### A06 Insecure Design

The 2021 A04 becomes 2025 A06. It falls two places as misconfiguration and supply chain risks move ahead. OWASP notes improvements in threat modeling and secure design since 2021. [[10-A06-2025-Insecure-Design|A06]] covers it.

### A07 Authentication Failures

The name changes from Identification and Authentication Failures to Authentication Failures. The rank stays seventh. The shorter name better reflects the 36 mapped CWEs. [[11-A07-2025-Authentication-Failures|A07]] covers it.

### A08 Software or Data Integrity Failures

The 2021 name uses "and"; the 2025 name uses "or". The rank stays eighth. The clarification emphasizes that a failure may affect software, data, or both. [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]] covers it.

### A09 Security Logging and Alerting Failures

The name changes from Security Logging and Monitoring Failures to Security Logging and Alerting Failures. The rank stays ninth. The change stresses that alerting must lead to action. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] covers it.

### A10 Mishandling of Exceptional Conditions

This is a new category. It contains 24 CWEs covering improper error handling, logical errors, failing open, and abnormal conditions. Some of these CWEs were previously treated as general code quality issues. [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]] covers it.

The old A10, Server-Side Request Forgery, no longer exists as a top-level category. This is the most dangerous naming trap in the two editions.

## Methodology Changes

The way categories were selected also changed.

The 2025 team accepted data with no restriction on CWEs. It asked contributors for the number of applications tested and the number with at least one instance of each weakness, starting from 2021. This measures prevalence across applications rather than raw frequency. The team notes that counting instances hides whether many applications or one application had the findings.

The dataset grew substantially. OWASP analyzed 589 CWEs, up from almost 400 in 2021. It mapped 248 CWEs into the ten categories and capped each category at 40. Contributors supplied data for more than 2.8 million applications.

Eight categories came from the data. Two came from the community survey. The survey exists because data reflects what tools can test today. Design flaws and emerging risks appear in data late, if at all. A03 was the top survey concern despite few CVEs. A09 returned through the survey for the third time.

Score tables changed too. The 2025 edition reports incidence, coverage, weighted exploit, weighted impact, occurrences, and CVE counts. Readers should use all columns, not just rank.

## Translating a 2021 Report

Follow this procedure.

1. Take each 2021 finding and identify its theme, not just its code.
2. Map the theme to the 2025 category using the table above.
3. Split SSRF findings into A01.
4. Split old A06 component findings between A03 and A08, depending on whether the issue is ecosystem management or artifact integrity.
5. Rename A07 and A09 findings to the current names.
6. Re-examine old code-quality findings to see whether they now fit A10.
7. State in the report that categories were translated and name both editions.

A simple mapping table for external reports looks like this.

| Old label | New label |
|---|---|
| A01:2021 Broken Access Control | A01:2025 Broken Access Control |
| A02:2021 Cryptographic Failures | A04:2025 Cryptographic Failures |
| A03:2021 Injection | A05:2025 Injection |
| A04:2021 Insecure Design | A06:2025 Insecure Design |
| A05:2021 Security Misconfiguration | A02:2025 Security Misconfiguration |
| A06:2021 Vulnerable and Outdated Components | A03:2025 Software Supply Chain Failures |
| A07:2021 Identification and Authentication Failures | A07:2025 Authentication Failures |
| A08:2021 Software and Data Integrity Failures | A08:2025 Software or Data Integrity Failures |
| A09:2021 Security Logging and Monitoring Failures | A09:2025 Security Logging and Alerting Failures |
| A10:2021 Server-Side Request Forgery | A01:2025 Broken Access Control |

The table should be applied at finding level, not at count level. An old A01 finding may include what 2025 calls an API object-level flaw. The API Security Top 10 2023 remains a separate list; see [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]].

## A Local Translation Script

The following Python script translates a local list of 2021 category codes to 2025 codes. It uses only the standard library.

Purpose: translate old category codes in a local findings file. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
import json
from pathlib import Path

FINDINGS = Path("old_findings.json")

MAP = {
    "A01": "A01", "A02": "A04", "A03": "A05", "A04": "A06",
    "A05": "A02", "A06": "A03", "A07": "A07", "A08": "A08",
    "A09": "A09", "A10": "A01"
}

SAMPLE = [
    {"title": "Old SSRF finding", "code": "A10"},
    {"title": "Old weak hash finding", "code": "A02"}
]

def main():
    if not FINDINGS.exists():
        FINDINGS.write_text(json.dumps(SAMPLE, indent=2), encoding="utf-8")
    for item in json.loads(FINDINGS.read_text(encoding="utf-8")):
        print(f"{item['code']} -> {MAP[item['code']]} : {item['title']}")

if __name__ == "__main__":
    main()
```

The `MAP` dictionary encodes the rank translation. The script prints each old code, its new code, and the title. Expected output format is one line per finding. Error handling is minimal; an unknown code raises a key error.

Security considerations: findings may reveal system details, so keep the file local. Limitations: the script cannot split a single old finding into multiple new categories, and it maps by rank rather than by theme. That is acceptable only when the old code is known to be accurate. Testing method: run with the sample and confirm A10 maps to A01.

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in version comparison. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a report containing findings labeled with 2021 category codes An analyst charts the rank of A02 over two years and concludes that cryptographic failures doubled. The chart is wrong because A02 in 2021 is Cryptographic Failures while A02 in 2025 is Security Misconfiguration. A second analyst keeps SSRF as a separate top-level category in a 2025 report, which no longer matches the current list.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For version comparison, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. version comparison matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

## Common Misconceptions

A finding does not prove negligence. It usually proves that a decision was not visible to the team. A standard tool will not find every issue, because tools find patterns they have been taught. Documentation is not enforcement. Fixing one endpoint does not fix a category; the fix belongs in a shared policy. Severity is not fixed: the same weakness in a lab and in a payment system has different consequences.

## Practice Exercises

1. Write a one-page threat model for the local scenario. Name the asset, actor, boundary, and control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm a test catches it.
5. Write an exception record with an owner and an expiry date.
6. Explain the control to a colleague who has not read this note.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for version comparison. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[04-OWASP-Top-10-2025-Overview|Top 10 overview]], [[05-A01-2025-Broken-Access-Control|A01]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. version comparison matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on version comparison.

The first is that a finding proves negligence. It usually proves that a decision was not visible to the team. A clearer process would have surfaced the decision earlier.

The second is that a standard tool will find the issue. Tools find patterns they have been taught. Root causes that depend on business context often need a human test. A scanner result is a lead, not a verdict.

The third is that documentation is the same as enforcement. A written rule that no code checks is a statement of intent. It is useful, but it is not a control.

The fourth is that fixing one endpoint fixes the category. A category is a class of root causes. A fix belongs in a shared component or policy so that other endpoints inherit it.

The fifth is that severity is fixed. The same weakness in a personal lab and a payment system has different consequences. Risk depends on the asset and the exposure.

## Practice Exercises

Use a local environment for all exercises. Do not scan a system you do not own.

1. Write a one-page threat model for the local scenario described earlier. Name the asset, the actor, the boundary, and the control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm that a test catches it.
5. Write an exception record for a case where the control must be bypassed. Include an expiry date.
6. Explain the control to a colleague who has not read this note. If they cannot describe the boundary, the explanation needs work.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for version comparison: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[04-OWASP-Top-10-2025-Overview|Top 10 overview]], [[05-A01-2025-Broken-Access-Control|A01]].

## Common Mistakes

- Matching categories by rank.
- Calling SSRF a current Top 10 category.
- Mixing editions in one chart without labeling them.
- Assuming a drop in a category's rank means the risk fell.
- Forgetting that A03 changed scope as well as name.
- Treating the translation table as exact when a finding spans themes.

## Summary

The 2025 edition keeps eight themes, adds two categories, renames two, and moves SSRF into A01. Rank changed for several themes, so translation must be done by theme rather than by number. Reports should state both editions and the mapping method.

## References

- [OWASP Top 10 2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 2021](https://owasp.org/Top10/2021/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 project page](https://owasp.org/www-project-top-ten/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 GitHub repository](https://github.com/OWASP/Top10) — OWASP Top 10 Team. Accessed 2026-11-27.
- [MITRE Common Weakness Enumeration](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-27.
