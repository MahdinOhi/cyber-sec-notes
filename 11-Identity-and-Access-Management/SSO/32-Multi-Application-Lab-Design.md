---
title: Multi-Application Lab Design
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - lab-design
  - architecture
  - multi-application
  - synthetic
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OpenID Connect Core 1.0
  - Security Assertion Markup Language (SAML) 2.0
  - OWASP Security Testing Guide
---

# Multi-Application Lab Design

> [!info]+ Key idea
>
> A multi-application lab uses one identity provider and two local applications to make SSO behaviour visible. It shows silent login, session boundaries, and logout propagation with synthetic identities only.

## Why this note exists

SSO is easier to understand when you can observe it. This note specifies a lab design with one IdP and two local applications. The hands-on procedure is in [[Multi-App-SSO-Lab|Multi-App SSO Lab]].

## Design goals

The lab should demonstrate the following.

1. One authentication at the IdP.
2. Silent sign-on to the second application.
3. Separate cookies for three domains.
4. Logout at one application and at the IdP.
5. Validation of proof by each application.
6. Audit records at every layer.

## Components

The lab has four components.

- One local IdP that supports OpenID Connect and preferably SAML.
- Application A, a simple web app that trusts the IdP.
- Application B, a second web app that trusts the same IdP.
- A local DNS or hosts setup with distinct hostnames.

All identities are synthetic. No production credential is used.

## Network layout

The diagram below shows the lab topology.

```mermaid
flowchart TD
  U["Browser on lab host"] -->|"IdP cookie"| IDP["Local IdP"]
  U -->|"App A cookie"| A["Application A"]
  U -->|"App B cookie"| B["Application B"]
  IDP -->|"proof"| A
  IDP -->|"proof"| B
```

Each component has a distinct hostname. The browser enforces cookie separation.

## Test identities

Use synthetic accounts such as `synthetic-user-07` and `synthetic-admin-01`. Never use real names or real credentials. Store no password in a note. Use environment variables for any secrets.

## Configuration record

A lab record should list the issuer, client identifiers, redirect addresses, and key source. It should note the protocol used by each application. This record is the basis for the lab report.

## Safety

Run the lab on an isolated network. Do not connect it to a production directory. Do not reuse credentials. Clean up containers and accounts after the exercise.

## Validation targets

The lab report should answer the following.

- Did the second application sign in silently?
- Which cookies existed for which domains?
- What happened after application logout?
- What happened after IdP logout?
- Did a forged token fail validation?

## Extended design rationale

### Why one IdP and two applications

A single application cannot demonstrate the defining property of SSO. With one application, an observer sees a login page and a session. The central identity provider is invisible as a separate authority. Two applications make the hub visible.

The second application also reveals the session boundary. Its cookie belongs to a different domain. The browser will not send the IdP cookie to it. The only way it learns the user is through proof from the IdP. A student who compares cookies learns the architecture.

### Protocol choice

The lab should use OpenID Connect for both applications. OpenID Connect is JSON based and has straightforward tooling. A second variant of the lab can use SAML for one application to show protocol translation. See [[11-Identity-Broker]].

The authorization code flow with PKCE is the current recommended approach. It keeps the main token server to server. The browser carries only a short-lived code.

### Configuration inventory

Before starting, an operator should record the following.

- The issuer value from the IdP.
- The discovery address.
- The client identifier for each application.
- The exact redirect address for each application.
- The source of the signing keys.
- The logout endpoints for each application.
- The correlation identifier format.

This inventory becomes the lab record. A missing entry causes a configuration problem that is hard to diagnose.

### Trust boundaries in the lab

Four trust boundaries appear.

1. Between the browser and the IdP. TLS and a valid certificate protect the login.
2. Between the IdP and each application. Signatures and issuer checks protect proof.
3. Between the browser and each application. Cookie attributes protect the session.
4. Between the IdP and the log store. Export ensures evidence survives.

Each boundary has a control. A student should name the control for each.

### Negative tests

A lab that only tests happy paths teaches little. The following negative tests are valuable.

- An assertion signed by a different key is rejected.
- A token with the wrong audience is rejected.
- A token outside its time window is rejected.
- A changed state value is rejected.
- A redirect address with an added path is rejected.
- A replayed code is rejected.
- A forged logout request is rejected.

Each negative test should produce a log record. The record proves the control works.

### Measurement

The lab should produce measurable observations. Count cookies per host. Count authentication events and session creation events. Record which prompts appear. These observations are the evidence for the explanation.

### Safety and ethics

Use synthetic identities. Run on an isolated network. Do not connect to a production directory. Do not reuse a real password or a real client registration. Remove all resources at the end.

