---
title: Secure Software Development Lifecycle
aliases:
  - SSDLC
  - Secure SDLC
tags:
  - system-security
  - application-security
  - ssdlc
  - process
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Software Development Lifecycle

> [!info]+ Key idea
>
> A secure software development lifecycle (SSDLC) is the ordinary process of planning, building, testing, and maintaining software with security activities inserted at every phase and explicit decision points (gates) where insecure work is stopped. The central principle is that security added early is cheap and effective, while security bolted on at the end is expensive and incomplete.

> [!note]+ First, the plain SDLC
>
> A software development lifecycle (SDLC) is the framework teams use to move an idea into working software: requirements, design, implementation, testing, deployment, and maintenance. If that sequence is new to you, think of it as the same stages used to build a house: decide what is needed, draw plans, build, inspect, move in, and repair over time. The SSDLC keeps those stages and adds a security thread through each one.

## Why a lifecycle is needed at all

A common beginner assumption is that security is a testing step near the end: write the code, run a scanner, fix what it finds, ship. This fails for three reasons.

First, the cost of a fix grows steeply with time. A missing authorisation check caught while drawing the design might be a one-line change in a diagram. The same flaw found in production after a breach may require an emergency patch, customer notification, and legal review. Industry has measured this pattern for decades; the exact multipliers vary, but the direction is universal.

Second, some flaws cannot be found by testing at the end. A design that lets any authenticated user read any other user's records is not a coding bug that a scanner can point to. It is a structural decision, and only design review or threat modeling can catch it.

Third, a single final scan produces a wall of findings with no context. Developers cannot tell which are important, and the team either ignores the report or fixes the easy items. Security that is part of every phase produces smaller, better-understood work at the point where the person has the most context.

The SSDLC is the formal answer. It is also the model behind NIST's Secure Software Development Framework (SSDF), which organises secure development practices into preparing the organisation, protecting the software, producing well-secured software, and responding to vulnerabilities. OWASP's SAMM describes the same journey as a maturity model.

## The SSDLC phases at a glance

The diagram below shows a typical SSDLC as a loop rather than a straight line, because maintenance feeds new requirements and because a failed gate sends work back to an earlier phase.

```mermaid
flowchart TD
    A["1. Planning and Requirements"] -->|"security requirements, abuse cases"| B["2. Secure Design"]
    B -->|"architecture review, threat model"| C["3. Implementation"]
    C -->|"secure coding, code review, SAST"| D["4. Testing and Verification"]
    D -->|"DAST, IAST, SCA, pentest"| E["5. Release and Deployment"]
    E -->|"hardened config, secrets check"| F["6. Operations and Maintenance"]
    F -->|"patching, monitoring, incident response"| A
    D -->|"gate fails: defects returned"| C
    B -->|"gate fails: redesign"| A
    E -->|"critical flaw found: rollback"| C
```

Read the diagram as follows. Each arrow carries the security artefact that moves work forward: requirements into design, a threat model into implementation, test results into deployment. The three backward arrows are the gates. A gate is a decision point where a criterion must be met before work continues. If a design review finds an unacceptable trust boundary, work returns to requirements. If testing finds a critical injection flaw, work returns to implementation. If a critical flaw appears after release, the team rolls back and fixes it. Security is therefore not a final inspection but a set of feedback loops.

## Phase 1: Planning and requirements

In this phase the team decides what the software will do. The security thread adds three activities.

- Define security requirements alongside functional ones. A functional requirement says "the system lets a user reset a password." A security requirement says "a password reset token is single-use, expires in 15 minutes, and is not predictable." Details are in [[Security-Requirements]].

- Write abuse cases. An abuse case describes how an attacker could misuse a feature, such as "an attacker enumerates account existence through the reset form." This is the negative image of a use case.

- Identify regulatory and policy constraints. If the system handles health or payment data, requirements such as encryption at rest and audit logging are not optional.

Gate criterion for this phase: every feature has at least one security requirement and one considered abuse case, and the acceptance criteria include how the security behaviour will be tested.

