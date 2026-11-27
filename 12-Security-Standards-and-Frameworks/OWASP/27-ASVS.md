---
title: OWASP Application Security Verification Standard (ASVS)
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Intermediate
tags:
  - owasp
  - asvs
  - verification
  - secure-development
  - requirements
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-application-security-verification-standard/
  - https://github.com/OWASP/ASVS
---

# OWASP Application Security Verification Standard (ASVS)

> [!info]+ Key idea
>
> ASVS is an open catalog of security requirements for web applications and web services. Teams use it to specify what "secure enough" means, to design controls, and to verify those controls consistently.

## Introduction

The OWASP Application Security Verification Standard (ASVS) is a framework of security requirements for designing, developing, and testing modern web applications and web services. OWASP describes it as an open standard. The project publishes the requirements in several formats so that different roles can use the same text.

Many security disagreements happen because people never agree on what security means for a specific application. One team may think that a login form is secure because it uses HTTPS. Another team may expect multi-factor authentication, account lockout, audit logging, and protection against session fixation. Both teams use the word "secure", but they mean different things. ASVS solves this problem by giving both teams a shared list of testable requirements.

ASVS is a verification standard, not a vulnerability list. A vulnerability list tells you what is wrong. A verification standard tells you what must be true. This difference matters. A penetration test can find known bugs in the time available. An ASVS review asks a systematic question for every requirement: does this application satisfy this requirement, partially satisfy it, or fail it?

## Purpose and Intended Uses

The official ASVS project page states three primary aims. Understanding these aims explains why the standard is structured the way it is.

1. Use as a metric. Application developers and application owners need a yardstick. The yardstick measures how much trust can be placed in a web application. A team can say that an application passes a certain verification level. That statement is more precise than "the application is secure".
2. Use as guidance. Security control developers need to know what to build. ASVS tells them which behaviours a control must have. For example, a password policy control must enforce length, handle breached passwords, and avoid unnecessary composition rules.
3. Use during procurement. Organizations buy software and commission security testing. Contracts need objective acceptance criteria. ASVS provides a neutral reference that both buyer and supplier can cite.

> [!note]+ What ASVS does not do
>
> ASVS does not certify applications. OWASP does not issue ASVS certificates. A team can perform an ASVS assessment and report results, but there is no central registry of "ASVS certified" products. Any claim of official certification should be treated as suspicious.

ASVS also does not replace a threat model. A threat model identifies which threats matter for a specific system. [[03-Threat-Modeling-with-OWASP]] explains how threat modeling fits into the secure development lifecycle. ASVS then supplies a baseline of requirements that apply broadly. A good assessment uses both: the threat model sets priority, and ASVS prevents teams from forgetting common controls.

## History and Version Status

ASVS began as an OWASP project more than a decade ago. Early releases focused on a flat list of web application checks. Later releases introduced verification levels and a chapter structure. Version 4.0 became widely used in application security programs and was followed by maintenance releases.

The current stable release is ASVS 5.0.0, published on 30 May 2025. This is verified from the official ASVS project page, which offers PDF, DOCX, and CSV downloads for that version. The same page states that version 5.0.0 is the stable release to use.

Version 5 reorganized the requirement structure. Readers who know version 4 chapters must not assume that requirement numbers mean the same thing. The official guidance is to cite requirements with a version prefix. The recommended format is `v<version>-<chapter>.<section>.<requirement>`. For example, `v5.0.0-1.2.5` identifies requirement 5 in section 1.2 of chapter 1 in version 5.0.0. The lowercase `v` is part of the format. A requirement cited without a version is assumed to refer to the latest content, which becomes ambiguous when the standard changes.

> [!important]+ Version discipline
>
> Always record the ASVS version in reports, tickets, and code comments. A requirement number such as 1.2.5 is meaningless without its version. This is a common audit finding and a common source of mistaken mapping between frameworks.

The exact chapter names in version 5 differ from earlier editions. The official page identifies chapter 1 as Encoding and Sanitization, and section 1.2 as Injection Prevention. Requirement 1.2.5 in v5.0.0 concerns protection against operating system command injection through parameterized calls or contextual output encoding. Consult the official CSV or PDF for the full current structure before building a control matrix. This note does not reproduce the full requirement text, because the standard is copyrighted material distributed under its own licence.

## Architecture and Structure

