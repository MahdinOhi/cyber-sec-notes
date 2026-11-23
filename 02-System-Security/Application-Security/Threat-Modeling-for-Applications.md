---
title: Threat Modeling for Applications
aliases:
  - App Threat Modeling
  - STRIDE per Component
tags:
  - system-security
  - application-security
  - threat-modeling
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Threat Modeling for Applications

> [!info]+ Key idea
>
> Application threat modeling is the structured practice of asking, before an application is built, what an attacker could do to each of its components and data flows. It applies the general threat-model vocabulary from Module 1 to software using STRIDE per component, data flow diagrams, abuse cases, and risk ranking, so that controls are chosen because of identified threats rather than habit.

> [!note]+ Read the foundation first
>
> This note assumes the general concepts of asset, adversary, attack surface, trust boundary, threat, vulnerability, risk, and the purpose of threat modeling are already familiar from [[Threat-Modeling-Fundamentals]], [[Threat-Vulnerability-Risk-and-Exploit]], and [[Security-Boundaries-and-Trust-Boundaries]] in Module 1. This note does not repeat that theory. It focuses on the application-specific method and a worked example.

## How application threat modeling differs from the general case

The general method answers four questions: what are we building, what can go wrong, what are we going to do about it, and did we do a good job. For a system-wide exercise the "what" might be a data centre or a network. For an application the "what" is a set of software components, the data they hold, and the paths data takes between them.

Three things change when the target is software.

- The components are code-level: a web handler, an authentication service, a database access layer, a message consumer, a third-party SDK. Each has its own privileges and its own failure modes.

- The data flows are requests, calls, and messages, and they cross boundaries that are defined in code and configuration. A trust boundary appears wherever data moves from one trust zone to another, as described in [[Secure-Design]].

- The outputs are concrete: a list of threats mapped to requirements, tests, and code changes. A threat model that does not change anything is a documentation exercise.

The process is most valuable when done at design time, as part of [[Secure-Software-Development-Lifecycle]], and then refreshed when the design changes.

## Step 1: Decompose the application

You cannot model what you have not described. Decomposition produces a picture of the system at the right level of detail: enough to see boundaries, not so much that the diagram is unreadable.

A practical decomposition identifies:

- External entities: users, administrators, other systems, and third-party services that interact with the application.
- Processes: components that transform or act on data, such as a request handler, an authentication service, or a background worker.
- Data stores: databases, caches, file stores, queues, and logs.
- Data flows: the paths along which data moves between the above.
- Trust boundaries: the points where a flow crosses from one trust level to another.

Keep the scope explicit. State which components are in scope, which are out, and what assumptions you are making (for example, "TLS terminates at the reverse proxy" or "the database is in the same virtual network"). Assumptions that are wrong are a common source of missed threats.

## Step 2: Draw a data flow diagram

A data flow diagram (DFD) is a map showing components as nodes and data movements as labelled arrows. In threat modeling, DFDs are deliberately simple; their job is to expose boundaries, not to document every function call.

```mermaid
flowchart TD
    U["External User"] -->|"1: login credentials, HTTPS"| TB1{{"Internet boundary"}}
    ADMIN["Administrator"] -->|"2: admin actions, HTTPS + MFA"| TB1
    TB1 --> WEB["Web Application"]
    WEB -->|"3: verify credentials"| TB2{{"App-to-service boundary"}}
    TB2 --> AUTH["Auth Service"]
    AUTH -->|"4: read/write user records"| TB3{{"Service-to-DB boundary"}}
    TB3 --> DB[("User Database")]
    WEB -->|"5: note read/write queries"| TB3
    WEB -->|"6: render HTML response"| TB1
    WEB -->|"7: signed webhook"| TB4{{"External service boundary"}}
    TB4 --> PAY["Payment Provider API"]
    WEB -->|"8: append-only events"| LOG[("Audit Log Store")]
```

Read the diagram flow by flow. Flow 1 carries credentials across the internet boundary, so it needs transport encryption, input validation, and a generic error response. Flow 2 carries administrator actions, so it needs strong authentication and a privileged-role check. Flow 3 crosses into the auth service and needs an internal authentication mechanism and parameterised data access. Flow 5 is where a note ownership bug would live, because the web application asks the database for records. Flow 7 crosses to an external provider and needs a scoped credential and signature verification. Flow 8 writes audit events and must be append-only from the application's perspective.

Each numbered flow is a place to ask the STRIDE questions. The double-braced nodes are trust boundaries, and they are where controls are concentrated. A boundary with no control attached is a review finding.

