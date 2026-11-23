---
title: Secure Design
aliases:
  - Security Architecture
  - Secure Design Principles
tags:
  - system-security
  - application-security
  - design
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Design

> [!info]+ Key idea
>
> Secure design is the practice of shaping a system so that it is hard to misuse even when individual components have flaws. It works at the level of components, trust boundaries, and data flows, applying principles such as least privilege and fail-safe defaults before any code is written, because structural mistakes cannot be patched away later.

## Why design determines security

A design is the set of decisions about what the parts of a system are, how they communicate, and what each is allowed to do. Those decisions constrain everything that follows. If the design says "the web tier connects to the database with the database administrator account," then every line of code in the web tier inherits excessive power. No amount of careful coding in that component removes the excessive privilege, because the privilege was granted by the design.

This is why design review is one of the highest-value security activities. It catches whole classes of problems at the point where they are cheapest to fix. A structural change such as introducing a separate service account or moving a secret out of a shared configuration file is a paragraph in a design document and a small change in deployment. The same change after release is a migration project.

The relationship to other phases is direct. Design turns the requirements from [[Security-Requirements]] into a structure; that structure becomes the input to [[Threat-Modeling-for-Applications]]; and the resulting controls are implemented in [[Secure-Coding]]. The principles themselves come from [[Security-Principles]] in Module 1 and are applied here rather than redefined.

> [!note+] Scope note
>
> This note covers application-level design. The OS-level protections that enforce process isolation and memory safety belong to `06-Operating-System-Security/`; network segmentation and perimeter design belong to `03-Network-Security/`. Those domains are empty for now, so they are named as paths rather than links.

## Core design principles

The following principles are the working vocabulary of secure design. Each is a rule for making structural decisions.

### Least privilege

Every component, process, and user should have only the permissions it needs to do its job, and no more. In an application this means separate database accounts for different services, a file-writing process that can write only to its own directory, and an API token scoped to the minimum set of operations. Least privilege limits the blast radius of a compromise: if an attacker takes over a component, they inherit only that component's small set of rights. See [[Principle-of-Least-Privilege]].

### Fail-safe defaults

The default state should be secure. Access is denied unless explicitly granted, features are off unless explicitly enabled, and errors leave the system in a safe condition rather than an open one. A classic failure is a configuration object where an omitted permission defaults to "allow"; one missing line in configuration then exposes everything. Fail-safe defaults are formalised in [[Fail-Safe-Defaults]].

### Complete mediation

Every access to every protected resource must be checked every time, not just at the entry point. A common mistake is to check authorisation in the user interface (hiding a button) but not in the API that the button calls. An attacker simply calls the API directly. Complete mediation also means re-checking after state changes: a user whose role was revoked should lose access on the next request, not at the next login. See [[Complete-Mediation]].

### Defense in depth

Layer controls so that failure of one does not mean total compromise. An upload feature might validate content type, store files outside the web root, serve them from a cookieless domain, and set a restrictive content-security policy. Each layer addresses a different failure. See [[Defense-in-Depth]].

### Economy of mechanism and keeping it simple

Simple designs are easier to review and have fewer places for mistakes to hide. A single, well-understood authentication path is safer than three variants with subtle differences. Complexity is a security cost, not just a maintenance cost.

### Separation of duties

Sensitive operations should require more than one party or more than one condition. Deploying to production might require a second approver; transferring a large sum might require a second confirmation. This limits both malicious insiders and accidental errors. See [[Separation-of-Duties]].

### Open design

Security should not depend on secrecy of the design. Encryption algorithms are public; keys are secret. A design that is only secure because nobody understands it will fail when it is understood. This is why security by obscurity is not a control.

### Least common mechanism

Avoid sharing state or components between different users more than necessary. Shared caches, shared temporary directories, and shared process accounts can leak one user's data to another. Design so that user-specific state is isolated.

## Trust boundaries in design

A trust boundary is a point where data crosses between areas with different levels of trust. It is the single most useful concept in application design because it tells you where to put controls.

Common boundaries in a web application:

