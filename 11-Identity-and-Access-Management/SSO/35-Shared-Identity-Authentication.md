---
title: Shared Identity Authentication
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - shared-identity
  - federation
  - audit
  - attribution
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Authentication Cheat Sheet
  - OASIS SAML 2.0
---

# Shared Identity Authentication

> [!info]+ Key idea
>
> Shared identity authentication lets several applications rely on one identity. It gives consistency and simplicity, but it also means an incident at one point affects all of them.

## Why this note exists

SSO shares one identity across applications. This is valuable and risky. This note explains the mechanics and the controls that keep shared identity safe.

## What is shared

Several things are shared in SSO.

- One credential store at the IdP.
- One policy for authentication strength.
- One set of signing keys.
- One audit trail for authentication events.
- One identity that appears in several applications.

Each shared item is a concentration of value and risk.

## Benefits

- Users have one login experience.
- Administrators manage one account lifecycle.
- MFA is enforced consistently.
- Audit gathers in one place.
- Applications avoid password storage.

## Risks

- One compromise reaches every application.
- Attribution depends on good logs.
- Logout must reach every session.
- Policy changes affect the whole estate.
- A single IdP outage blocks new logins everywhere.

## Attribution

When one identity reaches many applications, an investigator needs to connect events. A correlation identifier should appear in IdP and application logs.

Attribution requires the following fields.

- Timestamp.
- Issuer and tenant.
- Subject identifier.
- Application identifier.
- Authentication method and context.
- Session or assertion identifier.
- Result and reason.

A log without these fields cannot reconstruct a login. See [[36-SSO-Audit-Logging]].

## Diagram

```mermaid
flowchart TD
  IDP["Shared IdP"] -->|"proof"| A["Application A"]
  IDP -->|"proof"| B["Application B"]
  IDP -->|"proof"| C["Application C"]
  IDP -->|"events"| LOG["Shared audit store"]
  A -->|"events"| LOG
  B -->|"events"| LOG
  C -->|"events"| LOG
```

## Policy consistency

A shared identity should have consistent policy. If one application requires MFA and another does not, the weaker one becomes the path of least resistance.

Step-up can add strength for sensitive actions. The IdP returns signed context. The application checks it.

## Practical example: joining logs

```python
def by_subject(events: list, subject: str) -> list:
    return [e for e in events if e.get("subject") == subject]

events = [
    {"subject": "synthetic-user-07", "app": "alpha"},
    {"subject": "synthetic-user-07", "app": "beta"},
    {"subject": "synthetic-user-08", "app": "alpha"},
]
print("events:", len(by_subject(events, "synthetic-user-07")))
```

Expected output is `events: 2`. Security considerations: logs must not contain tokens or passwords.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Extended analysis

### What sharing really means

An SSO estate shares an authentication decision. It does not share a password. The IdP keeps the credential. Applications receive proof.

This distinction matters in an incident. A compromise of one application does not hand the attacker the corporate password. It may hand them a session or a token. A compromise of the IdP does hand them the authority to authenticate as anyone.

### Consistency of policy

Shared identity is valuable only if policy is consistent. If one application requires MFA and another does not, the weaker one becomes the path of least resistance.

An IdP can enforce MFA centrally. Applications can add step-up for sensitive actions. The authentication context must be signed so it cannot be altered.

### Attribution requirements

An investigator needs to reconstruct a login across systems. A correlation identifier should appear in every log. The fields to record are timestamp, issuer, tenant, subject, application, method, context, session identifier, result, and reason.

A log that records only success or failure cannot support an investigation. See [[36-SSO-Audit-Logging]].

### Blast radius

A shared identity concentrates risk. One disabled account stops access everywhere. One compromised IdP exposes everything. One policy change affects the whole estate.

A design should manage the blast radius with narrow trust links, short sessions, and tested revocation.

### Failure domains

A shared IdP is a shared failure point. If it is unavailable, new logins fail everywhere. Designers use redundant instances, cached keys, and independent application sessions.

Applications should continue serving existing sessions during an IdP outage. They should not call the IdP on every request.

### Migration considerations

Moving applications onto a shared IdP is a project. Each application needs a registration, a validation library, and logout support. A broker can translate protocols during the transition.

A migration should be per application with a recorded owner and a rollback path.

### Measuring success

A healthy shared identity system has stable login rates, few validation failures, current federation links, and complete logs. A failing one shows stale configuration and missing records.

## Extended discussion

This section covers sharing, consistency, attribution, blast radius, and failure domains.

### What is shared

An SSO estate shares an authentication decision, not a password. The IdP keeps the credential. Applications receive proof. A compromise of one application yields a session, not the corporate password. A compromise of the IdP yields authority to authenticate as anyone.

### Consistency

Shared identity is valuable only if policy is consistent. A weak application becomes the path of least resistance. The IdP can enforce MFA centrally. Applications can add step-up. Context must be signed.

### Attribution

An investigator needs a correlation identifier across systems. Record timestamp, issuer, tenant, subject, application, method, context, session identifier, result, and reason.

### Blast radius

One disabled account stops access everywhere. One compromised IdP exposes everything. One policy change affects all. Manage with narrow trust, short sessions, and tested revocation.

### Failure domains

A shared IdP is a shared failure point. Use redundant instances, cached keys, and independent application sessions. Applications should serve existing sessions during an IdP outage.

### Migration

Move applications one at a time with an owner and a rollback path. A broker can translate protocols.

## Additional depth

The theme of shared identity authentication benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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


### Final operation reminder

A shared identity is an operational commitment. Keep policy consistent across applications so no weak link exists. Maintain a correlation identifier across every log so incidents can be reconstructed. Keep sessions short and revocation tested so a leaver or a compromise takes effect quickly. Review federation links and client registrations quarterly. When an application is retired, remove its registration and its local accounts. These habits keep the convenience of shared identity without losing control.


## Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

Shared identity authentication centralises login and policy. Its risks are concentration and attribution. Good logs, consistent policy, and reliable logout are the controls.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [Microsoft Learn: Identity logs](https://learn.microsoft.com/azure/active-directory/monitoring-reports/) - Microsoft. Accessed 2026-11-27.
- [CISA Secure by Design](https://www.cisa.gov/secure-by-design) - CISA. Accessed 2026-11-27.
