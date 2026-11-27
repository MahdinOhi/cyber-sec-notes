---
title: OWASP Web Security Testing Guide (WSTG)
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Intermediate
tags:
  - owasp
  - wstg
  - testing
  - penetration-testing
  - verification
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-web-security-testing-guide/
  - https://owasp.org/www-project-web-security-testing-guide/latest/
---

# OWASP Web Security Testing Guide (WSTG)

> [!info]+ Key idea
>
> WSTG is a structured catalog of test cases for web application security. It tells a tester what to check, how to check it, and what result to expect. It turns a security assessment from an ad hoc hunt into a repeatable process.

## Introduction

The OWASP Web Security Testing Guide (WSTG) Project produces a cybersecurity testing resource for web application developers and security professionals. The guide is a documentation project. It does not ship a scanner. Instead, it describes techniques that a human tester can perform with proxies, browsers, command-line tools, or automated scanners.

The need for WSTG is easy to understand. Give ten testers the same application and no written procedure. They will find different issues, miss different issues, and describe findings in ten different ways. Give them the same test catalog and they will at least cover the same ground. Consistency is the main value of a testing guide.

WSTG is also a teaching resource. A tester new to application security can work through the categories in order and learn what each test means. An experienced tester uses the same guide as a coverage checklist and as a source of shared language with clients.

## Purpose and Intended Uses

The WSTG project describes itself as a premier cybersecurity testing resource. Its practical uses fall into four groups.

1. Coverage planning. A test lead uses the categories to make sure that an engagement covers information gathering, configuration, authentication, authorization, session handling, input validation, error handling, cryptography, business logic, and client-side behaviour.
2. Procedure definition. Each test case provides objectives and a suggested approach. This reduces dependence on individual memory.
3. Reporting language. Findings can reference a WSTG test ID. A client reading the report can look up exactly what was tested.
4. Training. New testers can follow the guide in a deliberately vulnerable application such as [[33-Juice-Shop-and-WebGoat]].

> [!note]+ Guide, not standard
>
> WSTG is a testing guide. [[27-ASVS]] is a requirements standard. The difference is important. ASVS states what must be true. WSTG explains how to check whether it is true. A mature program uses both.

## History and Version Status

The WSTG grew out of earlier OWASP testing documents and has been maintained as a community project for many years. The official project page states that version 4.2 is currently available as a web-hosted release and as a PDF. Previous releases are available as PDFs, and in some cases as web content, through the project's release versions tab.

The same page states that the team is developing release version 5.0. Development content is available in the official GitHub repository and as a "latest" or bleeding-edge view.

> [!important]+ Which version to cite
>
> Use version 4.2 for a stable reference. Use the development content only when you need the newest technique and you accept that identifiers and text may change. Record the version in every report. Do not mix test IDs from a development build with results from the stable release.

The guide is published under a Creative Commons Attribution Share-Alike licence. This means you can reuse and adapt it if you provide attribution and share adaptations under compatible terms. It also means you should explain procedures in your own words and cite the source, rather than copying entire chapters into internal documents.

## Architecture and Structure

WSTG is organized into test categories. Each category contains individual test cases. Each test case follows a similar template. Understanding the structure lets you navigate the guide quickly.

### Test Categories

The stable release groups tests into eleven main areas. The exact names and the exact test list should be confirmed in the official guide for the version you use.

| Area | Typical prefix | What it examines |
|---|---|---|
| Information Gathering | WSTG-INFO | Fingerprinting, search engine discovery, error leakage, enumeration |
| Configuration and Deployment Management | WSTG-CONF | Headers, default content, administrative interfaces, HTTP methods |
| Identity Management | WSTG-IDNT | User identification, account provisioning, username enumeration |
| Authentication | WSTG-ATHN | Password policy, brute force protection, authentication bypass, multi-factor flows |
| Authorization | WSTG-ATHZ | Path traversal, privilege escalation, insecure direct object references |
| Session Management | WSTG-SESS | Cookie attributes, session fixation, session timeout, token handling |
| Input Validation | WSTG-INPV | Reflected and stored XSS, SQL injection, command injection, file inclusion, upload handling |
| Error Handling | WSTG-ERRH | Stack traces, error codes, information disclosure through errors |
| Cryptography | WSTG-CRYP | Transport security, weak algorithms, sensitive data in transit |
| Business Logic | WSTG-BUSL | Workflow abuse, race conditions, price manipulation, process bypass |
| Client Side | WSTG-CLNT | DOM XSS, JavaScript security, local storage, cross-origin behaviour |

The prefixes in the table are the identifiers used in the guide for those areas. A test identifier combines a prefix with a number, such as `WSTG-INFO-01`. Always cite the full identifier and the guide version.

