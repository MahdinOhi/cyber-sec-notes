---
title: Secure Development Lifecycle
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - secure-sdlc
  - process
  - threat-modeling
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/0x03_2025-Establishing_a_Modern_Application_Security_Program/
  - https://owaspsamm.org/
  - https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html
---

# Secure Development Lifecycle

> [!info]+ Key idea
>
> A secure development lifecycle (SDLC) puts security activities into every phase of software work, from requirements to operation. Finding a flaw early is cheaper and safer than finding it after release. OWASP frames this as moving beyond shift-left to pre-code activities such as requirements and design.

## Introduction

Most software defects are cheap to fix during design and expensive to fix after release. Security weaknesses follow the same pattern. A missing authorization rule found in a design review costs a conversation. The same flaw found in production costs an incident response, a patch, and a public disclosure. A secure development lifecycle exists to move discovery earlier.

A secure SDLC is not a single tool or a checklist. It is a set of activities, roles, and decision points attached to the normal software delivery process. It changes what teams write in requirements, how they design, how they code, how they test, and how they operate. OWASP calls for a secure development lifecycle, secure design patterns, a paved road of reusable components, appropriate tooling, threat modeling, and incident post-mortems that improve the process.

This note explains the phases, the security activity in each phase, and how to measure maturity. It complements [[03-Threat-Modeling-with-OWASP|threat modeling]] and [[30-SAMM|SAMM]]. The [[10-A06-2025-Insecure-Design|Insecure Design]] category treats design flaws as a root cause, and this note shows the process that prevents them.

## Roles and Responsibilities

A lifecycle works only when people know their part. Small teams may combine roles, but the responsibilities still exist.

- Product owners own the risk profile. They decide which data is sensitive and which business flows need extra protection. They accept residual risk explicitly.
- Architects own the design. They define trust boundaries, component responsibilities, and reusable patterns. They run or coordinate threat modeling.
- Developers own implementation. They follow the secure coding standard, use paved road components, and write unit and integration tests.
- Reviewers own the human check. They examine changes for authorization, validation, encoding, error handling, and logging.
- Testers own verification. They design negative cases, misuse cases, and access control cases with multiple users.
- Operations owns runtime configuration, patching, monitoring, and incident response.
- Security specialists advise throughout. They help with requirements, threat models, tool tuning, and post-mortems.

The last role is often misunderstood. A security team that appears only at final review becomes a bottleneck and a source of late surprises. OWASP recommends involving security specialists at the beginning of a project, throughout it, and during ongoing maintenance.

## Security Activities in Common Delivery Models

The lifecycle phases do not change with the delivery model, but their timing does.

In a waterfall model, phases happen once in sequence. Security requirements appear in a document, design review happens before build, and testing happens before release. The risk is a long gap between design and feedback. A flaw may remain hidden for months.

In an Agile model, work arrives in short iterations. Each iteration repeats requirements, design, code, and test at a smaller scale. Security activities must fit inside the iteration. Teams add a definition of done, short threat model updates, and automated gates. Threat modeling becomes incremental: when a story changes a data flow or an access control rule, the model is updated.

In a DevOps model, continuous integration and continuous deployment compress the path from commit to production. Gates must be automated because humans cannot review every release manually. Configuration as code, signed artifacts, and staged rollouts become essential. A bad release should be detected by monitoring and reversed quickly.

In all three models, the post-mortem loop is the same. The difference is only how often the loop runs.

## Why Shift-Left Is Not Enough

Shift-left means moving testing earlier in the delivery pipeline. It is useful. A static analysis tool that runs on every commit finds problems before release. But shift-left usually starts at code. It does not help when the design itself is wrong.

Consider an application that lets users reset a password by answering a secret question. Static analysis will not flag this. Unit tests will pass. The scanner will report no finding. Yet the design cannot be made safe, because more than one person may know the answer. OWASP identifies this as an insecure design pattern and explicitly rejects knowledge-based authentication. The only fix is to change the design. This is why OWASP asks teams to move beyond shift-left in the coding space to pre-code activities.

> [!important]+ Design flaw versus implementation defect
>
> An implementation defect is a mistake in correct code. A design flaw is the absence of a needed control. A perfect implementation cannot fix an insecure design. The two have different root causes, occur at different times, and need different remedies.

## The Lifecycle at a Glance

The diagram below shows a secure SDLC as a flow with a feedback loop. Each phase has a security gate. A gate is a decision point where the team confirms that required activities are complete.