### Extending the lab

Once the basic lab works, a student can extend it. Add a third application that uses SAML. Add a broker that translates. Add a conditional access rule that requires step-up. Add a leaver event and observe revocation. Each extension teaches a new layer.

## Extended discussion

This section covers lab topology, trust boundaries, negative tests, and reporting.

### Lab topology in detail

The lab has four containers on an isolated network. The IdP issues proof. Two applications consume it. A browser on the host drives the flow. Each component has a distinct hostname mapped locally.

### Trust boundaries

Four boundaries exist. Between browser and IdP, TLS protects login. Between IdP and application, signatures protect proof. Between browser and application, cookie attributes protect the session. Between IdP and log store, export protects evidence.

A student should name the control for each boundary.

### Negative tests

Test a wrong signature, wrong audience, expired token, changed state, changed redirect, replayed code, and forged logout. Each should fail and produce a log record.

### Reporting

A report should list hostnames, issuer, client identifiers, redirect addresses, observed parameters, cookie tables, negative test results, and audit events. It should never include a token or cookie value.

### Extensions

Add a third application using SAML. Add a broker. Add a conditional access rule. Add a leaver event. Each extension teaches a new layer.

## Additional depth

The theme of multi-application lab design benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

### Principles

Start with the trust boundary. Every SSO design has a central authority and several relying parties. The authority authenticates. The relying parties validate proof. The boundary between them is where security lives.

Validate everything. A signature confirms integrity but not intent. The issuer must be expected. The audience must match. The time window must be current. The request binding must be present. Each check narrows what the system accepts.

Keep sessions separate. The central session and each application session are different records with different lifetimes. Ending one does not end the others. Logout and revocation must reach every layer.

Use least privilege. Trust one issuer per application. Request only needed scopes. Release only needed attributes. Remove stale federation links and retired clients.

### Common failure patterns

Configuration errors cause most incidents. A wildcard redirect address, a wrong issuer, a missing nonce check, or a stale certificate produces either an outage or a vulnerability. A change process with review prevents many of these.

Time errors are frequent. Clock drift invalidates proof. A small bounded leeway helps but cannot hide large drift. Synchronise clocks across all participants.

Revocation is often incomplete. Disabling an account stops new logins but not existing sessions. A complete response ends sessions, revokes tokens, signals applications, and rotates keys when needed.

### Operational practice

Maintain an inventory. Record the issuer, client identifiers, redirect addresses, key sources, and logout endpoints for every application. A missing entry becomes an incident.

Export logs. An attacker who controls one component should not erase evidence. Join records with a correlation identifier. Filter tokens and secrets.

Test regularly. Exercise login, silent login, logout, revocation, and key rotation in a lab. Negative tests matter more than positive ones because they prove the boundaries work.

### Security analysis using STRIDE

Spoofing is addressed by signatures, issuer checks, and protected cookies. Tampering is addressed by signatures and exact matching. Repudiation is addressed by complete logs. Information disclosure is addressed by attribute minimisation and log filtering. Denial of service is addressed by rate limits and redundant instances. Elevation of privilege is addressed by audience checks and tenant filters.

Residual risk remains. A compromised central authority can issue valid proof. Short sessions and step-up authentication limit the damage. No protocol removes the need to protect the authority.

### Practical verification

A lab should confirm the following behaviours.

1. A valid authentication creates exactly one central session and one session per application.
2. A second application signs in silently.
3. Invalid proof is rejected and creates no session.
4. A changed issuer, audience, or request binding is rejected.
5. Logout reaches every session when configured.
6. A disabled account loses new access and its sessions end.
7. Logs contain the correlation identifier and no secrets.

Each result should be recorded. A failed check is a finding to resolve.

### Advanced considerations

At scale, automation matters. Provisioning creates accounts. Reconciliation finds orphans. Key rotation runs on a schedule. Analytics detect unusual patterns. A manual process does not scale and drifts over time.

In a Zero Trust design, SSO supplies identity and authentication context. A policy engine combines that with device and network signals. SSO is one input, not the whole decision.

Migration is gradual. Applications move one at a time. A broker can translate protocols. A recorded owner and a rollback path keep the migration safe.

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


## Deep reference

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


## Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

A multi-application lab with one IdP and two apps makes the core SSO behaviours observable with synthetic identities.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - OWASP. Accessed 2026-11-27.
- [Docker documentation](https://docs.docker.com/) - Docker. Accessed 2026-11-27.
- [Microsoft Learn: OAuth 2.0 flows](https://learn.microsoft.com/azure/active-directory/develop/authentication-vs-authorization) - Microsoft. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