### Test Case Template

A WSTG test case normally contains the following parts.

- A short summary that names the weakness.
- Test objectives stated as questions.
- A "how to test" section with concrete steps and example requests.
- Expected results that describe what a failure looks like.
- Tool suggestions.
- References to background material and related standards.

The "how to test" section is the most practical part. It may instruct the tester to submit unexpected characters, replay a request with a modified identifier, inspect response headers, or observe how the application handles a malformed parameter. The important idea is that each test has a clear hypothesis. The tester is not browsing randomly; the tester is asking a specific question of the application.

```mermaid
flowchart TD
  A["Define scope and authorization"] --> B["Information gathering"]
  B --> C["Configuration and identity checks"]
  C --> D["Authentication and authorization tests"]
  D --> E["Session and input validation tests"]
  E --> F["Error crypto and business logic tests"]
  F --> G["Client side tests"]
  G --> H["Confirm and document findings"]
  H --> I["Retest after remediation"]
```

The diagram shows a typical engagement order. Early categories collect facts that later categories use. For example, information gathering may reveal an administrative endpoint, which authorization testing then probes. Findings are confirmed before they are reported, and remediated issues are retested. The order is a guideline; a focused engagement can start at any category.

## How to Perform a WSTG Test

A reliable test follows the same rhythm every time.

1. Read the test objective. State in one sentence what you are trying to prove.
2. Identify the request or behaviour under test. Record the endpoint, parameter, and expected legitimate value.
3. Send a controlled variation. Change one thing at a time so that the result is interpretable.
4. Observe the response. Look at status code, headers, body, timing, and any side effects.
5. Compare against the expected results section of the guide.
6. Confirm the finding by repeating the test and, where safe, by using a second tool.
7. Record evidence with enough detail for another tester to reproduce the result.
8. Stop when the scope says to stop. Authorization defines the boundary of every test.

> [!warning]+ Authorization comes first
>
> WSTG describes techniques that can disrupt systems. Run them only against applications you own or have written permission to test. Use local deliberately vulnerable applications for learning. The ethical boundary is described in `08-Penetration-Testing/Rules-of-Engagement/`; use path text for that cross-domain reference.

## Relationship to ASVS, Top 10, and Projects

WSTG connects the risk lists and the requirement lists to actual test steps. The following table shows the relationship in practical terms.

| Artefact | Question it answers | Example |
|---|---|---|
| OWASP Top 10 2025 | What are the prevalent risks? | Broken access control, injection |
| [[16-OWASP-API-Security-Top-10-2023-Overview]] | What are the prevalent API risks? | Broken object level authorization |
| [[27-ASVS]] | What must the application do? | Verify that authorization is enforced server side |
| WSTG | How do I check? | Modify an object identifier in a request and observe the response |
| [[32-ZAP]] | Which tool can help automate parts of the check? | Baseline scan and active scan |

A useful mapping exercise is to take one ASVS requirement and find the WSTG test that verifies it. For example, an ASVS authentication requirement about lockout maps to an Authentication test case. The mapping is not always one-to-one. One WSTG test can cover several requirements, and one requirement can need several tests.

> [!note]+ Avoid false equivalence
>
> Do not claim that WSTG test categories and ASVS chapters align one-to-one. They organize the same domain in different ways. Map at the level of individual requirements and tests, and label each mapping as an analytical interpretation.

## Practical Use: Building a Test Plan

The following Python script creates a simple test plan from a synthetic CSV file. The CSV contains test IDs, categories, and status fields. The script groups tests by category and prints a count per group.

Purpose: summarize a WSTG-based test plan by category.
Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.
Security considerations: the script reads a local file and prints counts. It does not send requests, so it cannot affect a target.

```python
import csv
from collections import defaultdict
from pathlib import Path

def load_plan(path: Path) -> dict:
    grouped = defaultdict(list)
    with path.open(newline="", encoding="utf-8-sig") as handle:
        for row in csv.DictReader(handle):
            test_id = row.get("test_id", "").strip()
            category = row.get("category", "uncategorized").strip()
            if test_id:
                grouped[category].append(test_id)
    return grouped

if __name__ == "__main__":
    plan = load_plan(Path("wstg-test-plan.csv"))
    for category in sorted(plan):
        print(f"{category}: {len(plan[category])} tests")
```

Explanation: `defaultdict(list)` creates a list automatically for each new category. Each row contributes one test ID. The final loop prints a count per category. The sample data is synthetic; use your own planned test list.

Expected output format: lines such as `Information Gathering: 4 tests`. Exact numbers depend on your CSV, so this note does not print invented counts. If no lines appear, check that the column headers are `test_id` and `category`.