```mermaid
flowchart TD
  A["Requirements and risk profile"] --> B["Secure design and threat model"]
  B --> C["Implementation with paved road"]
  C --> D["Code review and static analysis"]
  D --> E["Dynamic and interactive testing"]
  E --> F["Deployment and configuration review"]
  F --> G["Operation monitoring and response"]
  G --> H["Post-mortem and lessons learned"]
  H --> A
  B --> I["Security requirements baseline"]
  I --> D
  C --> J["Secure component library"]
  J --> F
```

The flow starts with requirements and a risk profile. The team records what data it handles and what protection that data needs. The next phase produces a design and a threat model. Implementation uses approved, reusable components. Code review and static analysis examine the code before it merges. Dynamic and interactive testing exercise the running application. Deployment includes a configuration review. Operation adds monitoring and incident response. The post-mortem feeds lessons back into requirements. Two side paths show reusable artifacts: a security requirements baseline and a secure component library.

The loop matters. A lifecycle without feedback repeats the same mistakes. A post-mortem that never changes requirements is paperwork, not improvement.

## Phase 1: Requirements and Risk Profiling

Security work starts before design. The team gathers business requirements and protection requirements together. Confidentiality, integrity, availability, and authenticity are the four common protection properties.

- Confidentiality means only authorized parties can read data.
- Integrity means data cannot be changed without detection.
- Availability means authorized parties can use the system when needed.
- Authenticity means the identity of a user or system can be trusted.

For each data asset, the team asks four questions. What data do we hold? Who may read it? Who may change it? What happens if it is exposed, altered, or unavailable? The answers become security requirements. Examples include "passwords must be stored with an adaptive salted hash," "administrative actions require a second factor," and "all audit records are append-only."

Risk profiling also determines how much security design is needed. A public banking application and a personal recipe blog do not need the same controls. OWASP notes that a lack of business risk profiling is one factor behind insecure design. Budget covers design, build, testing, and operation, including security activities.

Security requirements should be testable. A requirement such as "the application must be secure" cannot be verified. A requirement such as "all session identifiers are invalidated on logout and expire after 30 minutes of inactivity" can be tested.

A small baseline table keeps these requirements visible. The table below shows a fictional local application and four requirements with their verification method.

| Requirement | Protection property | Verification method |
|---|---|---|
| Passwords stored with Argon2id | Confidentiality | Code review and unit test of storage function |
| Account data query filtered by owner | Integrity and confidentiality | Access control test with two users |
| Audit event written on every login failure | Authenticity and accountability | Log inspection in local lab |
| Session ends after 30 minutes idle | Authenticity | Integration test with time control |

This baseline becomes part of the definition of done. A story that touches any of these areas must show that the requirement still holds. If a developer changes the session library, the idle timeout test must still pass.

## Phase 2: Secure Design and Threat Modeling

Secure design is a culture and a method. It constantly evaluates threats and checks that the design resists known attack methods. Threat modeling is its main technique. The team maps data flows, identifies trust boundaries, and asks what can go wrong at each boundary. [[03-Threat-Modeling-with-OWASP|Threat modeling]] covers the methods in detail.

Design review looks for missing controls. Useful questions include these.

- Where does untrusted input enter the system?
- Which component makes each authorization decision?
- What is the failure state of each critical flow?
- How are tenants separated?
- Which external services are trusted, and why?
- What happens when a dependency is unavailable or malicious?

The team should define both use cases and misuse cases. A use case describes expected behavior. A misuse case describes how an attacker might abuse the same feature. A password reset use case says a user recovers access. A misuse case says an attacker enumerates registered accounts through the reset form.

Paved road components reduce repeated mistakes. A paved road is an approved, pre-built way to do a common task. If every team uses the same identity library, the same output encoder, and the same audit logger, a fix in one place helps all applications. The paved road should be easier to use than the insecure alternative. If it is slower, developers will bypass it.

## Phase 3: Implementation

Implementation turns design into code. Security activity here focuses on using the paved road correctly and avoiding dangerous primitives.

Secure coding standards state which functions are allowed. For example, a team may forbid string concatenation in SQL query construction and require parameterized queries. It may forbid `eval`-style dynamic execution. It may require context-aware output encoding. These rules are short and enforceable.

Code often handles secrets. A secret is a credential such as an API key, token, or password. Secrets must come from a secret store or environment variable, never from source code. The inventory and reference scripts in this vault follow that rule by using synthetic data and local paths.

Implementation also includes dependency selection. Every library is a supply chain decision. A03 Software Supply Chain Failures covers this in detail. Developers should prefer maintained, signed components from official sources and avoid adding dependencies for a few lines of code.

> [!note]+ Definition of done
>
> A user story is not done when the feature works. It is done when it works, has tests, passes review, uses approved components, logs its security events, and meets its security requirements.

