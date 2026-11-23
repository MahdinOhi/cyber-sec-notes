---
title: Security Requirements
aliases:
  - Security Requirements Engineering
  - Non-Functional Security Requirements
tags:
  - system-security
  - application-security
  - requirements
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Requirements

> [!info]+ Key idea
>
> Security requirements are statements that describe how a system must behave when it is attacked, misused, or pushed into an error state. They turn vague goals such as "make it secure" into testable sentences that can be designed for, coded against, and verified, and they are the point where security becomes part of the definition of done.

## Why requirements come first

If you ask a team to "add security," you will get a different answer from every developer. One will add a password complexity rule, another will add a firewall, a third will add encryption. All may be reasonable, but none is necessarily what the system needs. Requirements solve this by stating the desired behaviour in advance, in language that both a developer and a tester can agree on.

A security requirement is usually a non-functional requirement (a constraint on how the system works rather than a feature it offers). Where a functional requirement says "the system shall let a user upload a profile picture," a security requirement says "the system shall reject uploaded files whose content type is not an approved image type and whose size exceeds 2 MB." The second statement can be tested: hand the system a script disguised as an image and check that it is rejected.

Writing requirements early matters because of the cost curve described in [[Secure-Software-Development-Lifecycle]]. A requirement makes a control visible before code exists, so the design can accommodate it. It also creates a shared reference for arguments later: if a tester reports that a password reset link works twice, that is not a matter of opinion once the requirement says tokens are single-use.

## Functional versus security requirements

The two kinds are complementary. A functional requirement describes a capability; a security requirement constrains that capability so it cannot be abused.

| Functional requirement | Companion security requirement |
|---|---|
| The system lets users log in. | The system stores passwords using a memory-hard password hash and never stores them in plain text or a reversible form. |
| The system lets users view their invoices. | The system returns an invoice only if it belongs to the authenticated user; otherwise it returns a not-found or forbidden response. |
| The system accepts file uploads. | The system validates file type and size, stores uploads outside the web root, and never uses the supplied filename as a filesystem path. |
| The system offers a password reset. | Reset tokens are unpredictable, expire within 15 minutes, are single-use, and do not reveal whether an account exists. |
| The system writes an audit trail. | Audit records are append-only, include actor and timestamp, and are protected from modification by application users. |

Notice that each security requirement follows a consistent shape: the system shall do something specific, under a specific condition, with a specific limit. That shape is what makes a requirement testable.

> [!warning]+ Avoid untestable wording
>
> Phrases such as "the system shall be secure," "shall use best practices," or "shall be robust against attacks" are not requirements. They cannot be passed or failed. Replace them with concrete, observable behaviour and a threshold.

## Sources of security requirements

Requirements come from several places, and a good analyst draws from all of them.

- Standards and frameworks. OWASP ASVS provides a ready-made catalogue organised by area (authentication, session management, access control, input validation, and so on) at three levels of increasing rigor. A team can adopt ASVS Level 1 or 2 as a baseline and select the items relevant to their system.

- Regulations and contracts. Payment card data, health records, and personal data each carry obligations that become requirements, such as encryption in transit and retention limits.

- Threat models. A threat discovered during modeling becomes a requirement for a control. If the model says "an attacker can enumerate usernames through the login error message," a requirement follows: "authentication failures return a generic message that does not distinguish unknown user from wrong password." See [[Threat-Modeling-for-Applications]].

- Incident history and past defects. If a previous release had a broken access-control bug, a requirement can demand a specific check on that class of endpoint.

- Organisational policy. Password policy, logging policy, and acceptable-use rules convert into system behaviour.

## Abuse cases: the other side of the story

A use case describes what a legitimate user should be able to do. An abuse case (also called a misuse case) describes what an attacker will try to do, including the steps and the goal. Writing abuse cases is one of the most effective ways to surface requirements that functional thinking misses.

For a file-upload feature, a use case might be "user uploads a JPEG avatar and sees it displayed." Corresponding abuse cases include:

- An attacker uploads a file with a `.php` extension containing a web shell and requests it directly, hoping the server executes it.
- An attacker uploads a huge file to exhaust disk space and deny service to other users.
- An attacker uses `../../etc/passwd` as the filename to try to write outside the upload directory (path traversal).
- An attacker embeds an HTML file with script that runs when another user views the "image" (stored XSS).
- An attacker uploads the same file thousands of times to inflate storage costs.

Each abuse case implies a requirement: validate content not just extension, enforce a size limit, derive storage paths server-side, serve uploads from a domain without active content, and apply rate limits.

> [!tip]+ Abuse cases and STRIDE fit together
>
> Abuse cases are the narrative form of a threat. STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege) is the categorisation. Use abuse cases to tell the story and STRIDE to make sure no category was forgotten.

## Acceptance criteria that prove a requirement

An acceptance criterion is the concrete condition that must hold for a requirement to be considered satisfied. Good security acceptance criteria specify the attack input and the expected safe behaviour. They are written in the same language the tester will use.

