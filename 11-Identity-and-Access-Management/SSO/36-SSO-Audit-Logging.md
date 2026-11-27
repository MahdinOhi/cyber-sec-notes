---
title: SSO Audit Logging
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - audit
  - logging
  - monitoring
  - forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Logging Cheat Sheet
  - OpenID Connect Core 1.0
  - OASIS SAML 2.0
---

# SSO Audit Logging

> [!info]+ Key idea
>
> SSO audit logging records authentication, proof issuance, session events, and logout across every participant. It is the basis for detection and investigation in a distributed system.

## Why this note exists

An SSO incident spans several systems. A login starts at an application, passes through the IdP, and returns. Without joined logs, an investigator sees only fragments.

## What to log

An IdP should log the following events.

- Authentication success and failure.
- MFA challenge and result.
- Session creation, renewal, and end.
- Token and assertion issuance.
- Client registration changes.
- Federation metadata changes.
- Administrative actions.
- Key rotation events.

An application should log the following.

- Proof received and validation result.
- Session creation and end.
- Authorization decisions for sensitive actions.
- Logout signal received and result.

## Required fields

A useful record contains the following.

- Timestamp in a consistent format.
- Event type and result.
- Issuer and tenant.
- Subject identifier.
- Application or client identifier.
- Authentication method and context.
- A session or assertion identifier that is not the cookie value.
- A correlation identifier shared across systems.
- Source address.
- Reason code for failures.

## What not to log

Never log the following.

- Passwords or password verifiers.
- MFA secrets, codes, or recovery codes.
- Access tokens, ID tokens, or refresh tokens.
- Private keys.
- Full cookies.
- Raw authorization headers.

A log that contains these values becomes a credential store with weak protection.

## Correlation

A correlation identifier should be generated at the start of a login and passed through every message. It lets an investigator join records across IdP and applications.

The identifier is not a secret. It is safe to log. It must not be the session cookie.

## Export and retention

Logs should be exported to an independent system. An attacker who controls the IdP should not be able to erase evidence.

Retention should follow policy and legal needs. Authentication logs are often needed months later. A short retention window destroys evidence.

## Detection rules

Useful alerts include the following.

- A spike in authentication failures.
- A new client registration with a wildcard redirect.
- A change to a federation certificate.
- A signing key used from an unexpected host.
- A subject reaching many applications in a short time.
- Missing application logout records after an IdP logout.

## Practical example: structured log record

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

Purpose: the record contains context without secrets. A Python filter can check that no forbidden field is present.

```python
FORBIDDEN = {"password", "token", "secret", "cookie"}

def safe_record(record: dict) -> bool:
    keys = {k.lower() for k in record}
    return not any(word in key for key in keys for word in FORBIDDEN)

import json, os
data = json.load(open(os.environ["LAB_LOG_RECORD"], encoding="utf-8"))
print("safe:", safe_record(data))
```

Expected output is `safe: True` for the sample. Security considerations: the check is illustrative. Limitations: it does not inspect values.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Extended logging guidance

### Event taxonomy

A useful log separates event types. Authentication events record a login attempt. Token events record issuance and validation. Session events record creation, renewal, and end. Configuration events record changes. Administrative events record management actions.

Each event type has a result and often a reason. A failure reason explains whether the cause was a wrong credential, a locked account, or a validation error.

### Correlation design

A correlation identifier is generated at the start of a login. It travels through the authorization request, the token response, and the application session. Every log record carries it.

The identifier is not the session cookie. It is not a secret. It is safe to log and safe to share with support.

### Log protection

Logs should be exported to an independent system. An attacker who controls the IdP should not erase evidence. Access to logs should be restricted and recorded.

Logs must not contain secrets. A filter should remove tokens, passwords, MFA codes, private keys, and cookies. A log with these values becomes a credential store.

### Retention

Retention should follow policy and legal needs. Authentication logs are often needed months later. A short window destroys evidence. A long window increases storage cost and privacy exposure.

### Detection rules

Useful rules include the following.

- A spike in authentication failures.
- A new client with a wildcard redirect.
- A federation certificate change.
- A signing key used from an unexpected host.
- A subject reaching many applications quickly.
- Missing application logout records after an IdP logout.

A rule should be tuned to a baseline to avoid noise.

### Investigation workflow

An investigator starts with one correlation identifier. They collect records from the IdP and every application. They order events by time. They confirm that session creation followed authentication and that logout ended each session.

A missing record is a finding. It may indicate a configuration gap or an attacker clearing logs.

### Reporting

A report should summarise the authentication event, the sessions created, the actions taken, and the logout events. It should state which fields joined the records. It should not include secrets.

## Extended discussion

This section covers event taxonomy, correlation, protection, retention, and investigation.

### Event taxonomy

Separate authentication, token, session, configuration, and administrative events. Each has a result and often a reason. A failure reason explains the cause.

### Correlation

Generate an identifier at the start of a login. Pass it through every message. Every record carries it. It is not the session cookie and is not a secret.

### Protection

Export logs to an independent system. Restrict access and record it. Filter tokens, passwords, MFA codes, private keys, and cookies.

### Retention

Follow policy and legal needs. Authentication logs are often needed months later. A short window destroys evidence. A long window increases cost and privacy exposure.

### Detection rules

Watch for failure spikes, new clients with wildcards, certificate changes, unexpected key use, rapid cross-application access, and missing logout records.

### Investigation workflow

Start with one correlation identifier. Collect records from all participants. Order by time. Confirm session creation followed authentication and logout ended each session. A missing record is a finding.

### Reporting

Summarise the authentication, sessions, actions, and logout events. State which fields joined the records. Never include secrets.

## Additional depth

The theme of SSO audit logging benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

SSO audit logging captures authentication, proof, sessions, and logout across all participants. Use structured fields, a shared correlation identifier, independent export, and strict filtering of secrets.

## References

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [NIST SP 800-92 Guide to Computer Security Log Management](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf) - NIST. Accessed 2026-11-27.
- [Microsoft Learn: Identity monitoring](https://learn.microsoft.com/azure/active-directory/monitoring-reports/) - Microsoft. Accessed 2026-11-27.
- [CISA Secure by Design](https://www.cisa.gov/secure-by-design) - CISA. Accessed 2026-11-27.