## Phase 2: Secure design

Here the team decides how the software will work: components, data stores, communication paths, and trust relationships. Security activities include:

- Applying secure design principles such as least privilege, fail-safe defaults, complete mediation, and defence in depth. See [[Secure-Design]].

- Mapping trust boundaries. A trust boundary is a point where data crosses from a less trusted area to a more trusted one, such as an internet request entering the application or the application reading a database. Every boundary is a place that needs validation and authorisation.

- Producing a threat model. For applications this means STRIDE analysis per component, data flow diagrams, and ranked risks. See [[Threat-Modeling-for-Applications]].

- Choosing secure technologies and patterns, such as a framework with built-in output encoding rather than hand-built HTML strings.

Gate criterion: the design has been reviewed, the attack surface is documented, and every high-risk threat from the model has a planned control.

## Phase 3: Implementation

This is where code is written. Security activities include:

- Following secure coding standards and using safe APIs. See [[Secure-Coding]].

- Validating all input at trust boundaries and encoding all output for its context. See [[Input-Validation]] and [[Output-Encoding]].

- Performing peer code review with a security checklist. See [[Code-Review]].

- Running static application security testing (SAST) in the developer's editor and in continuous integration. See [[Static-Application-Security-Testing]].

- Keeping secrets out of source and checking dependencies before adding them. See [[Secrets-Detection]] and [[Dependency-Security]].

Gate criterion: code review is complete, no high-severity static-analysis finding is unresolved without a documented waiver, and no secret or known-vulnerable dependency is present.

## Phase 4: Testing and verification

Here the assembled software is exercised. Security adds several complementary test types, each with a different view:

- Dynamic application security testing (DAST) probes the running application from outside, like an attacker who knows nothing about the code. See [[Dynamic-Application-Security-Testing]].

- Interactive application security testing (IAST) instruments the application from inside to observe how requests reach sinks. See [[Interactive-Application-Security-Testing]].

- Software composition analysis (SCA) checks the third-party dependency tree for known vulnerabilities and licence problems. See [[Software-Composition-Analysis]].

- Authenticated testing and manual testing follow the OWASP Web Security Testing Guide to find logic flaws tools miss. See [[Application-Security-Testing]].

Gate criterion: all critical and high findings are fixed or formally accepted, and the security acceptance criteria from phase 1 have been executed with recorded results.

## Phase 5: Release and deployment

A secure build can be undermined by an insecure release. Security activities here include:

- Hardening the runtime configuration: disabling debug mode, removing default accounts, setting secure headers, and applying the relevant baseline from Module 3.

- Managing secrets through a secrets manager or environment injection rather than baking them into build artifacts. See [[Secrets-Management]] in Module 3 and [[Secrets-Detection]] here.

- Verifying the software bill of materials (SBOM) that records exactly which components shipped. See [[Software-Bill-of-Materials]].

- Having a rollback plan and an incident contact ready.

Gate criterion: a deployment checklist is signed off, secrets are confirmed absent from the artifact, and rollback has been tested.

## Phase 6: Operations and maintenance

Software spends most of its life here. Security continues with:

- Monitoring for exploitation attempts and anomalous behaviour, feeding Module 6 detection practice.
- Tracking new vulnerabilities in dependencies and patching on a defined cadence. See [[Dependency-Security]] and the patch lifecycle in Module 4.
- Re-running the threat model when the design changes, and repeating assessment after major changes.
- Feeding lessons learned into the next planning phase, which is why the diagram loops back.

Gate criterion: vulnerability remediation times are within the agreed service level, and the threat model is current.

## Comparison with a traditional SDLC

The two models use the same skeleton. The difference is what gets added and when.