For the requirement "reset tokens are single-use and expire," acceptance criteria might be:

1. Given an unused token, when the user submits it, then the password changes and the token cannot be used again.
2. Given a token older than 15 minutes, when submitted, then the request is rejected with a generic error.
3. Given a token from user A, when user B submits it, then the request is rejected and no account is modified.
4. Given repeated requests for resets of unknown and known addresses, when the responses are compared, then they are indistinguishable in status, body, and timing within a small tolerance.

Criterion 4 is a subtle but important point: a requirement about not revealing account existence must account for side channels such as response time, not just the visible text.

Acceptance criteria become test cases. They can be executed manually following the OWASP WSTG or encoded as automated checks in the pipeline.

## Requirement tracing

Tracing means linking each requirement to the artefacts that implement and verify it: the design element, the code module, and the test case. A traceability matrix is a simple table that makes these links explicit.

| Req ID | Requirement | Design element | Code module | Test case | Status |
|---|---|---|---|---|---|
| SEC-07 | Reset tokens single-use and expire in 15 minutes | Auth service: token store with TTL and consumed flag | `auth/tokens.py` | `test_reset_token_single_use`, `test_token_expiry` | Pass |
| SEC-12 | Invoice access limited to owner | API gateway policy plus service check | `api/invoices.py` | `test_invoice_idor`, WSTG-AUTHZ case | Open |
| SEC-19 | Uploads validated by content, size 2 MB | Upload pipeline with MIME sniffing | `uploads/validate.py` | `test_upload_reject_script`, `test_upload_size_limit` | Pass |

Why bother? Three reasons.

- Coverage: if a requirement has no code link, it was never implemented; if it has no test link, it is unverified.
- Impact analysis: when a design changes, tracing shows which requirements and tests are affected, so the team knows what to re-check.
- Assurance: an auditor or reviewer can follow a straight line from a risk to a control to evidence, rather than trusting assertions.

Tracing need not be heavy. A small project can keep the matrix in a Markdown file next to the code. The discipline matters more than the tool. Use stable identifiers such as SEC-07 so links do not break when wording changes.

## Writing good security requirements: a worked set

Imagine a small lab note-taking application with login, note creation, and sharing by link. A few well-formed requirements:

- SEC-01: The system shall hash passwords with a memory-hard function using a unique salt per user and parameters chosen so that verification takes at least a configured minimum time. Related: [[Authentication-Security]].
- SEC-02: The system shall generate sharing tokens with at least 128 bits of entropy from a cryptographically secure random source.
- SEC-03: The system shall authorise every note read and write against the authenticated user's permissions, not against the mere presence of a valid session. Related: [[Authorization-Security]].
- SEC-04: The system shall treat note content as untrusted text and render it with context-appropriate encoding so that embedded markup does not execute. Related: [[Output-Encoding]].
- SEC-05: The system shall record successful and failed authentication attempts with actor, source, and timestamp in an append-only log. Related: [[Logging-Security]].
- SEC-06: The system shall reject requests that exceed a defined rate limit per account and per source address.
- SEC-07: The system shall return generic errors for authentication and reset failures that do not reveal account existence.

Each is specific enough to test and small enough to implement. Notice how several map directly to notes later in this module; that is deliberate, because requirements are the bridge from the process phases to the concrete controls.

## Common mistakes

- Writing requirements as implementation. "Use bcrypt" is a design decision; "store passwords using a salted, computationally expensive hash" is a requirement that survives algorithm changes. Keep the goal, allow implementation to vary.
- Requirements with no owner or priority. Mark which are mandatory and which are aspirational, and assign an owner.
- Copying an entire standard without selection. ASVS has hundreds of items; choose those relevant to the system, or the document becomes noise nobody reads.
- Forgetting negative tests. A requirement is only half verified if you test the happy path. Acceptance criteria must include the abusive input.
- Letting requirements go stale. When the design changes, revisit the affected requirements and their tests; tracing helps here.

## Verification in the lab

For a personal project, a lightweight approach is enough. Create a `SECURITY-REQUIREMENTS.md` in the repository with a table of identifiers, requirements, and acceptance criteria. Add a `tests/security/` directory with one test per criterion. For the note-sharing example, a pytest test can assert that a token is rejected on second use and that another user's note cannot be fetched. Run the tests on every commit. This turns the requirement from a document into an executable check, which is the point of the exercise.

## Summary

Security requirements convert the goal of safety into specific, testable statements about behaviour. They complement functional requirements, come from standards, regulations, threat models, and history, and are sharpened by writing abuse cases. Acceptance criteria define the abusive input and expected safe result. Tracing links each requirement to design, code, and tests so coverage and impact are visible. Done early, requirements make security a property of the definition of done rather than an afterthought.

## References

- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Cheat Sheet Series: Abuse Cases](https://cheatsheetseries.owasp.org/cheatsheets/Abuse_Cases_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Web Security Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, 2021. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
