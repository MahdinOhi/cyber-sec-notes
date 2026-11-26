---
title: OWASP ASVS
aliases:
  - Application Security Verification Standard
  - ASVS
tags:
  - web-security
  - owasp
  - verification
  - framework
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP ASVS

The Application Security Verification Standard (ASVS) is an OWASP project that defines a detailed set of security requirements for web applications. Where the Top 10 is a short awareness list, ASVS is a comprehensive verification catalogue. This note explains what ASVS is, how it is structured, how to use its levels, and how it relates to testing and secure development. The current Top 10 overview is [[OWASP-Top-10-2025-Overview]].

> [!info]+ Key idea
>
> ASVS is a list of testable security requirements organized by topic and verification level. Use it to define what secure means for a specific application, then verify each requirement through design review, code review, or testing.

## Fundamentals

### What ASVS is for

ASVS answers the question, "How much security verification does this application need, and what exactly do we check?" It provides a common language for developers, testers, architects, and clients. A team can select a level, map requirements to its stack, and produce a measurable verification result.

The standard is openly licensed and maintained by OWASP. It is not a law or a certification body. It is a requirements catalogue that teams adopt voluntarily or reference in contracts.

### The three verification levels

ASVS defines three levels of increasing rigor.

- Level 1 is the baseline. It covers requirements that any application should meet. Automated verification and simple checks can cover much of it.
- Level 2 is for applications that handle sensitive data. It requires design and code review in addition to testing.
- Level 3 is for high-value or high-risk systems. It adds architecture review, deeper testing, and evidence of secure processes.

Choose a level based on risk, not ambition. A public brochure site may need Level 1. A banking application needs Level 2 or 3. State the target level at the start of a project so that expectations are clear.

> [!note+] ASVS and the Top 10
>
> The Top 10 tells you which broad risks matter most. ASVS tells you the specific requirements to verify. Use the Top 10 for awareness and prioritization, then use ASVS for detailed coverage. The Web Security Testing Guide provides procedures to test the requirements; see [[OWASP-WSTG]].

### Structure of the standard

ASVS groups requirements into chapters such as:

- Architecture, design, and threat modeling.
- Authentication.
- Session management.
- Access control.
- Validation and sanitization.
- Cryptography.
- Error handling and logging.
- Data protection.
- Communication security.
- Web front-end security.
- Web services and application programming interface (API) security.
- Configuration.
- Secure development and operations.

Each requirement has an identifier, a description, and a level. A requirement may appear at more than one level with increasing detail.

## Technical internals

### How a requirement is written

An ASVS requirement is written as a verifiable statement. For example, a requirement may say that the application must use a password hashing function with appropriate cost and unique salts. A verifier can inspect code or configuration and decide pass or fail. This testability is what distinguishes ASVS from vague guidance.

Each requirement has a stable identifier such as V2.1.1. The prefix indicates the chapter. Keeping identifiers stable lets tools and trackers reference them across versions.

### Mapping ASVS to the Top 10

A useful exercise is to map Top 10 categories to ASVS chapters. The table below gives an approximate mapping. Always check the current ASVS document for exact requirement identifiers.

| Top 10 2025 category | Relevant ASVS chapters |
|---|---|
| A01 Broken Access Control | Access Control, Authentication, Session Management |
| A02 Security Misconfiguration | Configuration, Communication Security |
| A03 Software Supply Chain Failures | Secure Development and Operations |
| A04 Cryptographic Failures | Cryptography, Data Protection, Communication Security |
| A05 Injection | Validation and Sanitization, Web Front-End Security |
| A06 Insecure Design | Architecture, Design, and Threat Modeling |
| A07 Authentication Failures | Authentication, Session Management |
| A08 Software or Data Integrity Failures | Cryptography, Secure Development and Operations |
| A09 Security Logging and Alerting Failures | Error Handling and Logging |
| A10 Mishandling of Exceptional Conditions | Error Handling and Logging, Validation and Sanitization |

The mapping is many-to-many. A single ASVS requirement can support several Top 10 categories, and a category can span several chapters. Do not treat the table as exact; use it for planning.