Error handling: a missing file raises `FileNotFoundError`. Empty rows are skipped. Limitations: the script does not validate test IDs against the official guide. To do that, compare your IDs with the official index manually.

Testing method: create a small CSV with three categories, run the script, and confirm that the printed totals equal the number of rows. Code status: NOT_TESTED in this environment.

A second practical step is to add an evidence column to the plan. Each test should point to a request log, a screenshot, or a note with timestamps. A plan without evidence is a to-do list, not an assessment record.

## Tools That Support WSTG Testing

WSTG is tool-neutral, but some tools appear often in its procedures.

- An intercepting proxy lets the tester view and modify requests and responses. [[32-ZAP]] is an open source option.
- A browser with developer tools reveals client-side behaviour, storage, and network traffic.
- Command-line utilities help with encoding, decoding, hashing, and request construction.
- Scanners automate repetitive checks. A scanner finds candidates; a human confirms findings.
- Local vulnerable applications provide safe targets. See [[33-Juice-Shop-and-WebGoat]].

> [!tip]+ Scanner findings are hypotheses
>
> A scanner report is a list of things worth checking. It is not a list of confirmed vulnerabilities. Confirm each finding by hand before reporting it. This habit prevents false positives from damaging your credibility.

## Limitations and Common Mistakes

WSTG has limits that a tester must understand.

- The guide cannot cover every application-specific design. Business logic tests need creativity and domain knowledge.
- Development content changes. Test IDs and procedures may move between releases.
- The guide does not provide a scoring model. It gives test cases, not a maturity score. Use [[30-SAMM]] if you need to measure process capability.
- Some tests are intrusive. A test that creates a user, changes a price, or floods a service can cause damage outside a lab.
- Automated scanners cover only a subset of the guide. Client-side and business logic tests usually need manual work.

Common mistakes include the following.

1. Skipping information gathering and jumping straight to injection tests. You may test the wrong endpoints.
2. Reporting a finding without confirming it. Unexpected behaviour is not always a vulnerability.
3. Using a payload you do not understand. A copied payload can produce a misleading result or an unsafe side effect.
4. Ignoring the expected results section. The guide tells you what a genuine failure looks like.
5. Testing outside the authorized scope. Scope violations are a serious professional failure.
6. Treating the guide as a checklist to rush through. Coverage matters, but so does reasoning about what each result means.

## Verification and Quality Control

A WSTG assessment is complete when three conditions hold.

1. Every test in scope has a recorded result, including tests that found nothing.
2. Every finding has evidence that another tester can reproduce.
3. Every high-severity finding has been confirmed independently or by a second technique.

Quality control also includes negative coverage. Record which tests were not performed and why. Perhaps the application has no file upload feature, so upload tests do not apply. Writing "not applicable, no upload endpoint" is better than leaving a blank row. A blank row invites the question of whether the tester forgot the test.

Use [[43-Security-Testing-Script]] for a reusable script that checks security controls programmatically. Use [[42-ZAP-Baseline-Scanning]] when you want a fast automated first pass before manual testing.

## Worked Example: Testing Object-Level Authorization

A concrete example shows how a WSTG test case becomes an action. This example uses a synthetic application running on localhost. No real system is involved.

Objective: determine whether an authenticated user can read another user's record by changing an identifier in the request. This is the practical form of an authorization test.

Prerequisites: a local deliberately vulnerable application that exposes a REST endpoint, and an intercepting proxy such as [[32-ZAP]]. The account used for the test must be a normal user, not an administrator.

Step 1. Log in as the test user and capture a legitimate request.

```http
GET /api/orders/1042 HTTP/1.1
Host: localhost:3000
Authorization: Bearer <session-token-from-local-login>
Accept: application/json
```

Step 2. Change only the identifier in the path and replay the request.

```http
GET /api/orders/1043 HTTP/1.1
Host: localhost:3000
Authorization: Bearer <session-token-from-local-login>
Accept: application/json
```

Step 3. Compare the responses. If the second response returns another user's order with HTTP 200, the application has an object-level authorization flaw. If it returns HTTP 403 or 404 with no data, the control is working for this case.

Step 4. Repeat with an identifier that does not exist and with a different HTTP method. This checks that denial is consistent and that the control is not limited to one code path.

> [!warning]+ Keep the test scoped
>
> Change one identifier at a time. Do not bulk-enumerate identifiers on any system that is not a dedicated lab. Bulk enumeration can overload a service and can expose large amounts of data. In a lab, use a small, controlled set.

Expected result format: a short note recording the request, the status code, a redacted response snippet, and the conclusion. Redact tokens before saving evidence. The placeholder `<session-token-from-local-login>` is intentional; never paste a real token into a report.