ASVS organizes requirements into chapters and sections. Each requirement has a stable identifier. Each requirement also has a verification level. The levels allow an organization to choose a depth of verification that matches its risk.

### Chapters and Sections

A chapter groups requirements by a security domain. A section groups related requirements inside that chapter. The identifier has three numeric parts: chapter, section, and requirement. For example, an identifier of the form `X.Y.Z` means requirement Z in section Y of chapter X.

Version 5 places encoding and injection prevention in chapter 1. Other chapters cover topics such as authentication, access control, cryptography, error handling and logging, data protection, configuration, and API and web service security. The exact list changes between editions, so the official downloadable CSV is the authoritative source.

> [!warning]+ Do not mix editions
>
> Never combine requirement IDs from ASVS 4.x with ASVS 5.0.0 in one matrix. Chapter numbers were renumbered. A mapping built from mixed editions will point testers at the wrong controls.

### Verification Levels

The level concept is central to ASVS. The idea is that not every application needs the same depth of verification. A brochure website and a banking application do not carry the same risk.

- Level 1 represents a minimum baseline. It covers requirements that are relatively straightforward to verify and that address common, serious weaknesses.
- Level 2 represents a standard depth. It adds requirements that need more design thought and deeper testing.
- Level 3 represents advanced verification. It includes requirements that need specialist skills and careful architecture review.

The precise wording of each level definition belongs to the official standard. Treat the descriptions above as a working summary, not as quoted text. Record the version you used when you assign levels.

### Requirement Format

Each requirement is written as a verifiable statement. It typically starts with "Verify that" and then describes an observable property. This style is deliberate. A tester can answer a yes-or-no question, or a partial answer, instead of offering an opinion.

For example, a requirement about password change may ask whether the application requires the current password before setting a new one. A tester can inspect the workflow and answer. A requirement about output encoding may ask whether data is encoded for the correct context before it is placed in HTML, an attribute, JavaScript, CSS, or a URL. Again, a tester can inspect code and confirm.

```mermaid
flowchart TD
  A["Choose ASVS version"] --> B["Select verification level"]
  B --> C["Extract requirements from CSV"]
  C --> D["Map requirements to controls and tests"]
  D --> E["Assess each requirement"]
  E --> F["Record pass partial or fail"]
  F --> G["Remediate gaps"]
  G --> E
```

The diagram shows the practical ASVS loop. A team chooses a version first, because requirement IDs are version-specific. It then selects a level and extracts the relevant requirements. Each requirement is mapped to a control and a test. Assessors record a result, developers remediate gaps, and the cycle repeats. The loop matters: ASVS is not a one-time checklist but a repeatable measurement.

## Requirements in Practice

This section explains representative requirement areas in plain language. It does not reproduce the standard. The purpose is to show how an abstract requirement becomes engineering work.

### Input Validation and Output Encoding

ASVS treats untrusted input as a core concern. Requirements in this area ask the team to validate input against an allowlist, reject unexpected types, and encode output for the destination context. Input validation and output encoding are different controls. Validation decides whether data is acceptable. Encoding decides how acceptable data is represented safely in a particular context.

See [[36-Input-Validation-and-Output-Encoding]] for worked examples. The short version is that validation uses strict types and expected patterns, while output encoding uses context-specific functions. A name displayed in an HTML body needs HTML encoding. The same name placed inside a JavaScript string needs JavaScript encoding. One universal escaping function is not correct in both contexts.

### Authentication and Session Management

Authentication requirements cover password policy, multi-factor authentication, credential storage, recovery flows, and protection against automated guessing. Session requirements cover session identifier generation, rotation after login, expiry, invalidation at logout, and cookie attributes.

A common failure is to implement strong login but weak session handling. If the session identifier does not rotate after authentication, an attacker who fixes a session identifier before login can ride the authenticated session. This is session fixation. See [[35-Secure-Authentication-Example]] for a corrected flow.

### Access Control

Access control requirements ask the application to enforce authorization on every request, on the server side, and at the object level. The application must not trust a hidden field, a client-side check, or the absence of a button. ASVS also asks for consistent denial handling and protection against insecure direct object references.

This connects directly to [[05-A01-2025-Broken-Access-Control]] and [[17-API1-BOLA]]. The pattern in both is the same: the server must answer "may this authenticated principal perform this action on this object?" every time.

### Cryptography and Data Protection

