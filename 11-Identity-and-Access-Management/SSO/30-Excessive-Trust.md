---
title: Excessive Trust
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - trust
  - least-privilege
  - audience
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Authentication Cheat Sheet
---

# Excessive Trust

> [!info]+ Key idea
>
> Excessive trust means an application accepts more proof than it should. A broad issuer list, a wildcard redirect, or a missing audience check turns a valid statement into unauthorised access.

## Why this note exists

SSO works by trusting proof from an IdP. Trust must be narrow. A configuration that trusts too much is a security hole even when every signature is valid.

## Forms of excessive trust

- Accepting any issuer with a valid signature.
- Accepting proof for any audience.
- Keeping a federation link after it is no longer needed.
- Trusting a token because it arrived from a familiar host.
- Accepting a client registration with wildcard redirects.
- Granting an application more scopes than it needs.
- Trusting a decoded claim without validation.

## Root cause

The root cause is a missing check. A developer assumes the IdP is internal and therefore trusted. A federation administrator imports metadata without narrowing it. An application skips audience validation to make a test pass.

## Diagram

```mermaid
flowchart TD
  A["Any signed statement"] -->|"broad trust"| SP["Application"]
  SP -->|"no audience check"| GRANT["Access granted"]
  B["Intended statement"] -->|"should be only source"| SP
```

The correct design accepts only the intended statement.

## Validation discipline

A relying party should validate the following.

1. Issuer against a pinned value.
2. Audience against the local application identifier.
3. Signature with the key bound to that issuer.
4. Time conditions with bounded leeway.
5. Request binding such as nonce or InResponseTo.
6. Required claims and their expected values.

Every check is a narrowing step. Removing one widens trust.

## Least privilege in trust

Trust should follow least privilege. An application should accept proof from exactly one issuer for exactly one audience. A multi-tenant application should map each tenant to one issuer and one audience.

An IdP should register only the redirect addresses an application actually uses. A client should request only the scopes it needs.

## Real-world scenario

A company has three IdPs after a merger. An application is configured to accept proof from all three. A user in one company can access the application even though policy says only the other company's staff may. The signatures are valid. The trust is too broad.

The fix is an allow list per application. Adding an issuer requires a reviewed change.

## Security analysis

Spoofing: an attacker uses proof from an unintended issuer. Pin the issuer.

Tampering: an attacker changes a claim. Validate signatures and required claims.

Repudiation: a trust change is not logged. Log configuration changes.

Information disclosure: excessive scopes release extra attributes. Request minimal scopes.

Denial of service: not the main risk here.

Elevation of privilege: proof for another audience is accepted. Validate audience.

Residual risk includes a compromised intended issuer. Narrow trust cannot stop that.

## Practical example: narrowing trust

```python
TRUST = {
    "app-alpha": {"issuer": "https://idp.lab.example", "audience": "synthetic-alpha"},
}

def accept(application: str, issuer: str, audience: str) -> bool:
    expected = TRUST.get(application)
    if not expected:
        return False
    return issuer == expected["issuer"] and audience == expected["audience"]

print(accept("app-alpha", "https://idp.lab.example", "synthetic-alpha"))
print(accept("app-alpha", "https://evil.lab", "synthetic-alpha"))
```

Expected output is `True` then `False`. Security considerations: signature validation is still required. Limitations: single audience only.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Trusting an internal IdP without validation.
- Accepting any audience.
- Leaving a wildcard redirect in place.
- Requesting all available scopes.
- Keeping stale federation links.

## Trust as a configuration problem

SSO trust lives in configuration files and registration records. A typo or a broad value changes the security boundary.

A wildcard redirect address is one example. An issuer list that accepts any provider is another. A scope list that requests everything is a third.

Configuration should be version controlled and reviewed. A change to trust settings deserves the same review as a code change.

## Least privilege applied

Least privilege applies to trust as well as to permissions.

An application should accept proof from one issuer. It should accept one audience value. It should request only the scopes it needs. An IdP should register only the redirects an application uses.

A multi-tenant application is a special case. It should map each tenant to one issuer and one audience, and never mix them.

## Verification checklist

A reviewer should confirm the following.

1. The issuer is pinned to an exact value.
2. The audience is exact.
3. The signature key is bound to that issuer.
4. Time conditions are checked.
5. Request binding is checked.
6. Scopes are minimal.
7. Redirect addresses are exact.
8. Federation links are current.

## Real-world scenario

A company configures an application to accept proof from any issuer in its IdP. A new tenant is added to the IdP for a trial. Users in the trial tenant can access the application even though policy excludes them.

The fix is an application-specific allow list. Adding a tenant requires a reviewed change to that list.

## Extended discussion

This section covers configuration discipline, least privilege, verification, and a worked scenario.

### Trust as configuration

SSO trust lives in configuration files and registration records. A typo or a broad value changes the boundary. A wildcard redirect is one example. An issuer list that accepts any provider is another. Requesting all scopes is a third.

Configuration should be version controlled and reviewed. A change to trust settings deserves the same review as a code change.

### Least privilege applied

An application should accept proof from one issuer and one audience. It should request only needed scopes. An IdP should register only the redirects an application uses. A multi-tenant application maps each tenant to one issuer and one audience.

### Verification checklist

Confirm the issuer is pinned, the audience is exact, the signature key is bound to that issuer, time conditions are checked, request binding is checked, scopes are minimal, redirects are exact, and federation links are current.

### Worked scenario

A company configures an application to accept proof from any issuer in its IdP. A trial tenant is added. Trial users access the application even though policy excludes them. The fix is an application-specific allow list.

### Residual risk

Narrow trust cannot stop a compromised intended issuer. That risk is managed at the IdP. See [[25-IdP-Compromise]].

## Additional depth

The theme of excessive trust in SSO benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Excessive trust widens the set of accepted proof beyond what policy allows. Narrow issuer and audience checks, minimal scopes, and reviewed configuration are the defences.

## References

- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [RFC 9207 OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) - IETF. June 2022. Accessed 2026-11-27.
- [Microsoft Learn: Identity integration checklist](https://learn.microsoft.com/azure/active-directory/develop/identity-platform-integration-checklist) - Microsoft. Accessed 2026-11-27.