### Verification methods

ASVS supports three methods.

1. Design review examines architecture diagrams, threat models, and data flow diagrams.
2. Code review inspects implementation for correct controls.
3. Dynamic testing exercises a running application.

Level 1 relies mostly on testing. Level 2 adds code review. Level 3 adds design review. A complete verification records which method was used for each requirement.

The diagram below shows how levels add methods.

```mermaid
flowchart TD
  L1["Level 1 baseline"] --> Test["Dynamic testing"]
  L2["Level 2 sensitive data"] --> Test
  L2 --> Code["Code review"]
  L3["Level 3 high risk"] --> Test
  L3 --> Code
  L3 --> Design["Design and threat model review"]
  Test --> Report["Verification report"]
  Code --> Report
  Design --> Report
```

Read the diagram as layered assurance. Each level includes the methods of the one below it and adds more. The report collects evidence from all methods.

### Using ASVS in a development lifecycle

A team can adopt ASVS at several points. During design, select the target level and map requirements to architecture decisions. During implementation, turn requirements into acceptance criteria. During code review, check requirements directly. During testing, use the WSTG to exercise them. During release, produce a coverage report.

Automated tools cover some requirements. Manual review covers the rest. Record gaps honestly. A requirement marked as not verified is different from a failed requirement.

## Security analysis

### What ASVS does well

ASVS converts broad guidance into precise requirements. It is stack-neutral, so it applies to Java, Python, Node.js, and other environments. Its levels support risk-based decisions. Its identifiers support tracking. It is openly licensed, so it can be embedded in internal standards and contracts.

### Limitations

1. ASVS does not tell you how to test a requirement in step-by-step detail. Use the WSTG for that.
2. It is not a certification. A claim of ASVS use needs evidence and scope.
3. It cannot cover every technology-specific edge case.
4. A checklist mindset can reduce it to box-ticking. Pair it with threat modeling.
5. Requirements change between versions. Record which version you used.

> [!warning]+ Avoid this mistake
>
> Do not claim "ASVS Level 2 compliant" without a scoped verification report that lists requirements, methods, results, and gaps. A claim without evidence is not meaningful.

### Choosing a level

Base the decision on data sensitivity, regulatory duties, and attacker motivation. Consider the blast radius of a breach. A system that stores health records or payment data deserves Level 2 at minimum. A system that controls industrial equipment may need Level 3. Document the rationale so future reviewers understand the choice.

## Practical implementation

### Turning a requirement into an acceptance criterion

The illustrative text below shows how a requirement becomes a testable story.

```text
Requirement theme: Authentication uses a vetted password hashing function.
Acceptance criterion: Given a new user, when the account is created,
the stored value is an Argon2id encoded hash with a unique salt,
and no plaintext password appears in the database or logs.
Verification method: code review plus a local database inspection.
ASVS version: record the version used in the report.
```

Explain the format. The criterion states a condition, an action, and an observable result. It names the verification method. It records the version. This turns a standard into work a developer can complete and a tester can check.

### A simple requirements tracker

```python
# Illustrative ASVS-style tracker for a local lab.
REQUIREMENTS = [
    {"id": "LAB-AUTH-01", "text": "Passwords use Argon2id", "level": 2, "status": "pass"},
    {"id": "LAB-LOG-01", "text": "Security events are logged", "level": 1, "status": "pass"},
    {"id": "LAB-LOG-02", "text": "Alerts have an owner", "level": 2, "status": "not_verified"},
]

def summary(items):
    counts = {}
    for item in items:
        counts[item["status"]] = counts.get(item["status"], 0) + 1
    return counts

print(summary(REQUIREMENTS))
```

Purpose: the script counts verification statuses for a local exercise. Dependencies are Python 3.11 standard library. Expected output is a dictionary such as `{'pass': 2, 'not_verified': 1}`. Security implication: distinguishing not verified from fail keeps reports honest. A common error is treating missing evidence as a pass. Verify by adding a failed dummy item and confirming the count changes.

### Verifying a requirement with a local check

```bash
grep -R "argon2\|PasswordHasher" ./src/ || echo "no vetted hashing found"
```

