---
title: Secure Software Development PCI
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - secure-development
  - sdlc
  - code-review
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-218 (SSDFF)
  - OWASP ASVS and Cheat Sheet Series
---

# Secure Software Development PCI

> [!info]+ Key idea
>
> PCI DSS expects security to be built into software, not added after deployment. Secure development covers training, threat modeling, code review, testing, change control, and protection of production applications that handle cardholder data.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording and applicability.

## Introduction

Application vulnerabilities are among the most common paths to card data. A flaw in a payment application can expose primary account numbers even when the network is perfectly segmented and encryption is correctly configured. PCI DSS addresses this with requirements that cover how software is developed, tested, changed, and protected in production.

This note describes a secure software development life cycle (SDLC) in a payment context. It covers people, processes, tooling, and evidence. It connects to [[26-Vulnerability-Management-PCI]] for post-deployment findings and to [[23-Data-Flow-Diagrams]] for design-time data mapping. Detailed web vulnerability material belongs in the OWASP domain; this note explains how those practices fit payment compliance.

## Historical background

Early software security work treated applications as a black box tested at the end. Penetration tests found problems late, when fixes were expensive. The industry learned to move security earlier: into requirements, design, coding, and build. Standards such as NIST SP 800-218 describe a secure software development framework with practices organized around preparing the organization, protecting the software, producing well-secured software, and responding to vulnerabilities.

PCI DSS adopted this direction. Rather than only requiring that applications be free of known vulnerabilities at assessment time, the standard expects a development process that produces secure software and a production environment that protects it. Version 4.0 made these expectations more explicit, including stronger treatment of public-facing web applications and custom software.

## Core concepts

- SDLC. The stages of software work: requirements, design, implementation, testing, deployment, and maintenance.
- Secure SDLC. An SDLC with security activities at each stage.
- Threat modeling. A structured review of design for possible attacks.
- Static application security testing (SAST). Analysis of source code for patterns that indicate vulnerabilities.
- Dynamic application security testing (DAST). Testing a running application for vulnerabilities.
- Software composition analysis. Checking third-party dependencies for known vulnerabilities.
- Code review. Human examination of a change before it is merged.
- Web application firewall (WAF). A security control that filters HTTP traffic to and from a web application.
- Change control. The formal process for approving and deploying modifications.
- Separation of duties. Ensuring no single person can develop, approve, and deploy a change alone.

> [!important]+ Tools do not replace judgement
>
> Automated scanners find patterns, not intent. A secure design decision may look like a vulnerability to a tool, and a serious logic flaw may be invisible to it. Human review remains essential.

## Security activities by SDLC stage

A secure SDLC attaches a specific activity to each stage. This makes security a property of the process rather than a final gate.

1. Requirements. Identify which payment data the software will touch, which regulations apply, and what the trust boundaries are. Write security acceptance criteria alongside functional criteria.
2. Design. Produce a data flow diagram and a threat model. Identify where primary account numbers appear and where sensitive authentication data must be rejected. Choose cryptographic controls.
3. Implementation. Follow secure coding standards. Use approved libraries. Never hardcode credentials or keys. Validate input and encode output.
4. Verification. Run static analysis, dependency scanning, and dynamic testing. Perform peer code review. Test with synthetic payment data.
5. Deployment. Deploy through change control with approval, rollback plan, and post-deployment verification.
6. Maintenance. Monitor for new vulnerabilities, apply patches, and retire obsolete components.

## Secure coding fundamentals

Payment applications handle untrusted input from browsers, terminals, and partners. Several rules apply consistently.

- Validate input at trust boundaries. Accept only values that match an expected type, length, and format. Reject everything else.
- Use parameterized queries for database access. String concatenation in structured query language leads to injection.
- Encode output for its destination. Data written to HTML, a shell command, or a log needs different encoding.
- Enforce authorization on every request. Never rely on the client to hide an administrative function.
- Protect session identifiers. Generate them with a secure random source, transmit them over TLS, and expire them.
- Never store sensitive authentication data. Reject track data, verification codes, and PINs at the boundary.
- Fail safely. An error should not reveal stack traces, configuration, or card data.
- Keep secrets out of code. Load credentials and keys from a managed secret store.