## Phase 4: Code Review and Static Analysis

Code review is a human check. A reviewer reads the change and asks whether it follows the design and the secure coding standard. Review is strongest when it uses a checklist. The checklist should include authorization, validation, encoding, error handling, logging, and secrets. Reviewers should focus on behavior at trust boundaries rather than style.

Static application security testing (SAST) reads source code without running it. SAST tools find patterns such as concatenation into a query, use of a weak hash, or an unchecked return value. SAST is fast and fits in continuous integration. It also produces false positives. A false positive is a finding that is not a real flaw. Teams must triage findings and tune rules.

A useful review metric is the escape rate. An escape is a flaw found after the phase where it should have been caught. High escape rates from review to testing mean the checklist is weak. High escape rates from testing to production mean test coverage is weak.

## Phase 5: Dynamic and Interactive Testing

Dynamic application security testing (DAST) exercises a running application from the outside. A scanner sends requests and inspects responses. ZAP is a common open-source DAST tool; see [[32-ZAP|ZAP]]. DAST finds issues that depend on runtime behavior, such as a missing security header or a verbose error page.

Interactive application security testing (IAST) combines both views. An agent inside the running application observes data flow as tests exercise it. IAST can link a tainted input to a dangerous sink with fewer false positives than SAST alone.

Testing must include access control cases. Automated scanners are weak at authorization because they cannot easily tell whose data a response contains. Testers need explicit cases with two users and a resource owned by one of them. Access control testing is covered in [[05-A01-2025-Broken-Access-Control|A01 Broken Access Control]] and [[21-API5-Broken-Function-Level-Authorization|API5]].

A minimal test matrix makes this concrete. Suppose a local application exposes a record endpoint. The matrix below lists the cases a tester should run with two accounts, Alice and Bob, where Alice owns record 42.

| Case | Caller | Request | Expected result |
|---:|---|---|---|
| 1 | Alice | Read record 42 | 200 with Alice's data |
| 2 | Bob | Read record 42 | 403 or 404, no data |
| 3 | Anonymous | Read record 42 | 401 |
| 4 | Bob | Update record 42 | 403 or 404, no change |
| 5 | Alice | Read record 43 | 403 or 404, no data |
| 6 | Bob | List records | Only Bob's records |

Case 5 matters because a developer may check that the caller is logged in but forget to check ownership. Case 2 matters because an response that returns an error body containing the record still leaks data. Testers should assert on the body, not only the status code.

Negative tests also cover malformed input. A tester sends missing fields, extra fields, wrong types, oversized values, and unexpected characters. The application should reject these consistently and log them without echoing secrets. This links A05 Injection, A10 Mishandling of Exceptional Conditions, and A09 Security Logging and Alerting Failures in one test activity.

> [!warning]+ Test only authorized targets
>
> Use local virtual machines, containers, CTF platforms, intentionally vulnerable applications, or systems with explicit written permission. Do not point a scanner at a system you do not own.

## Phase 6: Deployment and Configuration Review

A secure application can be deployed insecurely. Deployment review checks the runtime settings. This includes TLS configuration, security headers, cloud storage permissions, debug flags, default accounts, and container privileges. A02 Security Misconfiguration covers these settings in detail.

Infrastructure as code helps. It stores configuration in version-controlled files so the same review process applies. A manual console change breaks repeatability and is hard to audit. The deployed environment should match development and testing except for credentials.

Deployment also covers build integrity. The build pipeline must verify dependencies and sign artifacts. A08 Software or Data Integrity Failures covers unsigned updates and untrusted artifacts.

## Phase 7: Operation, Monitoring, and Response

Security work continues after release. Operation includes logging, alerting, patching, and incident response. A09 Security Logging and Alerting Failures explains why logs without alerts have little value. A10 Mishandling of Exceptional Conditions explains why error handling must fail closed.

Vulnerability management tracks known weaknesses in deployed components. A03 Software Supply Chain Failures covers inventory, Software Bill of Materials (SBOM), and patch processes. The team should monitor CVE and National Vulnerability Database (NVD) feeds for components it uses.

When an incident happens, follow an incident response plan. NIST Special Publication 800-61 is a common reference. After the incident, run a blameless post-mortem. A blameless post-mortem focuses on system causes rather than individual fault. Its output must change requirements, design patterns, or tests. Otherwise the loop in the diagram is broken.

## Measuring Maturity with SAMM

OWASP SAMM describes nine practices across five business functions. The functions are Governance, Design, Implementation, Verification, and Operations. Each practice has maturity levels from zero to three. Level zero means the activity is not performed. Level three means it is optimized across the organization.