Purpose: the command searches local source for evidence of a vetted password hashing call. `grep -R` searches recursively. The fallback message makes absence visible. Prerequisites are a local source tree. Expected output is matching lines or the message. Security implication: a search is a hint, not proof; follow with code review. A common error is stopping at the search result. Verify by reading the matched code and confirming the library is configured correctly.

## Advanced topics

### ASVS and contracts

Some organizations reference ASVS in procurement. Specify the version, the target level, the scope, and the evidence expected. Without these details, a claim is ambiguous. Include the right to review results. Treat the standard as a shared specification, not as leverage.

### Customizing ASVS

Teams may add requirements for their domain. Keep additions separate from the core identifiers so that upgrades remain simple. Document why each addition exists. Map custom requirements to the same verification methods.

### Measuring improvement

Track verification results over releases. A rising pass rate shows progress. A growing not-verified count shows gaps in test coverage. Review failed requirements for root causes and feed them into secure design. Combine with [[OWASP-SAMM]] for program maturity and [[OWASP-Cheat-Sheet-Series]] for implementation guidance.

## Summary

ASVS is a detailed, testable catalogue of web security requirements with three verification levels. Use the Top 10 to prioritize risks, ASVS to define requirements, and the WSTG to test them. Choose a level by risk, record methods and evidence, and keep not-verified distinct from failed.


## Review questions with worked answers

Question one. What is the difference between ASVS and the Top 10? The Top 10 is a short awareness list of risks. ASVS is a detailed catalogue of testable requirements.

Question two. How many verification levels does ASVS define? Three. Level 1 is the baseline, Level 2 is for sensitive data, and Level 3 is for high-risk systems.

Question three. Which verification methods support the levels? Dynamic testing, code review, and design review. Higher levels add methods rather than replacing lower ones.

Question four. Why are stable requirement identifiers useful? Tools, trackers, and reports can reference them across versions without ambiguity.

Question five. Is ASVS a certification? No. It is an openly licensed requirements catalogue. A claim of use needs a scoped report with evidence.

Question six. How does ASVS relate to WSTG? ASVS defines what to verify. WSTG explains how to test. Cheat sheets show how to implement. SAMM measures program maturity.

## Extended scenario: selecting a level

A team builds a public brochure site with a contact form. Level 1 is reasonable. A team builds a banking application with payment data. Level 2 is a minimum, and Level 3 may be appropriate for critical functions. Record the choice and the reasoning in the project plan.

The level determines the evidence expected. A Level 1 verification can rely mostly on testing. A Level 2 verification needs code review for requirements such as password storage and access control. A Level 3 verification adds architecture review and threat models. Choose a level that the team can actually verify. An ambitious level with no evidence is worse than a modest level done well.

## Extended scenario: turning requirements into tests

A requirement states that the application must use a vetted password hashing function. The equivalent test checks the code for Argon2id or another approved function and inspects a sample stored hash. The result is pass, fail, or not verified. Not verified is different from fail. A report that marks everything as pass without evidence is misleading.

Build a matrix with requirement identifiers in rows and verification methods in columns. Record which method was used for each requirement and where the evidence lives. This matrix becomes the verification report. Keep it with the release artifacts.

```python
# Illustrative verification matrix for a local lab.
MATRIX = [
    {"id": "LAB-AUTH-01", "method": "code review", "result": "pass",
     "evidence": "src/auth.py line 42"},
    {"id": "LAB-LOG-01", "method": "dynamic test", "result": "pass",
     "evidence": "lab-run-2026-11-26"},
    {"id": "LAB-DES-01", "method": "design review", "result": "not_verified",
     "evidence": ""},
]

def counts(rows):
    out = {}
    for row in rows:
        out[row["result"]] = out.get(row["result"], 0) + 1
    return out
```

Explain the code. The matrix records an identifier, method, result, and evidence location. Dependencies are Python 3.11. Expected output is a count by result. Security implication: distinguishing not verified from pass keeps the report honest. A common error is leaving the evidence field empty on a pass. Verify by adding a row with missing evidence in the lab.

## Extended scenario: using ASVS in procurement