> [!warning]+ Synthetic data in testing
>
> Use only synthetic payment values from test card sets or generated fixtures. Never copy production cardholder data into a development or test environment. Doing so expands scope and creates a real exposure.

## Roles, training, and organization

A secure development program needs people who understand both payment risk and software craft. Training is the foundation. Developers should receive secure coding training when they join and refresh it at least annually. The training should cover the vulnerabilities most relevant to payment applications: injection, broken access control, cryptographic failures, security misconfiguration, and logging failures. OWASP Top 10 2025 provides a current taxonomy; note that SSRF is inside A01 and is not a standalone category.

Training alone does not change behaviour. Pair it with standards and tooling. Publish a secure coding standard that gives concrete rules for the languages used in the organization, with examples of safe and unsafe patterns. Add those rules to code review checklists and to automated analysis configuration. When a rule is violated, explain the reason rather than only reporting a failure.

Assign a security champion in each development team. The champion is not a full-time security engineer but a developer with extra training who can answer questions, review threat models, and escalate issues. This distributes security knowledge without creating a bottleneck. The central security team sets standards, operates tools, and handles complex reviews.

Maintain a role matrix that states who is responsible for requirements, design, coding, review, testing, deployment, and incident response. Where one person fills multiple roles, record the compensating control. The matrix becomes evidence that separation of duties was considered rather than ignored.

## Secure design patterns in detail

Several design patterns recur in payment systems. Understanding them helps teams choose deliberately.

- Centralized payment service. All card data handling is isolated in one service with a narrow interface. Other services request a token and never see a primary account number. This pattern concentrates controls and shrinks scope. It requires a reliable service boundary and careful authorization.
- Gateway delegation. The application redirects the cardholder to a provider's hosted page and receives only a result. The merchant avoids storing card data. The integration code remains security-impacting because it controls the redirect and can be tampered with.
- Tokenization at intake. Card data is tokenized at the point of entry, often at the terminal or in the browser. Downstream systems never hold the full number. This pattern needs strong protection at the intake point and careful handling of the token service credentials.
- Direct processing. The application receives, stores, and transmits the full primary account number. This pattern gives maximum control and maximum obligation. It requires encryption at rest, key management, masking, strict access control, and extensive logging.

Choose the pattern that minimizes the amount of card data the organization handles. Every additional system that can see a full primary account number becomes part of the cardholder data environment and demands controls. A design review that asks "why does this component need the full number?" often removes an entire class of work.

Threat modeling asks what could go wrong before code is written. Begin with the data flow diagram from [[23-Data-Flow-Diagrams]]. For each flow and store, apply a structured set of questions: can an actor spoof an identity, tamper with data, repudiate an action, read data without authorization, deny service, or gain privileges?

A payment-specific checklist adds questions. Can a user see another user's order? Can a declined transaction be replayed as an approval? Can a refund be triggered without authorization? Can a verification code be captured in a log? Can an administrator export the full primary account number? Each question maps to a design control and later to a test case.

Record findings in a register with an owner, mitigation, and status. Review the register when the design changes. A threat model that is created once and never revisited loses value quickly.

## Testing strategy

A layered testing strategy finds different classes of defects at different costs.

```mermaid
flowchart TD
    A["Developer local checks"] --> B["Static analysis in build"]
    B --> C["Dependency scanning"]
    C --> D["Peer code review"]
    D --> E["Automated integration tests"]
    E --> F["Dynamic application testing"]
    F --> G["Manual security test in staging"]
    G --> H["Change approval"]
    H --> I["Production deployment"]
    I --> J["Post-deployment monitoring"]
```

The diagram shows a pipeline where each step catches issues earlier and cheaper than the next. Static analysis finds coding patterns. Dependency scanning finds vulnerable libraries. Peer review finds logic and authorization flaws. Dynamic testing finds runtime behaviour. Manual testing finds business logic issues that tools miss. Monitoring catches what escaped.

Each stage produces evidence. Build logs show that scanning ran. Review records show who approved. Test reports show results. These artifacts support assessment.

## Build pipeline implementation

A build pipeline turns policy into an automatic gate. A typical pipeline for a payment application runs several stages in order.

