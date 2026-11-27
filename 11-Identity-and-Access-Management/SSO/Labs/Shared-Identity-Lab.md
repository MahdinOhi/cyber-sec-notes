---
title: Shared Identity Lab
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - lab
  - shared-identity
  - audit
  - synthetic
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Logging Cheat Sheet
  - OpenID Connect Core 1.0
  - Security Assertion Markup Language (SAML) 2.0
  - Docker documentation
  - Microsoft Learn identity monitoring
---

# Shared Identity Lab

> [!info]+ Key idea
>
> This lab uses synthetic identities in an isolated environment. It never uses a production credential or a real personal identity.

## Lab Title
Shared Identity Lab: one identity used across two applications with joined audit records.

## Objective
Demonstrate that one identity can reach multiple applications and that joined logs make the activity traceable. Show how shared identity concentrates both convenience and risk.

## Difficulty
Intermediate. The reader should complete the Multi-App SSO Lab first.

## Estimated Duration
One to two hours.

## Prerequisites
- The environment from [[Multi-App-SSO-Lab|Multi-App SSO Lab]].
- A log collector or a local file store.
- Python 3 for log analysis.
- Synthetic identities only.

## Environment
The lab extends the multi-app environment with a log collector.

```mermaid
flowchart TD
  IDP["Local IdP"] -->|"events"| LOG["Local log store"]
  APP1["Application A"] -->|"events"| LOG
  APP2["Application B"] -->|"events"| LOG
  U["User"] -->|"one identity"| IDP
  IDP -->|"proof"| APP1
  IDP -->|"proof"| APP2
```

## Required Tools
- Docker Compose stack from the multi-app lab.
- A log collector container or a shared volume.
- Python 3 with the standard library.

## Setup Instructions
Enable audit export at the IdP and both applications. Configure each to write structured records with a shared correlation identifier. Use the synthetic record format shown below.

```json
{
  "timestamp": "2026-11-27T09:15:22Z",
  "event": "authentication_success",
  "issuer": "https://idp.lab.example",
  "subject": "synthetic-user-07",
  "client": "synthetic-app-alpha",
  "method": "pwd-plus-totp",
  "correlation_id": "synthetic-corr-4417",
  "result": "allow"
}
```

Purpose: the record carries context without secrets. Prerequisites: a lab log store. Dependencies: none. Never place a token or password in a record.

## Test Identities
| Subject | Role | Purpose |
|---|---|---|
| synthetic-user-07 | member | Normal cross-application activity |
| synthetic-admin-01 | admin | Privileged action with step-up |
| synthetic-leaver-09 | member | Revocation event |

## Step-by-Step Procedure
1. Sign in as `synthetic-user-07` at Application A.
2. Open Application B and confirm silent sign-on.
3. Export logs from the IdP and both applications.
4. Join records on the correlation identifier.
5. Confirm one authentication event and two session creations.
6. Perform a sensitive action as `synthetic-admin-01`. Confirm a step-up event appears.
7. Disable `synthetic-leaver-09`. Confirm a revocation event appears at every layer.

## Commands and Code
Join records by correlation identifier.

```python
import os

records = []
for name in ["idp.log", "app-a.log", "app-b.log"]:
    path = os.path.join(os.environ["LAB_LOG_DIR"], name)
    with open(path, encoding="utf-8") as handle:
        records.append((name, handle.read()))

for name, text in records:
    print(name, "has synthetic-corr-4417:", "synthetic-corr-4417" in text)
```

Purpose: the script confirms that a correlation identifier appears in each log. Prerequisites: Python 3 and exported logs. Expected output shows the identifier in all three files. Security considerations: logs must not contain secrets.

## Expected Results
Expected results follow.

- One authentication event at the IdP.
- Two session creation events at the applications.
- A shared correlation identifier across all records.
- A step-up event for the privileged action.
- Revocation records at every layer.

Output is illustrative. Record your actual observations.

## Technical Explanation
A shared identity produces one authentication and many sessions. The correlation identifier links them. Without it, an investigator cannot tell which application session came from which authentication.

Audit records must exclude secrets. A token in a log is a credential copy. See [[36-SSO-Audit-Logging]].

Step-up works because the IdP returns signed authentication context. The application checks it before granting a sensitive action. See [[04-Authentication-and-Application-Session]].

