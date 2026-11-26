---
title: OWASP WSTG
aliases:
  - Web Security Testing Guide
  - WSTG
tags:
  - web-security
  - owasp
  - testing
  - methodology
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP WSTG

The Web Security Testing Guide (WSTG) is an OWASP project that documents how to test web applications for security weaknesses. It describes test objectives, methods, and expected results. Where [[OWASP-ASVS]] defines what to verify, WSTG explains how to verify it. This note explains the structure of the guide, how to run an engagement, and how to record results safely.

> [!info]+ Key idea
>
> WSTG is a repeatable testing methodology. It turns vague ideas such as "test for injection" into concrete objectives, procedures, and evidence. Use it inside authorized scopes and pair it with ASVS requirements.

## Fundamentals

### What the WSTG is for

Testing without a method produces uneven results. One tester may check headers and miss authorization. Another may find injection but skip logging. The WSTG provides a shared checklist of test cases so coverage is consistent. It also creates a common language in reports.

The guide is openly licensed and maintained by OWASP. It is widely used in penetration testing and internal security assessment. It does not replace skill or judgment. It is a framework that skilled testers adapt to a target.

### How the guide is organized

The WSTG is divided into categories, each containing numbered test cases. Major categories include:

- Information Gathering.
- Configuration and Deployment Management Testing.
- Identity Management Testing.
- Authentication Testing.
- Authorization Testing.
- Session Management Testing.
- Input Validation Testing.
- Error Handling Testing.
- Cryptography Testing.
- Business Logic Testing.
- Client-Side Testing.
- Web Services and API Testing.

Each test case states an objective, how to test, expected results, and often includes examples and references. The numbering, such as WSTG-INPV-01, gives a stable identifier.

> [!important]+ Scope rule
>
> Every WSTG test must run inside an authorized scope. Define the target, the time window, the allowed techniques, and the stop conditions before testing. Never test a system you do not own or have written permission to assess.

### Relationship to other OWASP projects

The WSTG fits into a wider set of tools. The Top 10 prioritizes risks. ASVS defines requirements. The WSTG provides test procedures. The Cheat Sheet Series gives implementation guidance. SAMM measures program maturity. Together they cover the lifecycle from design to verification; see [[OWASP-Cheat-Sheet-Series]] and [[OWASP-SAMM]].

## Technical internals

### Anatomy of a test case

A WSTG test case usually contains:

1. An identifier and a short summary.
2. Test objectives that state what the tester is trying to learn.
3. How to test, with concrete steps or examples.
4. Expected results that describe a secure outcome.
5. References to further reading.

A tester records the result against each objective. Results are usually pass, fail, or not applicable. Evidence supports each result. The expected-results section matters because it turns a subjective judgment into a clear comparison.

### The testing workflow

A typical engagement follows a sequence. The diagram below shows the main phases.

```mermaid
flowchart TD
  Scope["Define scope and rules"] --> Recon["Information gathering"]
  Recon --> Map["Map application and trust boundaries"]
  Map --> Plan["Select WSTG test cases"]
  Plan --> Execute["Execute tests in a lab"]
  Execute --> Evidence["Record evidence"]
  Evidence --> Analyze["Analyze findings and root causes"]
  Analyze --> Report["Write report with remediation"]
  Report --> Retest["Verify fixes"]
```

Scope comes first because it sets legal and technical limits. Information gathering and mapping identify what exists. Test case selection matches cases to the stack. Execution and evidence produce facts. Analysis converts facts into findings. Reporting communicates them. Retest closes the loop.

### Mapping WSTG to the Top 10 2025

A useful planning step is to map test cases to current categories. The table below gives a broad mapping.