| Aspect | Traditional SDLC | Secure SDLC |
|---|---|---|
| Requirements | Functional behaviour only | Functional plus security requirements, abuse cases, and acceptance criteria |
| Design | Architecture driven by features and performance | Architecture reviewed for trust boundaries, attack surface, and threats |
| Implementation | Style and correctness review | Security-focused review plus secure coding standards and SAST |
| Testing | Functional and performance testing | Plus DAST, IAST, SCA, and manual security testing |
| Release | Build and deploy | Plus configuration hardening, secret checks, SBOM, and rollback readiness |
| Maintenance | Fix bugs and add features | Plus vulnerability monitoring, patching, and threat-model refresh |
| Decision points | "Does it work?" | "Does it work, and is it safe to ship?" |
| Responsibility | Security is a separate team's problem | Security is shared; specialists coach and set gates |

> [!important]+ The key difference is timing and ownership
>
> In a traditional SDLC, security is a gate at the end owned by a separate team, which creates an adversarial "throw it over the wall" dynamic. In an SSDLC, security is a continuous property owned by the people building the software, with specialists providing standards, tools, and coaching. The gates still exist, but they check work that was already shaped by security thinking.

## Gate design: making the lifecycle real

A gate that everyone can wave through is decoration. Effective gates have four properties:

- They are objective, expressed as a measurable criterion such as "zero critical findings" rather than "security looks fine."
- They are early and small, so a failure is cheap to fix.
- They produce an artefact (a review record, a threat model, a scan report) that can be audited later.
- They allow a documented exception, with an owner, a reason, and an expiry date, so that risk is accepted deliberately rather than silently.

A common failure mode is the "scan gate" that only counts tool findings. Tools produce false positives and miss logic flaws, so a gate that relies on a single scanner gives false comfort. Combine automated results with human review, as discussed in [[Code-Review]] and [[False-Positives]] in Module 5.

## Integrating security into agile and DevOps

Many teams work in short iterations rather than one long sequence. The SSDLC still applies, compressed.

- Put security requirements into the definition of done for each user story.
- Run SAST and dependency checks on every commit in continuous integration (CI), failing the build on high-severity findings.
- Run DAST against a staging environment on a schedule or on release candidates.
- Keep a lightweight threat model that is updated when a story changes the design, rather than a massive document that goes stale.
- Treat the security specialist as a coach who helps the team make decisions, not a final approver who blocks everything.

This is the idea behind the term DevSecOps (integrating security into development and operations pipelines). The tools change but the principle is the same: small, frequent security checks at the point of change.

## Metrics that show the lifecycle works

To know whether the SSDLC is functioning, teams track a few outcome measures rather than counting activities.

- Escape rate: the number of security defects found in production versus found earlier. A healthy programme shifts the ratio toward earlier discovery.
- Mean time to remediate: how long a known vulnerability stays open, by severity.
- Gate pass rate on first attempt: if almost everything passes immediately, gates may be too weak; if almost nothing passes, requirements may be unclear.
- Coverage: the share of repositories with SAST, SCA, and secret scanning enabled, and the share of releases with a threat model.
- Recurrence: whether the same flaw class keeps appearing, which signals a training or pattern gap.

These metrics should drive improvement, not individual blame. A metric used as a weapon produces hidden work and inaccurate reports.

## Roles and responsibilities

An SSDLC fails when everyone assumes someone else owns security. A clear division of labour keeps the gates meaningful without turning every developer into a specialist.

- Developers own the security of the code they write. They run local checks, follow the secure coding standard, respond to findings, and write tests that prove fixes. They are the first line of defence because they have the most context.

- Reviewers (peer developers) check logic and intent, especially authorisation and trust-boundary decisions. They use the checklist in [[Code-Review]] and verify that fixes are real.

- The security team defines standards, selects and tunes tools, performs deeper testing such as threat modeling and manual assessment, and coaches. It sets the gates but should not be the only group that can pass them; otherwise development waits on a bottleneck.

- Architects own the design review and keep the threat model current. They decide where trust boundaries sit and which controls address the highest risks.

- Product and requirement owners include security requirements in the backlog and accept the trade-offs when a risk is deliberately accepted. They ensure security work is prioritised alongside features.

- Operations and incident responders own monitoring, patching, and response, and feed what they learn back into requirements.