### Additional lab background

### Why correlation matters

A single authentication in SSO produces events in several systems. The IdP records the login. Each application records session creation. Without a shared identifier, an investigator cannot tell which application session came from which login.

A correlation identifier solves this. It is generated at the start of the login and passed through every message. It is not a secret. It is safe to log.

### Structured versus unstructured logs

A structured record has named fields. A plain text line is harder to query. The lab uses JSON so that a script can join records.

Useful fields include timestamp, event type, issuer, subject, client, method, correlation identifier, and result. A reason code explains failures.

### What must stay out of logs

Never log a password, a password verifier, an MFA code, a recovery code, a token, a private key, or a full cookie. A log with these values becomes a credential store. Keep the log store protected and filtered.

### Step-up in the lab

A privileged action should require a fresh strong authentication. The IdP returns signed authentication context. The application checks it. The lab records a step-up event at both sides.

### Revocation in the lab

Disabling a synthetic user should produce several events. The directory marks the account disabled. The IdP ends its session. Applications receive logout signals. Each record should carry the same correlation identifier.

### Analysing the records

A simple analysis counts events per correlation identifier. One authentication plus two session creations is the expected pattern. A missing record points to a configuration gap.

### Reporting

The lab report should describe which fields joined the records. It should confirm that no secret appeared. It should list any missing events.

### Extended analysis notes

#### Fields that make a record useful

A timestamp orders events. An event type says what happened. A result says whether it succeeded. An issuer and tenant identify the authority. A subject identifies the user. A client identifies the application. A method describes the authentication. A correlation identifier joins the records. A reason code explains failures.

A record missing several of these fields is hard to use. A record containing a token is dangerous.

#### Joining events across systems

The join starts with one correlation identifier. The IdP authentication event and both application session events share it. A step-up event adds a stronger method. A revocation event lists the layers reached.

A count per identifier reveals the pattern. One authentication plus two sessions is expected for the basic exercise. A third session may indicate a repeated login.

#### Time ordering

Timestamps must be comparable across systems. Use a consistent time format and synchronised clocks. A record from the application that appears before the IdP authentication indicates a clock problem.

#### Auditing configuration changes

A shared identity is affected by configuration changes. A new client registration, a changed redirect address, or a federation link should produce an audit event. An attacker who changes configuration hopes it goes unnoticed.

The lab can simulate this by adding a test client and confirming that the change appears in the log.

#### Detecting unusual use

A single subject that reaches many applications in a short time may indicate a stolen session. A login from a new location may indicate account takeover. A baseline helps distinguish normal from unusual.

The lab can generate a burst of activity and confirm that a detection rule would fire.

#### Retention and protection

Logs should be exported to a system separate from the IdP. An attacker who controls the IdP should not be able to erase evidence. Retention should follow policy. Access to logs should be restricted.

#### Report structure

A report should list the correlation identifiers used, the events found for each, the fields that joined them, and the checks that confirmed no secret appeared. It should note any missing event.


### Further observations and exercises

#### Counting events

A basic login produces one authentication event at the IdP and one session creation event at each application. A step-up produces an additional authentication event. A revocation produces end events at every layer.

A count of events per correlation identifier should match the expected pattern. A discrepancy is a finding.

#### Understanding audit fields

Timestamp orders events. Event type says what happened. Result says success or failure. Issuer and tenant identify the authority. Subject identifies the user. Client identifies the application. Method describes authentication. Correlation identifier joins records. Reason explains failure.

#### Protecting the log store

A log that contains a token is a credential store. A filter should remove tokens, passwords, MFA codes, keys, and cookies. Access to logs should be restricted and recorded. Export means an attacker at the IdP cannot erase evidence.

#### Step-up in practice

A privileged action should require fresh strong authentication. The IdP returns signed context. The application checks it. The lab should record both the initial authentication and the step-up.

#### Revocation in practice

Disabling a user should stop new logins and end existing sessions. The lab should record each layer. A partial revocation leaves residual access.

#### Detection practice

A burst of activity for one subject across several applications may indicate a stolen session. A detection rule should fire. The lab should generate the burst and confirm the alert.

#### Final reflection