| Top 10 2025 category | Relevant WSTG categories |
|---|---|
| A01 Broken Access Control | Authorization Testing, Session Management Testing |
| A02 Security Misconfiguration | Configuration and Deployment Management Testing |
| A03 Software Supply Chain Failures | Configuration Testing, plus separate supply chain review |
| A04 Cryptographic Failures | Cryptography Testing, Transport testing |
| A05 Injection | Input Validation Testing, Client-Side Testing |
| A06 Insecure Design | Business Logic Testing, Architecture review |
| A07 Authentication Failures | Authentication Testing, Identity Management Testing |
| A08 Software or Data Integrity Failures | Client-Side Testing, Cryptography Testing |
| A09 Security Logging and Alerting Failures | Error Handling Testing, logging review |
| A10 Mishandling of Exceptional Conditions | Error Handling Testing, Input Validation Testing |

The mapping is approximate. A test case can support several categories. Use it for planning coverage, then report findings against the most specific root cause.

### Evidence handling

Evidence includes request and response pairs, screenshots, configuration excerpts, and timestamps. Keep it in an authorized store. Use dummy data where possible and redact secrets. Label any illustrative output clearly. Never fabricate a captured result. A finding without evidence is an assertion, not a test result.

## Security analysis

### Strengths of the methodology

The WSTG is broad, free, and widely recognized. It scales from a small application to a large one. Its structure supports consistent coverage. Its identifiers make reporting precise. It encourages testers to record expected results, which reduces subjective findings.

### Limitations

1. The guide cannot cover every framework or technology in depth.
2. Some tests require manual judgment and cannot be automated.
3. A checklist mindset can produce shallow testing.
4. The guide evolves; record the version used.
5. It describes tests, not fixes. Use the Cheat Sheet Series for remediation.

> [!warning]+ Ethical boundary
>
> Authorization is not a formality. Get written scope, respect stop conditions, and avoid tests that disrupt availability unless explicitly allowed. Keep all practice on localhost, containers, or intentionally vulnerable labs.

### Test selection and risk

Do not run every test case on every engagement. Select cases based on the stack and the risk profile. A static site has no database injection surface. An API has no traditional form-based cross-site request forgery surface in many designs. Record why a case was skipped. Documenting not applicable is better than silently ignoring it.

## Practical implementation

### A local test plan fragment

```text
Engagement: local lab application on 127.0.0.1
Scope: localhost only, no public hosts
WSTG version: record the version used
Selected cases:
  - WSTG-AUTH: test uniform failure responses
  - WSTG-ATHZ: test object-level authorization with two dummy accounts
  - WSTG-INPV: test output encoding in a local form
  - WSTG-ERRH: inspect generic error responses
Stop condition: any test that affects host stability
```

Explain the fragment. It defines scope, records the version, lists selected cases, and sets a stop condition. Prerequisites are a local lab and written authorization for that lab. Expected output is a completed set of results. Security implication: a written plan prevents scope creep. A common error is expanding to a host outside the lab. Verify that every test stays on localhost.

### Using curl for a local information-gathering step

```bash
curl -sS -I http://127.0.0.1:8000/
```

Purpose: `-I` requests response headers from a local server. Prerequisites are a local service bound to `127.0.0.1`. Expected output is a status line and headers such as `Server` and `Content-Type`. Security implication: response headers reveal configuration weaknesses such as verbose banners or missing protections. A common error is sending the command to a public host. Verify that the target address is the lab host.

### Recording a result

```json
{
  "test_id": "WSTG-ATHZ-local",
  "objective": "Verify object-level authorization",
  "result": "fail",
  "evidence": "Local account A read invoice belonging to account B",
  "category_2025": "A01 Broken Access Control",
  "cwe": "CWE-639",
  "illustrative": true
}
```

Explain the record. It names the test, the objective, a result, evidence, the current category, and a Common Weakness Enumeration (CWE) identifier. The `illustrative` flag marks it as a lab example. Dependencies are a local report format. Expected output is a JSON object. Security implication: consistent records make findings traceable. A common error is omitting the category version. Verify by checking that every field is present in your own report.

## Advanced topics

### Integrating WSTG with ASVS

A strong program links each ASVS requirement to one or more WSTG test cases. A verification report then states both the requirement and the procedure used. This makes coverage auditable. Build a matrix that maps requirements to cases and to results. Keep it versioned.