> [!tip]+ DFD notation in this vault
>
> Square brackets are processes or external entities, double braces are trust boundaries, and cylinders are data stores. This is a convention for readability, not a formal standard. What matters is that boundaries are visible and flows are labelled.

## Step 3: Apply STRIDE per component and per flow

STRIDE is a mnemonic for six threat categories: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege. The general meaning of each category is covered in Module 1; here the question is how each appears in software.

| Category | Question to ask of an application component | Typical application flaw | Usual control |
|---|---|---|---|
| Spoofing | Can an attacker pretend to be another user or service? | Stolen session, weak token, no mutual authentication between services | Strong auth, MFA, signed tokens, secure cookie flags |
| Tampering | Can data be changed in transit or at rest without detection? | Modified request parameter, editable hidden field, unsigned webhook | Parameterised queries, integrity checks, authorisation on writes |
| Repudiation | Can a user deny an action because there is no evidence? | Missing or mutable audit log | Append-only logging with actor, time, and source |
| Information disclosure | Can data leak to unauthorised parties? | IDOR, verbose errors, exposed debug endpoint | Object-level authorisation, generic errors, attack-surface reduction |
| Denial of service | Can an attacker exhaust a resource? | Unbounded upload, expensive query, no rate limit | Rate limits, size limits, timeouts, resource quotas |
| Elevation of privilege | Can a user gain rights they should not have? | Vertical escalation via role parameter, mass assignment | Deny by default, server-derived role, complete mediation |

Applying STRIDE per component means taking each node and flow in the DFD and walking the six questions. It is systematic, which is the point: it prevents the common failure of only thinking about the threats that feel exciting.

Worked for the note application in the diagram:

- Web application, spoofing: a session cookie without `HttpOnly` or `Secure` could be stolen via script or over an insecure channel. Control: set both flags and enforce HTTPS.
- Flow 5, information disclosure: a note ID from the request with no owner check lets a user read another user's note. Control: filter by owner server-side, return not-found for unauthorised IDs.
- Flow 8, repudiation: if the application can overwrite audit records, an administrator could hide actions. Control: write to an append-only store with separate credentials.
- Flow 7, tampering: a forged webhook could trigger a payment state change. Control: verify a signature and check the source.
- Flow 1, denial of service: unlimited login attempts allow credential stuffing and resource use. Control: rate limiting and account lockout with care.
- Auth service, elevation of privilege: if a role comes from the request body, a user can set it to administrator. Control: derive roles from server-side storage, never from client input.

## Step 4: Write abuse cases

An abuse case turns a threat into a story with an attacker goal and steps. It is the narrative form that helps developers and testers understand the threat. The general technique is introduced in [[Security-Requirements]].

Example abuse case derived from flow 5:

Title: Read another user's note by changing an identifier.
Actor: An authenticated, ordinary user.
Precondition: The attacker has a valid session for their own account.
Steps:
1. The attacker creates a note and observes the resulting URL, such as `/notes/1042`.
2. The attacker changes the number to `/notes/1041` and sends the request.
3. The application returns the note because it checks only that a session exists.
Postcondition: The attacker has read data belonging to another user.
Countermeasure: Every note query is filtered by the authenticated owner, and unauthorised identifiers return a generic not-found response.
Related requirement: SEC-03 in [[Security-Requirements]].
Verification: An automated test requests another user's note and asserts a 404; a manual check follows the OWASP WSTG authorisation tests.

Writing the steps matters because it reveals preconditions and tells you exactly what test to write.

## Step 5: Rank the risks

Not every threat deserves equal effort. Ranking turns a long list into a prioritised one. The vocabulary of risk is defined in Module 1; the practical application here is a simple, repeatable approach.

A lightweight method scores each threat on two factors:

- Likelihood: how easy is the attack to carry out, and how exposed is the component? An unauthenticated internet-facing endpoint is more likely to be attacked than an internal administrative function.
- Impact: what happens if it succeeds? Disclosure of all user records is worse than disclosure of one non-sensitive field.

Each factor is rated low, medium, or high (or 1 to 3). Risk is the product or a simple lookup. The result places threats into a small number of bands:

| Band | Meaning | Action |
|---|---|---|
| High | Easy to exploit and serious impact | Must be addressed before release; add a requirement and a test |
| Medium | Plausible with some preconditions | Schedule a control, or accept with a documented owner and date |
| Low | Hard to exploit or limited impact | Record and revisit; may be handled by general controls |

For consistency, many teams use a factor such as OWASP's risk rating method, which considers threat agents, exploitability, weakness prevalence, detectability, and impact. The exact formula matters less than applying the same one across all threats, so that comparisons are meaningful.