This example maps directly to [[05-A01-2025-Broken-Access-Control]] and [[17-API1-BOLA]]. The fix belongs in the server-side authorization layer, not in the client. See [[40-API-Authorization-and-Rate-Limiting]] for the corrected pattern.

## Reporting Findings

A WSTG test that finds a weakness is not yet a finding. A finding is a clear statement of a verified problem with enough context to act on it.

| Section | Content | Common error |
|---|---|---|
| Title | Short name of the weakness and affected endpoint | Vague titles such as "security issue" |
| Test reference | WSTG test ID and guide version | No reference, so the client cannot look it up |
| Severity | Impact and likelihood with a stated method | Severity asserted without reasoning |
| Evidence | Redacted request and response, steps, timestamps | Raw tokens or unrelated screenshots |
| Impact | What an attacker could achieve in this specific application | Generic impact copied from a template |
| Remediation | A concrete change with a code or configuration example | "Fix the bug" |
| Retest | How to prove the fix works | No retest plan |

Severity reasoning deserves special care. A reflected cross-site scripting issue in a low-traffic administrative tool is not the same as one in a public portal. Record the assumptions behind the rating. If you use a scoring system, name it and keep the inputs with the finding.

> [!important]+ Redact secrets in evidence
>
> Reports are shared widely. Remove session tokens, passwords, API keys, and personal data from captured requests before adding them to a report. Keep the full capture in the restricted evidence store, not in the client-facing document.

## Integrating WSTG into Continuous Testing

Some WSTG checks are cheap to repeat and belong in a pipeline. Others need a human. The following YAML shows a fictional pipeline stage that runs an automated baseline scan and a small set of scripted checks against a local target. It is illustrative and must be adapted to your environment.

```yaml
stages:
  - verify

wstg-baseline:
  stage: verify
  script:
    - python scripts/check_security_headers.py http://localhost:3000
    - zap-baseline.py -t http://localhost:3000 -r baseline-report.html
  artifacts:
    paths:
      - baseline-report.html
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

Explanation: the first command runs a local Python script that checks response headers; see [[43-Security-Testing-Script]]. The second command runs a ZAP baseline scan against a local target and writes an HTML report. The artifacts block keeps the report for review. The rules block limits the job to the main branch.

Security considerations: point such a job only at a test environment that you control. A scan against a shared staging system can create noise or data changes. Do not store credentials in the pipeline file; use protected environment variables. Limitations: a baseline scan does not replace manual WSTG testing. It covers a subset of the guide and produces candidates that need confirmation.

Testing method: run the pipeline against a local deliberately vulnerable application, open the HTML report, and confirm that the script and the scanner both completed. Code status: NOT_TESTED in this environment.

## Coverage Measurement

Coverage means the share of applicable tests that were performed and recorded. Measure it at the category level so that gaps are visible.

A simple rule works well: each test in scope gets one of four states. The states are performed and passed, performed and failed, not applicable, and not performed. Only the last state is a gap. The first three are all legitimate outcomes.

> [!tip]+ Not applicable needs a reason
>
> A test marked not applicable must name the reason, such as "the application has no file upload endpoint". Without a reason, the state is indistinguishable from a skipped test.

Coverage reporting also supports retesting. After remediation, only the failed tests need to be repeated in the first instance. Then run the full set again if the fix touched shared code, because a change in one component can break a control elsewhere.

## Test Data and Safe Environments

A testing guide is only safe when the target and the data are safe. Use synthetic accounts, synthetic records, and a local or authorized environment. Juice Shop and WebGoat, described in [[33-Juice-Shop-and-WebGoat]], are designed for this purpose. They contain known weaknesses and should be run on a local machine or an isolated network.

Do not point WSTG procedures at a production system unless you have a written scope, a maintenance window, and a rollback plan. Tests such as authentication brute force, file upload, and business logic manipulation can create accounts, lock users out, or change data. In a lab these effects are the point. In production they are incidents.

Keep a short pre-test checklist: confirm authorization, confirm the target address, confirm the time window, confirm who to contact if something breaks, and confirm that backups exist. This takes a minute and prevents the most common scope mistakes.

## Summary

WSTG provides the "how" of application security testing. Its categories give coverage, its test cases give procedure, and its identifiers give reporting precision. Used with ASVS for requirements and with local vulnerable applications for practice, it turns testing into a learnable, repeatable discipline.

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP WSTG Latest Development Content](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-27.
- [OWASP WSTG GitHub Repository](https://github.com/OWASP/wstg) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-27.
- [OWASP ZAP](https://www.zaproxy.org/) — ZAP Dev Team. Accessed 2026-11-27.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — OWASP. Accessed 2026-11-27.