Cryptographic requirements cover algorithms, key management, random number generation, and protection of sensitive data at rest and in transit. The standard discourages obsolete primitives and hard-coded keys. It also asks that sensitive data be removed from memory and logs where practical.

A frequent mistake is encrypting a password with a fast general-purpose algorithm. Passwords need a slow, salted, memory-hard password hashing function such as Argon2id. See [[08-A04-2025-Cryptographic-Failures]] for the broader failure class.

### Error Handling and Logging

ASVS asks applications to fail safely. Error messages shown to users must not reveal stack traces, SQL statements, or internal paths. Logs must record security-relevant events without recording secrets. Log records need timestamps, source identity, and enough context for investigation.

This area maps to [[13-A09-2025-Security-Logging-and-Alerting-Failures]] and [[14-A10-2025-Mishandling-of-Exceptional-Conditions]]. A system that crashes and exposes a stack trace fails an ASVS requirement even if the underlying bug is minor.

### API and Web Service Requirements

ASVS includes requirements specific to APIs. These address authorization, input validation, schema enforcement, and protection against excessive resource consumption. An API that accepts arbitrary XML or JSON without a schema is harder to defend. An API that allows unlimited request sizes or unlimited page sizes can be exhausted by one client.

For the API-specific risk catalog, see [[16-OWASP-API-Security-Top-10-2023-Overview]]. ASVS is the requirement list; the API Top 10 is the risk list. They complement each other.

## Architecture in an Organization

ASVS works best when it is embedded in the software development lifecycle rather than used only before release. The following stages describe a practical adoption path.

1. Define scope. Decide which applications are in scope and which verification level applies to each. Risk, data sensitivity, and exposure drive this decision.
2. Select the version and level. Record both in the project register.
3. Translate requirements into user stories or acceptance criteria. A requirement such as "verify that sessions expire after a defined period" becomes a backlog item with a concrete timeout value.
4. Build controls and automated tests. Security requirements should have regression tests, just like functional requirements.
5. Perform manual verification. Some requirements need human judgement, such as the quality of a threat model or the reasoning behind a cryptographic design.
6. Report results with versioned requirement IDs. Include evidence, not just a pass mark.
7. Reassess when the application changes or when a new ASVS version is adopted.

[[02-Secure-Development-Lifecycle]] explains where these activities sit in a broader program. [[30-SAMM]] explains how to measure whether the organization can perform them consistently.

> [!tip]+ Make requirements testable
>
> When you turn an ASVS requirement into a ticket, include the exact expected behaviour and a test command or script. A ticket that says "improve authentication" cannot be verified. A ticket that says "rotate the session identifier on login and add a regression test" can be verified.

## Practical Use: Extracting Requirements

The following Python example reads an ASVS CSV export and counts requirements by chapter. It demonstrates how to work with the machine-readable format that the ASVS project publishes.

Purpose: produce a simple inventory of requirement IDs from an official ASVS CSV file.
Prerequisites: Python 3.9 or later. Dependencies: only the Python standard library. Installation: no installation is needed.
Security considerations: the script reads a local file and prints counts. It does not contact a network or execute the file contents.

```python
import csv
from collections import Counter
from pathlib import Path

def summarize(csv_path: Path) -> Counter:
    counts = Counter()
    with csv_path.open(newline="", encoding="utf-8-sig") as handle:
        reader = csv.DictReader(handle)
        for row in reader:
            identifier = (row.get("ID") or row.get("ASVS ID") or "").strip()
            if not identifier:
                continue
            chapter = identifier.split(".", 1)[0]
            counts[chapter] += 1
    return counts

if __name__ == "__main__":
    summary = summarize(Path("OWASP_ASVS_5.0.0_en.csv"))
    for chapter in sorted(summary, key=lambda value: int(value) if value.isdigit() else 9999):
        print(f"chapter {chapter}: {summary[chapter]} requirements")
```

Explanation: `csv.DictReader` maps each CSV row to a dictionary keyed by column header. The code accepts either `ID` or `ASVS ID` as the identifier column, because export files from different editions use different header names. `Counter` counts how many requirements belong to each chapter. The final sort puts numeric chapters first.

Expected output format: lines such as `chapter 1: 12 requirements`. The exact numbers depend on the CSV you supply, so this note does not print fabricated counts. If the output is empty, the identifier column name does not match the file; inspect the header row and adjust the code.