### Automation and limits

Automated scanners cover a subset of WSTG cases, mainly configuration, headers, and some injection patterns. They struggle with business logic and authorization context. Use automation for breadth and manual testing for depth. Record which cases were automated and which were manual.

### Reporting and remediation

A good finding explains the objective, the evidence, the root cause, the impact, and a concrete fix. Map to the current Top 10 category and cite the CWE. Give the developer a secure code example. Retest after the fix and record the new result. This closes the loop described in the workflow diagram.

### Relationship to other categories

The WSTG is a methodology, not a vulnerability class. It supports every category in [[OWASP-Top-10-2025-Overview]]. It is especially useful for [[A09-2025-Security-Logging-and-Alerting-Failures]] because expected-results sections define what correct logging looks like.

## Summary

The OWASP Web Security Testing Guide provides repeatable test cases for web applications. Pair it with ASVS requirements. Define scope first, select cases by risk, record evidence, map findings to the 2025 categories, and retest fixes. Keep all practice inside authorized labs.


## Review questions with worked answers

Question one. What does the WSTG provide? Repeatable test cases with objectives, procedures, and expected results.

Question two. Which WSTG category covers authorization tests? Authorization Testing. It maps closely to A01:2025 Broken Access Control.

Question three. Why is the expected-results section important? It turns a subjective judgment into a clear comparison between a secure outcome and what was observed.

Question four. What must be defined before testing begins? Scope, targets, time window, allowed techniques, and stop conditions.

Question five. Can automation cover all WSTG cases? No. It covers configuration and some injection patterns well. Business logic and authorization context need manual testing.

Question six. Why record not applicable cases? To show that a decision was made rather than a case silently skipped.

## Extended scenario: planning a local engagement

A tester plans an assessment of a local application. Define the scope as localhost services only. List the selected cases based on the stack: authentication, authorization, input validation, error handling, and configuration. Record the WSTG version. Set a stop condition for any test that affects host stability. Prepare a result template with test id, objective, result, evidence, category, and CWE.

During execution, record request and response pairs. Use dummy accounts. Label all sample output as illustrative. If a case does not apply, write why. At the end, map each finding to the current Top 10 category and cite a CWE. Retest after fixes.

## Extended scenario: selecting cases by risk

A static site has no database and no login. Database injection and session tests do not apply. A GraphQL API needs query depth and field authorization tests. A traditional form application needs cross-site request forgery tests. Selecting cases by stack avoids wasted effort and keeps the report relevant.

Do not skip a case because it is difficult. If a risk is high and testing is hard, record that as a limitation. A clean result from an untested area is not evidence of safety.

```python
# Illustrative test case selector for a local lab.
STACK_CASES = {
    "static": ["configuration", "headers"],
    "form_app": ["authentication", "authorization", "csrf", "input"],
    "api": ["authentication", "bola", "bfla", "resource_limits"],
}

def select(stack):
    return STACK_CASES.get(stack, [])
```

Explain the code. A mapping selects relevant case groups by stack. Dependencies are Python 3.11. Expected output is a list of case groups. Security implication: explicit selection makes coverage decisions reviewable. A common error is copying a checklist without adapting it. Verify by adding a new stack entry in the lab.

## Extended scenario: evidence quality

A finding states that an object identifier can be changed. The evidence must show the request, the response, and the two accounts involved. Screenshots alone may omit headers. Keep raw request and response pairs in an authorized store. Redact tokens and personal data. Label anything that was not actually captured.

## Extended scenario: reporting and retesting

A good finding explains the objective, evidence, root cause, impact, and fix. Map to the 2025 category and cite the CWE. Give the developer a secure code example. Retest after the fix and record the new result. A report without retest is incomplete because it does not confirm the fix worked.

## Extended scenario: linking to requirements

Link each test case to an ASVS requirement. A verification report then states both the requirement and the procedure. Build a matrix that maps requirements to cases and results. Keep it versioned. This prevents gaps between what the standard asks and what the tester actually did.