1. Checkout. The pipeline fetches source from a controlled repository with branch protection enabled.
2. Dependency resolution. The build reads a lock file with pinned versions and produces a bill of materials.
3. Static analysis. The scanner examines source for known dangerous patterns and fails on high-severity findings.
4. Dependency scanning. The tool compares resolved versions to advisory databases and fails on known vulnerable versions.
5. Unit and integration tests. Tests use synthetic payment fixtures and cover checkout, decline, retry, and refund paths.
6. Packaging. The pipeline produces an immutable artifact with a version and a hash.
7. Deployment. The artifact is promoted through environments using the same hash, so what was tested is what runs.
8. Verification. A smoke test confirms the deployed service responds correctly.

Every stage writes a log and a result record. The records are retained and linked to the change request. An assessor can then follow one deployment from commit to production and see each gate.

Pipeline integrity matters. Restrict who can change pipeline configuration. Sign artifacts and verify signatures at deployment. If an attacker can alter the pipeline, every other control is undermined.

> [!important]+ Never promote untested artifacts
>
> Rebuilding an application separately in production creates a different artifact with different contents. Promote the tested artifact by hash. This is a simple rule that prevents an entire class of deployment incidents.

## Worked example: fixing an authorization flaw

A fictional merchant discovers during review that an order lookup endpoint accepts an order identifier and returns details without checking which customer owns the order. The flaw allows one customer to view another customer's data, which may include a masked primary account number and shipping address.

The team follows its process. They record the finding in the issue register with an owner and severity. They write a failing test that requests another customer's order and expects a denial. They change the handler to derive the owner from the authenticated session and compare it to the order owner before returning data. They run static analysis and the full test suite. A security champion reviews the change. The pipeline produces an artifact that is deployed through change control. The test now passes, and a dynamic scan confirms the endpoint rejects cross-customer requests.

The team then asks why the flaw appeared. The original design did not include an authorization requirement for that endpoint. They update the threat model and add an authorization checklist item to the review template. Other endpoints are audited for the same pattern. This final step turns one fix into a class fix, which is the mark of a mature program.

## Public-facing application protection

Applications exposed to the internet receive hostile traffic continuously. PCI DSS expects specific protection for public-facing web applications. Two approaches appear in practice.

- A web application firewall that inspects requests and blocks common attacks. It must be maintained with current rules and tuned to reduce false positives. A WAF is a compensating layer, not a substitute for secure code.
- Regular reviews of application code and design by qualified people. This is the alternative for organizations that do not deploy a WAF.

Many mature teams use both. The WAF buys time during an active exploit; the code review removes the root cause. Track WAF alerts as part of the logging program from [[25-Logging-and-Monitoring-PCI]], and ensure the WAF itself does not log card data.

## Change control and separation of duties

Production changes are a major risk point. A developer with direct production access can bypass review and deploy untested code. PCI DSS expects formal change control with authorization, testing, and documentation.

Define roles clearly. Developers write code. Reviewers approve changes. A deployment pipeline applies approved artifacts. In small teams one person may hold multiple roles, but then a compensating control is needed: for example, a second person reviews the deployment log. Record the roles and the exception where they overlap.

Emergency changes need an expedited path with the same evidence. An emergency fix deployed without a record becomes an unreviewed change and an assessment finding. Require a follow-up review within a defined window.

## A practical dependency check

The following Python snippet reads a synthetic manifest and lists components without a recorded version. Missing versions are a common source of untracked risk. It is illustrative and NOT_TESTED.

```python
import json
from pathlib import Path

# Synthetic dependency manifest checker.
MANIFEST = Path("synthetic_components.json")

data = json.loads(MANIFEST.read_text(encoding="utf-8"))
for component in data.get("components", []):
    if not component.get("version"):
        print(f"MISSING_VERSION {component.get('name', 'unknown')}")
```

Purpose: find components that cannot be matched to advisories because their version is absent. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: JSON with a `components` array of objects containing `name` and `version`. Execution: `python check_manifest.py` with the JSON file present. Expected output: a `MISSING_VERSION` line per incomplete component, or no output. Error handling: malformed JSON raises `JSONDecodeError`; add explicit handling in production. Security considerations: manifests describe the software stack and should be access-controlled. Limitations: the script checks completeness only, not whether versions are vulnerable. Testing method: create a manifest with one complete and one incomplete component and confirm one alert.

## Failure modes and audit perspective