Error handling: a missing file raises `FileNotFoundError`. A malformed CSV may raise `csv.Error`. In a production script, catch both and write a clear message. Limitations: this script counts rows; it does not interpret verification levels or requirement text.

Testing method: run the script against an official ASVS CSV export and compare the total number of rows with the count in a spreadsheet application. The two numbers must match. Code status: NOT_TESTED in this environment.

## Verification and Evidence

An ASVS assessment produces evidence. Evidence is the record that lets a reviewer reproduce the result. Good evidence has four parts:

1. The requirement ID with its version prefix.
2. The result: pass, partial, or fail.
3. The method: code review, configuration review, automated test, or manual test.
4. A reference to the artefact that proves the result, such as a test name, a screenshot, a configuration path, or a commit hash.

A report that lists only pass and fail is weak. A report that links each result to a test and an artefact is useful. This is the same principle used in audit evidence work in `Security-Compliance/04-Policies-Standards-Procedures-and-Guidelines.md` and in the control matrix practice described in `NIST/35-Security-Control-Matrix.md`. Use path text for those cross-domain references.

> [!warning]+ Partial results are not passes
>
> A partial result usually means that the control exists but is incomplete. Record what is missing. Do not round a partial result up to a pass to improve a score. That practice destroys the value of the metric.

## Limitations and Trade-offs

ASVS is powerful, but it has limits. Understanding the limits prevents misuse.

- ASVS is a baseline, not a complete security program. It does not cover physical security, personnel security, or every organization-specific risk.
- A high ASVS score does not prove absence of vulnerabilities. It proves that a defined set of requirements was verified at a point in time.
- Requirements need interpretation. The words "appropriate" and "defined" appear in standards because context matters. Record your interpretation.
- Version changes create maintenance work. When ASVS is updated, mappings and tickets must be revisited.
- Automated tools cannot verify all requirements. Design quality and business logic need human review.

There is also a trade-off between level and cost. Higher levels give more assurance but require more work. Choose the lowest level that addresses the risk, not the highest level that looks impressive.

## Common Mistakes

1. Citing unversioned requirement numbers. This becomes ambiguous after a release.
2. Treating ASVS as a checklist to complete once. Applications change, and so should assessments.
3. Confusing ASVS with the OWASP Top 10. The Top 10 is a list of prevalent risks; ASVS is a list of requirements. See [[04-OWASP-Top-10-2025-Overview]].
4. Copying requirement text into proprietary documents without respecting the licence. Explain requirements in your own words and cite the source.
5. Assigning the same verification level to every application. Risk-based selection is the point of the level concept.
6. Mapping requirements to frameworks with false equivalence. See the cross-framework work in `Security-Compliance/Cross-Framework-Mapping/`.

## Relationship to Other OWASP Projects

ASVS sits in the middle of the OWASP toolchain. [[28-WSTG]] explains how to test the requirements. [[29-Cheat-Sheet-Series]] explains how to implement many of them. [[30-SAMM]] measures whether the organization can repeat the work. [[31-Dependency-Check]] and [[32-ZAP]] automate parts of the verification. [[33-Juice-Shop-and-WebGoat]] provides safe places to practise. [[34-Threat-Dragon-and-MASVS]] extends the same ideas to threat modeling and mobile applications.

```mermaid
flowchart LR
  A["Threat model"] --> B["ASVS requirements"]
  B --> C["Cheat Sheet implementation"]
  C --> D["WSTG tests"]
  D --> E["ZAP and Dependency-Check automation"]
  E --> F["Evidence and metrics"]
```

The diagram shows how the projects chain together. Requirements drive implementation; implementation drives tests; tests produce evidence. No single project covers the whole chain.

## Selecting a Verification Level: A Worked Example

Level selection is a risk decision, not an administrative formality. The following example shows how a team can reason about it. The example uses fictional applications and is illustrative, not a prescription.

Consider three applications in the same organization.

| Application | Exposure | Data handled | Suggested level | Reason |
|---|---|---|---|---|
| Public marketing site | Internet, anonymous users | No personal data | Level 1 | The main risks are misconfiguration and injection through forms |
| Customer portal | Internet, authenticated users | Personal data, payment metadata | Level 2 | Authentication, session management, and access control need deeper verification |
| Internal administration console | Private network, privileged users | Sensitive records and secrets | Level 2 or 3 | Privileged functions justify advanced checks on logging, authorization, and cryptography |