A shared identity gives consistency and convenience. It also concentrates risk. Good logs make the activity traceable. Consistent policy prevents weak links. Tested revocation limits incidents.


### Additional exercise detail

#### Understanding the audit pipeline

The audit pipeline has three stages. Generation happens at the IdP and each application. Export moves records to the log store. Analysis joins them. A failure at any stage leaves the investigation incomplete.

#### Record format

A consistent record format makes joining easy. Use the same field names at every participant. A field that appears as subject in one system and user in another is hard to join.

#### Time alignment

Timestamps must be comparable. Use a standard format with a time zone. Synchronise clocks across all containers. A record from the application that appears before the IdP event indicates a clock problem.

#### Privacy in logs

A log should carry the minimum identity data needed. A pairwise identifier is better than a real name. Attribute values should be limited to what the investigation needs.

#### Incident simulation

Simulate an incident by disabling a synthetic account at the IdP. Confirm that the revocation event appears at every layer with the same correlation identifier. Confirm that no new session can start.

#### Report completeness

A complete report lists the correlation identifiers, the events for each, the fields that joined them, and the checks that no secret appeared. It notes any missing event and explains it.


### Extended reference material

#### Why shared identity needs observability

A shared identity means one account reaches several applications. This is efficient for users and administrators. It is also a concentration of risk. Observability is the control that makes the concentration manageable.

When an incident occurs, an investigator must answer four questions. Who authenticated? When did they authenticate? Which sessions were created? Which sessions ended? A well designed log answers all four.

#### Fields and their purpose

The issuer identifies the authority. The tenant isolates organisations. The subject identifies the user. The client identifies the application. The method describes authentication. The context describes assurance. The session identifier links local state. The correlation identifier joins records across systems. The result and reason explain outcomes.

#### Joining across boundaries

A login crosses several boundaries. Each participant writes a record. The correlation identifier is the thread that connects them. An investigator starts with one identifier and collects every matching record.

#### Gaps in the record

A missing application record is significant. It may mean the application ignored a logout signal. It may mean logging is misconfigured. It may mean an attacker cleared evidence. Each possibility needs investigation.

#### Privacy considerations

Logs contain identity data. Minimize the fields. Prefer opaque identifiers. Restrict access. Apply retention policy. A log is not a place for tokens or secrets.

#### Final check

Before closing the lab, confirm that every expected event exists, that no secret appears, and that the correlation identifiers join the records. A clean report is the deliverable.


### Deep reference

This section consolidates the working knowledge needed to operate and review SSO safely. It is written as a reference so a reader can return to it when configuring a system.

### Reference model

An SSO system has one authentication authority and several relying applications. The authority holds the credential and decides whether a user is genuine. It issues proof in a format the applications can verify. The applications consume the proof and create local state.

The models differ in the form of proof. A SAML assertion is a signed XML document. An OpenID Connect ID token is a signed JSON Web Token. A Kerberos ticket is encrypted for a service. Integrated Windows Authentication carries a negotiated token in HTTP headers. OAuth 2.0 access tokens authorize API calls but do not authenticate a user.

Regardless of format, proof must be validated. Validation means checking integrity with a signature or encryption, checking the issuer, checking the audience, checking the time window, and checking the request binding. A system that skips a check accepts proof it did not intend to accept.

### Session model

Authentication creates a central session. Each application creates its own session. The sessions are independent records with independent lifetimes. The browser holds cookies scoped to different domains.

The central session enables silent sign-on. When a user visits a new application, the IdP can issue proof without a prompt. This is convenient and risky. A stolen central cookie reaches many applications.

Logout and revocation must reach every session. A logout at one application ends only that session. A logout at the IdP can signal all applications. An incident requires immediate revocation at every layer.

### Cookie model

A session cookie carries an opaque identifier. It should be Secure so it travels only over HTTPS. It should be HttpOnly so scripts cannot read it. It should use a SameSite value that supports the flow without allowing cross-site abuse. It should be scoped to the exact host.

Rotation replaces the identifier at authentication and at step-up. A replayed old identifier should be rejected. Logout clears the cookie and destroys the server record.

### Timeout model

An idle timeout ends an abandoned session. An absolute timeout caps total lifetime. Both are needed. A background poll should not reset the idle timer. A warning may let a user extend within the absolute ceiling.