## Final notes

The WSTG provides a repeatable method. Define scope, select cases by risk, record evidence, map findings to current categories, and retest fixes. Pair it with ASVS requirements and cheat sheet guidance. Keep all practice inside authorized labs.


## Extended questions and practical notes

Question seven. What belongs in a test case record? The identifier, objective, result, evidence, category mapping, and CWE where applicable.

Question eight. Why is a stop condition needed? So that testing does not accidentally disrupt availability or move outside the authorized scope.

Question nine. What does a pass result mean? The test found no evidence of the weakness under the conditions used. It is not a proof of absence.

Question ten. Why retest after a fix? Because a report without verification does not confirm that the remediation worked.

## Extended scenario: a full local assessment

A tester assesses a local application. The scope is one localhost service and two dummy accounts. The plan selects authentication, authorization, input validation, error handling, and configuration cases. Each case has a result template. The tester records request and response pairs in an authorized store.

During execution, one authorization case fails when an account reads another's object. The report states the objective, evidence, root cause, impact, and fix. It maps to A01:2025 and cites CWE-639. The developer applies an ownership check. The tester reruns the case and records a pass. The loop is complete.

## Extended scenario: covering not applicable cases

A static site has no login and no database. The tester marks authentication and injection cases as not applicable with a reason. That record is better than silence. A reader can see that the decision was deliberate. If the site later adds a contact form, the record is revisited.

## Extended scenario: manual and automated balance

A scanner finds missing headers and a reflected parameter. A manual tester finds a broken state machine and a missing ownership check. Both contribute. Record which tool produced each finding. Do not treat a clean automated scan as complete coverage.

## Extended scenario: evidence handling

Evidence is stored in an authorized location with access control. Tokens are redacted. Personal data is minimized. Any output that was not actually captured is labelled illustrative. These habits keep the report trustworthy. A fabricated finding damages the tester's credibility.

## Extended scenario: linking the projects

The Top 10 prioritizes risks. ASVS defines requirements. WSTG provides procedures. Cheat sheets guide fixes. SAMM improves the process. A tester who understands all five can move from a broad risk to a specific test to a verified fix. Record the edition and version of every source used.

## Final notes (continued)

The WSTG is a repeatable testing methodology. Define scope first, select cases by risk, record evidence, map findings to current categories, and retest fixes. Keep all practice inside authorized labs and label illustrative output.


## Final verification note

The testing guide gives repeatable cases. Define scope before acting, select cases by stack and risk, record evidence, map findings to the 2025 categories, and retest after fixes. Mark not-applicable cases with a reason. Label anything not actually captured as illustrative.

Keep all practice inside authorized labs. The WSTG version and the edition of the Top 10 both belong in the report. Cite the OWASP project page and the NIST testing guide, and record the access date for each. This closes the link between broad risk and specific test procedure.


## Final note on the testing loop

The Web Security Testing Guide gives test cases with objectives, procedures, and expected results. A good engagement defines scope first, selects cases by stack and risk, records evidence, maps findings to the 2025 categories, and retests after fixes. A case that does not apply should be marked not applicable with a reason. Silence is not coverage.

Keep all practice inside authorized labs. Record the WSTG version and the Top 10 edition in the report. Label output that was not actually captured as illustrative. Cite the OWASP project page, the GitHub repository, and NIST SP 800-115, and record the access date for each. The guide turns the broad risks of the Top 10 into specific, repeatable work.


## Closing paragraph

The testing guide is a map for repeatable work. A finding is only as good as the evidence behind it and the mapping attached to it. Keep request and response pairs, state the scope, use the current Top 10 edition, and verify that a fix actually works. A tester who follows those habits produces reports that developers can act on and managers can trust. Record the WSTG version and the access date for every source cited in the references above.

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP WSTG GitHub repository](https://github.com/OWASP/wstg) — OWASP. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger. Accessed 2026-11-26.
- [CWE — Common Weakness Enumeration](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