- Browser to application: the internet is untrusted; every request parameter, header, and cookie must be treated as hostile.
- Application to database: the database is a different trust zone; queries must be parameterised and the application's database account must be limited.
- Application to third-party API: external responses can be malformed or malicious; parse defensively and validate schemas.
- One user's data to another user's view: sharing features cross a boundary between users, requiring authorisation and output encoding.
- Build pipeline to production: artifacts cross from a development zone into a runtime zone, requiring integrity checks and secret injection.

The design should make boundaries explicit, ideally on a data flow diagram (discussed in [[Threat-Modeling-for-Applications]]). At each boundary the design should state what validation, authorisation, and encoding occur. A boundary with no control is a gap that the threat model will find.

```mermaid
flowchart LR
    U["Untrusted Browser"] -->|"HTTPS request: parameters, cookies, headers"| TB1{{"Trust boundary 1"}}
    TB1 --> APP["Application Tier"]
    APP -->|"parameterised query, limited DB account"| TB2{{"Trust boundary 2"}}
    TB2 --> DB["Database"]
    APP -->|"validated request, scoped token"| TB3{{"Trust boundary 3"}}
    TB3 --> EXT["Third-Party API"]
    APP -->|"authorised, encoded response"| U
```

In this diagram, double-braced nodes are trust boundaries. The labels on the arrows describe the control that should be applied as data crosses. If a design review finds an arrow with no control label, that is a finding. The browser boundary needs input validation and output encoding, the database boundary needs parameterised queries and least privilege, and the external API boundary needs response validation and scoped credentials.

## Architecture review

An architecture review is a structured examination of the design against security criteria. It is not a vague discussion; it produces a record of findings and decisions.

A practical review follows these steps.

1. Gather the artefacts: component diagram, data flow diagram, list of technologies and versions, authentication and authorisation model, and deployment topology.

2. Walk each trust boundary and ask what validation, authorisation, and encoding occur. Record any boundary without a control.

3. Walk each privileged operation and ask which identity performs it and how that identity is authenticated and authorised. Look for shared accounts and overly broad roles.

4. Walk each data store and ask what would happen if it were read or modified by an attacker. Check for encryption at rest and integrity protection where appropriate.

5. Look for failure paths. What happens if the database is unavailable, the third-party API times out, or the cache is poisoned? Fail-safe behaviour should be explicit.

6. Review technology choices. Are frameworks current and maintained? Does the chosen template engine autoescape? Does the ORM parameterise by default?

7. Produce findings with severity, owner, and decision (fix, accept with justification, or defer with date). Feed high-risk items into the threat model and requirements.

The output should be short and actionable. A twenty-page architecture document with no findings is less useful than a one-page list of five specific risks with decisions.

## Measuring and reducing attack surface

Attack surface is the total set of points where an attacker can interact with or enter a system. In design, the goal is to minimise it before implementation locks it in. See [[Attack-Surface]] for the general concept.

For an application, attack surface includes:

- Every network endpoint and HTTP method, including forgotten debug and administrative routes.
- Every input field, header, cookie, file upload, and message queue consumer.
- Every dependency and service the application trusts, including logging and monitoring agents.
- Every installed feature flag and legacy compatibility mode.

Design-time reduction tactics include:

- Remove features that are not needed. Code that ships but is never used is still reachable by an attacker.
- Disable debug and diagnostic endpoints in production by default, and make enabling them require an explicit, audited action.
- Restrict each endpoint to the methods and content types it actually uses.
- Choose frameworks whose safe behaviour is the default, rather than relying on developers to remember a control each time.
- Separate administrative interfaces onto a distinct, access-controlled path or network.

A useful metric is the count of externally reachable endpoints over time. If it grows without review, attack surface is drifting upward.

## Design anti-patterns

Anti-patterns are common structures that look reasonable but create predictable weaknesses. Recognising them speeds up reviews.