A contract references ASVS. Specify the version, target level, scope, and evidence expected. Without these details, a claim is ambiguous. Ask for the verification matrix, not only a summary. Include the right to review results. Treat the standard as a shared specification that both parties understand.

## Extended scenario: keeping current

ASVS is updated over time. Record the version used in each report. When a new version appears, compare requirement identifiers and update internal templates. A requirement that changed level may affect the verification plan. Feed changes back into code review checklists and automated tests.

## Extended scenario: combining with other projects

Use the Top 10 to choose priorities. Use ASVS to define requirements. Use WSTG to test them. Use cheat sheets to implement fixes. Use SAMM to improve the process that produces the software. Each project answers a different question. Using only one leaves gaps.

## Final notes

ASVS turns security expectations into verifiable statements. Choose a level by risk, record methods and evidence, keep not-verified distinct from failed, and maintain a versioned matrix. Pair it with the testing guide and the maturity model for a complete program.


## Extended questions and practical notes

Question seven. What is a verification requirement? A testable statement about a security control, such as the use of a password hashing function with a unique salt.

Question eight. What does Level 3 add over Level 2? Architecture and design review with evidence of continuous improvement, in addition to testing and code review.

Question nine. Why keep requirement identifiers stable? Tools and reports can reference them across versions even when wording changes.

Question ten. How do you handle a requirement that does not apply? Record it as not applicable with a reason. Do not mark it as pass.

## Extended scenario: building a verification plan

A team adopts ASVS Level 2 for a new service. They list the chapters and select the requirements relevant to the stack. A static site has no database requirements. An API has communication and API security requirements. For each requirement they choose a method: dynamic test, code review, or design review. They record where evidence will be stored.

During the release they fill the matrix. A requirement for secure password storage is verified by code review and a database inspection. A requirement for security headers is verified by a dynamic test. A requirement for threat modeling is verified by a design review. Any gap is recorded as not verified and scheduled.

## Extended scenario: a failed verification

A requirement says that session identifiers must be rotated after authentication. The code rotates them only in one of two login paths. The verification marks the requirement as failed. The developer fixes the second path and reruns the test. The matrix records the new result and the evidence. This loop is the point of a standard: it makes gaps visible and verifiable.

## Extended scenario: contractor and client use

A client asks for evidence that a vendor followed ASVS. The vendor supplies a matrix with scope, version, level, methods, results, and evidence. The client can review it. A simple claim of compliance is not useful. Specify these fields in the contract so both sides know what to produce.

## Extended scenario: keeping the standard current

ASVS is revised. A requirement moves from Level 1 to Level 2. The team updates its verification plan and template. They keep old reports with the version recorded. Comparing reports across versions requires care because the requirement set changed. Preserve the version field in every artifact.

## Extended scenario: combining with SAMM

ASVS measures an application. SAMM measures the program. A team can pass ASVS verification for one release yet have a fragile process that does not repeat it. Use SAMM to improve the process that produces the evidence. Use ASVS to define the evidence. Together they support sustained quality.

## Final notes (continued)

ASVS provides detailed, testable security requirements with three levels. Choose by risk, record methods and evidence, distinguish not verified from fail, and keep a versioned matrix. Pair with WSTG, cheat sheets, SAMM, and the Top 10 for a complete program.


## Final verification note

ASVS converts security expectations into verifiable statements. Choose a level by risk, record the method and evidence for each requirement, and keep not-verified distinct from failed. A claim of use without a scoped matrix is not meaningful. Record the ASVS version in every report.

Use the Top 10 to prioritize, ASVS to define requirements, WSTG to test them, cheat sheets to implement fixes, and SAMM to improve the program. Cite the OWASP project page and record the access date. This completes the set of five OWASP resources in this chapter.

## References

- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP ASVS repository and documents](https://github.com/OWASP/ASVS) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-26.
- [OWASP SAMM](https://owasp.org/www-project-samm/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-218 Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST. 2022. Accessed 2026-11-26.
- [ISO/IEC 27034 Application Security](https://www.iso.org/standard/54788.html) — ISO. Accessed 2026-11-26.