A team can use SAMM to set a target. A small team may aim for level one in a few practices. A team handling regulated data may aim for level two or three in Design and Verification. The value is in the honest gap assessment. An organization that claims high maturity without evidence gains nothing.

SAMM is described fully in [[30-SAMM|SAMM]]. It is a process model, not a product certification.

## A Local Pipeline Configuration Example

The following YAML file describes a minimal continuous integration pipeline with security gates. It is illustrative and uses generic step names. No secrets appear in the file.

Purpose: show where security activities sit in a pipeline. Prerequisites: a local CI runner or a text editor. Dependencies: none to read the file. Code validation: `NOT_TESTED` because it is illustrative configuration.

```yaml
stages:
  - build
  - static_analysis
  - test
  - dynamic_scan

security_gates:
  sast:
    fail_on: high
    exclude_paths:
      - "tests/fixtures/"
  dependencies:
    sbom_format: "CycloneDX"
    fail_on_critical: true
  tests:
    require_access_control_cases: true
  dynamic_scan:
    target: "http://127.0.0.1:8080"
    schedule: "nightly"
```

The `security_gates` block defines four gates. `sast` fails the build on high-severity findings and excludes test fixtures. `dependencies` produces a CycloneDX SBOM and fails on critical vulnerabilities. `tests` requires explicit access control cases. `dynamic_scan` targets a local address on a nightly schedule.

Expected output is not a printed result but a pipeline decision: pass or fail at each gate. Error handling depends on the runner; a failed gate should block promotion. Security considerations: keep the target local and do not store credentials in the file. Use environment variables or a secret store. Limitations: the file is a design sketch, not a runner-specific configuration. Testing method: read the file and confirm each gate maps to a phase in the lifecycle diagram.

## Building a Security Culture

Process documents alone do not change behavior. OWASP emphasizes culture and shared responsibility. Two practices help.

A security champion is a developer who has extra security training and acts as a local point of contact. The champion is not the only person responsible for security. Instead, the champion raises questions early, helps reviewers, and carries lessons between teams. The role works best when it is time-boxed and supported by management.

Blameless learning is the second practice. When a flaw is found, the team asks which process allowed it, not which person wrote it. The answer might be a missing requirement, an unclear pattern, or a tool that produced too much noise. A blame culture encourages people to hide mistakes, which makes detection harder.

Training should be tied to real work. A generic annual video has little effect. A short session on the team's actual threat model, followed by a review of a recent local bug, is more useful. [[33-Juice-Shop-and-WebGoat|Juice Shop and WebGoat]] provide safe targets for hands-on practice.

> [!note+] Evidence over assertion
>
> A mature process leaves records. Security requirements, threat models, review checklists, test results, and post-mortems are evidence. A team that cannot show evidence should not claim maturity.

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, the secure development lifecycle is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of the secure development lifecycle commonly produce the following observations.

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

Related notes: [[03-Threat-Modeling-with-OWASP|Threat modeling]], [[30-SAMM|SAMM]].

## Common Mistakes

- Treating security as a final review step. Review cannot fix a missing design.
- Measuring success by tool count. Tools do not equal outcomes.
- Writing untestable security requirements. Vague goals produce vague results.
- Skipping the post-mortem feedback loop. The same flaw then returns.
- Letting the paved road become slower than the insecure path. Developers will avoid it.
- Logging every event without alerting on any of them. Storage grows and detection fails.
- Forcing frequent password rotation without evidence of breach. Modern guidance discourages it; see [[11-A07-2025-Authentication-Failures|A07 Authentication Failures]].

## Summary

A secure SDLC attaches security activities to every phase. Requirements define protection needs. Design and threat modeling find missing controls. Implementation uses paved road components. Review and static analysis catch code defects. Dynamic testing checks runtime behavior. Deployment review checks configuration. Operation adds monitoring and response. A post-mortem closes the loop. SAMM measures how well the organization performs these activities. The next note explains threat modeling, the core pre-code technique.

## References

- [OWASP Top 10 2025: Establishing a Modern Application Security Program](https://owasp.org/Top10/2025/0x03_2025-Establishing_a_Modern_Application_Security_Program/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Secure Product Design Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Software Assurance Maturity Model](https://owaspsamm.org/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST Special Publication 800-218 Secure Software Development Framework](https://csrc.nist.gov/publications/detail/sp/800-218/final) — NIST. Accessed 2026-11-27.
- [The Threat Modeling Manifesto](https://threatmodelingmanifesto.org/) — Threat Modeling Manifesto contributors. Accessed 2026-11-27.