| Anti-pattern | What it looks like | Why it is dangerous | Better approach |
|---|---|---|---|
| Trusting the client | Prices, roles, or ownership taken from a hidden form field or request body | Attacker edits the value directly | Derive from server-side authenticated state |
| Security through obscurity | Secret URL or hidden endpoint treated as access control | URLs leak via logs, history, and referrers | Real authorisation check on every request |
| Shared service account | All services use one database user or API key | One compromise grants access everywhere | Separate, least-privilege identities |
| Check once at login | Authorisation decided at sign-in and cached forever | Role changes and ownership changes not enforced | Complete mediation on every request |
| Monolithic trust zone | No boundaries inside the application | Any flaw reaches all data | Segment into components with explicit boundaries |
| Fail-open defaults | Missing config means access allowed | A single omission exposes the system | Deny by default, require explicit allow |
| String-built queries and markup | SQL or HTML assembled by concatenation | Injection and XSS by construction | Parameterised queries and context-aware templates |
| Secrets in code or config | API keys committed with source | Every developer and every backup holds the secret | External secret store and rotation |

> [!warning]+ The most expensive anti-pattern
>
> Trusting the client is the one that most often survives into production. If a value affects a security decision, the server must derive or verify it. A hidden field is not hidden from someone who controls their own browser.

## Security patterns that help

The positive counterparts are worth naming.

- A single enforcement point for authorisation, such as a policy layer that every request passes through, reduces the chance of a forgotten check.
- Parameterised data access, typically through an ORM or prepared statements, removes SQL injection by construction.
- Context-aware output encoding in templates removes most XSS by construction.
- An API gateway that terminates authentication and applies rate limits gives one place to enforce cross-cutting controls, while the application still performs its own object-level authorisation.
- Immutable, versioned deployment artifacts with an SBOM make it possible to know exactly what is running and to roll back safely.

Patterns are not magic. They must be applied consistently and their limits understood. An API gateway that authenticates a request still cannot know whether that user may read a particular invoice; that decision stays in the application.

## Worked example: redesigning a sharing feature

Suppose the requirement is "users can share a note by link." A weak design generates a short sequential integer ID and checks only that the caller has a valid session. The abuse case is obvious: any logged-in user can change the integer and read other users' notes, an IDOR flaw.

A secure design changes several structural decisions:

- Use a random, high-entropy token rather than a sequential ID, so values cannot be enumerated.
- Store the token with an owner, an expiry, and a scope (view or edit).
- On every request, look up the token and check its expiry and scope before returning data.
- Record access in an append-only audit log.
- Provide a revocation operation that invalidates the token immediately.
- Apply rate limiting to token guessing.

Notice that most of these are design decisions, not lines of defensive code. They are then expressed as requirements, verified by a threat model, implemented, and tested. This is the SSDLC in miniature.

## Common mistakes and limitations

- Designing for the happy path only. Security is mostly about the paths users were not supposed to take.
- Assuming a framework makes the application secure. Frameworks reduce certain bug classes but misconfiguration and logic flaws remain.
- Treating the diagram as the design. The diagram is a communication tool; the real design includes the decisions about defaults, privileges, and failure behaviour.
- Over-engineering. Adding layers that nobody understands can create new gaps. Prefer a few strong, well-understood boundaries.
- Never revisiting the design. A system that changes features without a design refresh accumulates unexamined boundaries.

Secure design cannot eliminate implementation bugs, and it cannot predict every novel attack. Its value is that it removes the structural weaknesses that make bugs catastrophic and gives the threat model something concrete to analyse.

## Summary

Secure design shapes components, privileges, and boundaries so that misuse is difficult by construction. The core principles are least privilege, fail-safe defaults, complete mediation, defence in depth, simplicity, separation of duties, and open design. Trust boundaries mark where validation, authorisation, and encoding must occur and should be explicit on a data flow diagram. Architecture review walks boundaries, privileged operations, data stores, and failure paths to produce actionable findings. Attack surface is reduced by removing unused capability. Recognising anti-patterns such as trusting the client, shared accounts, and fail-open defaults lets reviewers find predictable weaknesses quickly.

## References

- [OWASP Secure Design Principles (Cheat Sheet Series)](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Design_Principles_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Top 10:2021 — A04:2021 Insecure Design](https://owasp.org/Top10/A04_2021-Insecure_Design/) — OWASP, 2021. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
- [Saltzer and Schroeder, The Protection of Information in Computer Systems](https://www.cs.virginia.edu/~evans/cs551/saltzer/) — J. H. Saltzer and M. D. Schroeder, Communications of the ACM, 1975. Accessed 2026-11-23.