- Management provides time and authority. If delivery pressure consistently overrides gates, the gates are decorative. Leadership sets the expectation that a gate failure is a normal signal to fix, not a failure of the person who found the problem.

The pattern to avoid is a single "security owner" who is accountable for everything and able to do nothing. Security is a property of the whole pipeline, and each role should be able to answer what it contributes.

## Evidence and assurance

A lifecycle claim is only as good as its evidence. Assurance means producing artefacts that let someone else verify what happened, whether that person is a reviewer, an auditor, or a future maintainer.

Useful artefacts at each phase include:

- Requirements: a requirements table with identifiers, owners, and acceptance criteria, as described in [[Security-Requirements]].
- Design: an architecture review record and a threat model with ranked threats and planned controls. See [[Threat-Modeling-for-Applications]].
- Implementation: code-review records, static-analysis reports, and a suppression log with justifications.
- Testing: dynamic and interaction-test reports, manual test results that reference the OWASP WSTG, and the regression tests that prove fixes.
- Release: a deployment checklist, a software bill of materials, and evidence that secrets were checked. See [[Software-Bill-of-Materials]] and [[Secrets-Detection]].
- Operations: patch records, monitoring alerts, incident reports, and the date the threat model was last reviewed.

These artefacts serve three purposes. They make a gate auditable, so a decision can be reconstructed later. They speed up incident response, because the team can quickly see what was built and what was known at the time. And they support compliance, where an organisation must demonstrate that it followed its own process.

A worked gate example shows how this fits together. Suppose the release gate is "no unresolved high-severity findings." At the implementation gate, the SAST report lists two high findings. Triage shows one is a real injection flaw and one is a false positive in test code. The real flaw is fixed and covered by a regression test. The false positive is suppressed with a short reason and an expiry date, not deleted. The gate record now shows the original report, the fix, the test result, and the justified suppression. A reviewer can see the whole decision in one place. Contrast this with a verbal assurance that "the scan is clean," which cannot be checked and hides the reasoning.

This emphasis on evidence is why the secure SDLC maps so neatly to the NIST Secure Software Development Framework, which explicitly calls for organisations to define practices, generate evidence, and verify that the practices are performed. A tool that produces a report nobody keeps does not contribute to assurance.

## Common mistakes and limitations

- Adding a tool without changing the process. A scanner in a pipeline that nobody acts on changes nothing.
- Treating compliance as security. Passing a checklist does not prove the software is safe.
- Over-gating early teams. Too many mandatory artefacts before the team has maturity produces box-ticking. Start with a few high-value gates and grow them.
- Ignoring the supply chain. Your own code may be perfect while a dependency carries a known critical flaw. See [[Software-Composition-Analysis]].
- Forgetting maintenance. A secure release with no patching plan decays into an insecure one.

The SSDLC also has real limits. It reduces risk but cannot eliminate it; new attack techniques and unknown flaws (zero-days) will always exist. Its value is that it makes the known, preventable classes of failure rare and makes the remaining response fast and orderly.

## Summary

The secure SDLC is the ordinary development lifecycle with security woven into each phase and explicit gates between them. Planning adds security requirements and abuse cases; design adds architecture review and threat modeling; implementation adds secure coding, review, and SAST; testing adds DAST, IAST, and SCA; release adds hardening and secret checks; maintenance adds monitoring and patching. Compared with a traditional SDLC, the changes are timing (earlier), ownership (shared), and decision criteria (safe as well as functional). Done well, it is a set of feedback loops that make insecure work visible while it is still cheap to fix.

## References

- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — National Institute of Standards and Technology, February 2022. Accessed 2026-11-23.
- [OWASP Software Assurance Maturity Model (SAMM)](https://owaspsamm.org/) — OWASP, current. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Secure Coding Practices Quick Reference Guide](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/) — OWASP, 2010. Accessed 2026-11-23.
- [OWASP Top 10:2021](https://owasp.org/www-project-top-ten/) — OWASP, 2021. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