> [!important]+ Severity is not the same as risk
>
> A critical flaw in a component nobody can reach is a lower practical risk than a medium flaw exposed on the public internet. Always consider exposure and preconditions, not just the theoretical worst case. This distinction is also a theme in [[CVSS]] and [[Risk-Based-Vulnerability-Management]] in Module 5.

## Step 6: Map threats to controls and verify

The final step closes the loop. Each ranked threat gets a response:

- Mitigate: add a control, expressed as a security requirement and then implemented and tested.
- Avoid: change the design so the threat no longer applies, such as removing a risky feature.
- Transfer: shift the consequence, for example through a managed service with stronger controls.
- Accept: deliberately leave it, with a named owner, a written justification, and a review date.

A threat model is only useful if the threat list, the requirements, and the tests stay connected. Use identifiers such as T-05 for threats and SEC-03 for requirements, and record the links in the traceability matrix from [[Security-Requirements]]. When a test fails, you can see which threat is again unaddressed.

Verification questions at the end of a model:

- Did we cover every component and every flow in the DFD?
- Did we ask all six STRIDE questions at each boundary?
- Does every high-risk threat have a control, an owner, and a test?
- Did we include abuse cases for the misuse scenarios that worry us most?
- Have assumptions changed since the model was written?

## Worked example: a small web note app, end to end

To make the process concrete, here is a compact model for a lab-only note application with login, note CRUD, and link sharing.

Scope: web front end, authentication service, note API, database, audit log. Out of scope: the payment provider used only for a premium tier. Assumption: TLS terminates at a reverse proxy on the same host-only network; the database is not internet-reachable.

Decomposition and DFD: as shown above, with four trust boundaries and eight flows.

Selected STRIDE findings:

1. T-01, Spoofing, flow 1: session fixation or theft. Likelihood medium, impact high. Control: rotate session ID on login, set `HttpOnly`, `Secure`, `SameSite`, enforce HTTPS.
2. T-02, Tampering, flow 5: note content and owner changed by the client. Likelihood high, impact high. Control: server-side owner filtering and CSRF protection on state-changing requests.
3. T-03, Repudiation, flow 8: audit events editable by the application account. Likelihood low, impact high. Control: separate append-only credential, hash chaining of records.
4. T-04, Information disclosure, sharing feature: sequential share IDs enumerable. Likelihood high, impact medium. Control: 128-bit random tokens, expiry, revocation.
5. T-05, Denial of service, flow 1: unlimited login attempts and unbounded note size. Likelihood high, impact medium. Control: per-account and per-source rate limits, maximum note size.
6. T-06, Elevation of privilege, auth service: role accepted from request. Likelihood medium, impact high. Control: derive role from server-side record; deny by default on admin routes.

Abuse case written for T-02 (the IDOR case above). Acceptance test: an automated test creates two users and asserts that user B receives a not-found response when requesting user A's note ID. Manual verification follows the OWASP WSTG authorisation testing chapter in the lab only.

Result: six threats, four high-risk items feeding requirements, one abuse case, and one executable test. This is a useful first model, small enough to maintain.

## Common mistakes and limitations

- Modeling the diagram instead of the system. Walk the real deployment and configuration; diagrams are often wrong.
- Skipping decomposition and jumping to a checklist. Without components and flows, STRIDE becomes a generic list.
- Treating the model as a one-off. Re-run it when a feature changes a boundary or introduces a new data store.
- Over-scoring everything as high. If everything is critical, nothing is prioritised.
- Ignoring third-party components. A library that parses webhooks or handles tokens is part of the attack surface; see [[Software-Composition-Analysis]].
- Assuming the model proves safety. It is a structured way to find plausible threats, not a proof of absence.

Application threat modeling works best as a short, recurring conversation with a written artefact, not as a large document produced once. A few hours at design time on a small application can prevent the structural flaws that are most expensive to fix later.

## Summary

Application threat modeling applies the general method from Module 1 to software. Decompose the application into external entities, processes, data stores, flows, and trust boundaries; draw a simple data flow diagram; apply STRIDE to each component and flow; write abuse cases for the scenarios that matter; rank risks by likelihood and impact; and map each threat to a control, a requirement, and a test. The worked note-app example shows how six threats become concrete requirements and an executable IDOR test. Keep the model small, current, and connected to code.

## References

- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [Threat Modeling: Designing for Security ( STRIDE per component concepts)](https://owasp.org/www-project-threat-modeling/) — OWASP Threat Modeling Project. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Web Security Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, 2021. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
- [Microsoft SDL Threat Modeling Tool documentation](https://learn.microsoft.com/en-us/securityengineering/sdl/threatmodeling) — Microsoft, current. Accessed 2026-11-23.