- Security training that is never refreshed.
- Threat models that do not match the deployed design.
- Scanners configured to fail the build but disabled under deadline pressure.
- Peer reviews that approve without reading.
- Test environments containing production card data.
- Direct developer access to production databases.
- WAF rules that are never tuned and generate noise.
- Emergency changes with no follow-up record.

Assessors examine policies, training records, code review evidence, scan reports, change records, and deployment logs. They may interview developers to confirm the process is understood. They may sample a recent change and trace it from request to deployment.

## Trade-offs

Stronger process slows delivery. The answer is automation: put scanning and checks in the build pipeline so the secure path is the easy path. Make the secure way the default rather than an extra step. Where a process genuinely cannot apply, document a compensating control with an owner and expiry.

## Common mistakes

- Treating a single pre-release scan as a secure development program.
- Skipping threat modeling for small changes.
- Storing secrets in source control.
- Using production card data in tests.
- Allowing developers to deploy directly.
- Ignoring third-party components.
- Letting WAF alerts go unreviewed.

## Verification and evidence for assessors

An assessor will look for proof that the development process is operating. Prepare a small evidence pack for each assessment cycle.

- Training records showing dates, attendees, and topics.
- The secure coding standard and its version history.
- A sample threat model with findings and mitigations.
- Build logs showing that static analysis and dependency scanning ran.
- Code review records showing reviewers and outcomes.
- Test reports covering both functional and security tests.
- Change records for a sample of production deployments.
- WAF rule configuration and alert review records where a WAF is used.

Explain the evidence in plain language. State what the control does, who operates it, and how a failure is detected. Avoid quoting the standard. An assessor who can trace a real change through the pipeline will trust the program more than one who receives a pile of unlabelled screenshots.

## Maintenance and retirement

Software does not stop needing security when it ships. Supported versions age out, libraries accumulate advisories, and business changes introduce new data paths. Assign an owner to every application and a review date. At each review, confirm that dependencies are still supported, that access lists are current, and that the threat model matches the deployed design.

Retirement needs its own procedure. When a payment application is decommissioned, revoke its credentials, remove its network rules, archive its records according to retention policy, and securely delete any card data it held. Update the data flow diagram and the asset inventory in the same change. A retired system that is still reachable is a common finding during assessments.

## Measuring the program

Track a few indicators that show whether secure development is working. Count findings discovered in production versus before release; a falling production share suggests earlier detection. Track the percentage of builds that pass security gates without manual override. Track the age of open security issues and the time from discovery to fix. Track training completion.

Interpret metrics carefully. A rise in reported findings can mean better detection rather than worse code. A falling override rate can mean either better code or disabled gates. Pair metrics with periodic sampling of changes to confirm the process is real.

## Secure configuration of development tools

The development environment is part of the trust chain. A compromised build server can insert malicious code into a signed artifact. Protect the source repository with multi-factor authentication and branch protection. Restrict who can change pipeline definitions. Store build secrets in a managed secret store and rotate them.

Developer workstations need the same discipline: full disk encryption, endpoint protection, screen locking, and patching. They often contain credentials and source code that reveal the payment architecture. Include them in the asset inventory where they can affect production controls.

## Policy and standards hierarchy

Maintain a small hierarchy of documents. The information security policy states the commitment. The secure development standard gives mandatory rules. Procedures describe how to perform threat modeling, code review, and testing. Templates capture results consistently. Keeping these documents separate makes updates easier and gives an assessor a clear structure.

## Glossary for secure development

A requirement states what the software must do. A control is a specific safeguard. A threat model is a design review for possible attacks. A static check reads source code. A dynamic check exercises a running application. A dependency scan checks third-party libraries. A code review is a human examination of a change. An artifact is the packaged output of a build. A pipeline is the automated path from source to artifact. Keep these terms consistent so that a review record is understandable years later.

## Review questions with model answers

Why move security into requirements? Because a control added after deployment is expensive and often incomplete. Stating security needs early lets the design account for them.

Why is threat modeling useful? It asks what could go wrong before code exists. Findings become test cases and design controls.

Why can static analysis miss serious flaws? It recognizes patterns, not intent. A business logic flaw may look like correct code.

## Summary

Build security into each SDLC stage: requirements, design, implementation, verification, deployment, and maintenance. Use threat modeling, secure coding, automated testing, code review, change control, and production protection. Keep synthetic test data and preserve evidence for every gate.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-218, Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) — OWASP Foundation. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