Token lifetimes are separate from session timeouts. A token bounds proof. A session bounds local state. A refresh token has its own lifetime. A design should document all timers.

### Trust model

Trust is configured, not assumed. An application pins one issuer and one audience. A federation link has an owner and a review date. A client registration lists exact redirect addresses. A key set is fetched from a known source and cached with a bounded lifetime.

Excessive trust is a common flaw. Accepting any issuer, ignoring the audience, or keeping a stale federation link widens the accepted proof. Least privilege applies to trust.

### Threat model

Use STRIDE as a checklist. Spoofing means forged proof or stolen identifiers. Tampering means changed messages. Repudiation means missing records. Information disclosure means leaked attributes or secrets. Denial of service means an unavailable authority. Elevation of privilege means proof accepted for the wrong audience or tenant.

Mitigations map to these threats. Signatures and issuer checks address spoofing. Exact matching and encryption address tampering. Complete logs address repudiation. Attribute minimisation and log filtering address disclosure. Redundancy and rate limits address denial of service. Audience checks and tenant filters address elevation.

### Detection model

A detection programme watches authentication rates, failure reasons, new client registrations, certificate changes, key use, and cross-application activity. A correlation identifier joins records across systems. Logs are exported so one compromised component cannot erase evidence.

Alerts should be tuned to a baseline. A single unusual login may be normal. A burst of failures or a new wildcard redirect is not.

### Incident model

An incident response follows a sequence. Contain the affected component. Preserve evidence. Determine whether keys were exposed. Rotate keys if needed. End sessions. Revoke tokens. Signal applications. Rebuild from a clean state. Review logs.

A team should practice rotation and revocation before an incident. A lab makes the steps familiar.

### Verification checklist

1. Confirm the issuer and audience in proof.
2. Confirm signature validation with the correct key.
3. Confirm state and nonce binding.
4. Confirm exact redirect matching.
5. Confirm cookie attributes.
6. Confirm both session timeouts.
7. Confirm logout propagation.
8. Confirm revocation reaches every layer.
9. Confirm logs contain no secrets and share a correlation identifier.
10. Confirm negative tests are rejected.

### Operational checklist

Maintain an inventory of applications, issuers, clients, redirects, keys, and logout endpoints. Review federation links quarterly. Rotate keys with overlap except during compromise. Patch the IdP. Test backup and restore. Train administrators on phishing resistance.

### Scale considerations

At scale, automate provisioning and reconciliation. Use shared session storage. Cache keys with a bounded lifetime. Use analytics for unusual patterns. A manual process drifts and fails.

In a Zero Trust design, SSO provides identity and authentication context. A policy engine adds device and network signals. SSO is one input to the decision.

### Final reflection

The protocols differ in format and message flow. The security lessons do not. Validate proof. Protect sessions. Narrow trust. Log everything relevant. Practice recovery. These rules apply to every SSO deployment.


## Verification
Verify the following.

1. Each log contains the correlation identifier.
2. No log contains a token, password, or cookie.
3. The number of session events matches the number of applications.
4. The step-up event names a strong method.
5. The revocation event lists each layer.

## Troubleshooting
- If logs lack the identifier, check application logging configuration.
- If a record contains a token, fix the filter before continuing.
- If step-up does not appear, confirm the policy rule.
- If revocation is partial, check logout endpoints.

## Security Considerations
- Use synthetic identities only.
- Never commit logs containing real data.
- Protect the log store with access control.
- Do not expose the lab IdP to a production network.

## Cleanup
Stop containers with `docker compose down -v`. Delete exported log files. Confirm no lab data remains on the host.

## Review Questions
1. Why is a correlation identifier needed?
2. Which fields make a log record useful for investigation?
3. What must never appear in a log?
4. How does step-up improve a shared identity?
5. Why must revocation reach every layer?

## References
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [NIST SP 800-92 Guide to Computer Security Log Management](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf) - NIST. Accessed 2026-11-27.
- [Docker documentation](https://docs.docker.com/) - Docker. Accessed 2026-11-27.
- [Microsoft Learn: Identity monitoring](https://learn.microsoft.com/azure/active-directory/monitoring-reports/) - Microsoft. Accessed 2026-11-27.