The table does not tell you the answer for your system. It shows the reasoning pattern. Exposure, data sensitivity, privileged functionality, and regulatory obligations raise the required depth. A small internal tool can still need Level 3 if it controls powerful functions.

> [!note]+ Reassess after changes
>
> A level chosen at design time may become wrong later. If an internal tool is exposed to the internet, its risk profile changes overnight. Link level selection to change management so that scope changes trigger reassessment.

Three practical rules help keep the decision honest.

1. Write the justification down. A reviewer must understand why a level was chosen.
2. Separate the level from the score. The level defines which requirements apply. The score describes how many were met.
3. Apply the level to a specific version and a specific release of the application. An assessment of last year's release does not describe today's system.

## Building a Requirement-to-Control Matrix

A requirement-to-control matrix converts the standard into engineering work. It is a table with one row per applicable requirement. Each row names the requirement ID, the control that satisfies it, the test that verifies it, and the current evidence.

| Column | Meaning | Example content |
|---|---|---|
| Requirement ID | Versioned ASVS identifier | v5.0.0-1.2.5 |
| Level | Applicability level | 2 |
| Control | The code or configuration that satisfies it | Parameterized call wrapper in the database module |
| Test | How compliance is checked | Unit test with a malicious argument |
| Evidence | Link to proof | Test name, commit reference, review record |
| Status | Current result | pass, partial, fail |

The matrix has two benefits. First, it exposes requirements that have no owner. An empty control column means that nobody has implemented the requirement. Second, it exposes tests that verify nothing. An empty evidence column means that a claimed control has not been checked.

Maintain the matrix as a living artefact. Store it in the same repository as the code, or link it from the project register. A spreadsheet that lives on one person's laptop cannot be reviewed. The control matrix practice in `NIST/35-Security-Control-Matrix.md` follows the same pattern; use path text for that cross-domain reference.

## Automating a Checklist

The second Python example produces a minimal checklist file from the same CSV. Each line contains a versioned requirement ID and an empty status field for a tester to complete.

Purpose: create a starter checklist with versioned requirement identifiers.
Prerequisites: Python 3.9 or later and a local official ASVS CSV export. Dependencies: standard library only. Installation: none.
Security considerations: the script writes a local text file. It does not upload data. Do not put secrets in checklist fields.

```python
import csv
from pathlib import Path

SOURCE = Path("OWASP_ASVS_5.0.0_en.csv")
TARGET = Path("asvs-checklist.txt")
VERSION = "v5.0.0"

with SOURCE.open(newline="", encoding="utf-8-sig") as handle:
    rows = list(csv.DictReader(handle))

with TARGET.open("w", encoding="utf-8") as out:
    for row in rows:
        identifier = (row.get("ID") or row.get("ASVS ID") or "").strip()
        if identifier:
            out.write(f"{VERSION}-{identifier}\tpending\n")

print(f"wrote {TARGET}")
```

Explanation: the script reads all rows into memory, writes one line per requirement, and prefixes each identifier with the version. The tab character separates the identifier from the status so that a spreadsheet can import the file. The status starts as `pending`, which is more honest than assuming a pass.

Expected output format: a console line naming the output file and a text file whose lines look like `v5.0.0-1.2.5<pending`. Do not treat the printed file count as verified; the script prints only the path. Count the lines in the generated file to confirm how many requirements were exported.

Error handling: missing source files raise `FileNotFoundError`. If the identifier column is absent, the output file will be empty; check the CSV header. Limitations: the script ignores verification levels, so it produces a checklist for every requirement rather than one level. Extend it by filtering a level column if your CSV export provides one.

Testing method: generate the checklist from an official CSV, open it in a text editor, and confirm that identifiers use the `v5.0.0-X.Y.Z` form. Code status: NOT_TESTED in this environment.

## Summary

ASVS turns a vague goal into a testable contract. It is most valuable when requirements are versioned, levels are chosen by risk, and each result is backed by evidence. Used together with [[28-WSTG]] for testing and [[30-SAMM]] for process maturity, it gives an organization a repeatable way to reason about application security.

## References

- [OWASP ASVS Project Overview](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP ASVS GitHub Repository](https://github.com/OWASP/ASVS) — OWASP. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP SAMM](https://owasp.org/www-project-samm/) — OWASP. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/) — OWASP. Accessed 2026-11-27.
