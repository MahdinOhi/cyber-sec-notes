---
title: OIDC SSO Integration
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - openid-connect
  - integration
  - id-token
  - pkce
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Authentication Cheat Sheet
---

# OIDC SSO Integration

> [!info]+ Key idea
>
> Integrating an application with OpenID Connect SSO requires exact redirect registration, PKCE, state and nonce checks, full ID token validation, and a local session created only after validation.

## Why this note exists

This note collects the integration steps for OpenID Connect SSO. It is a practical checklist that ties together the protocol details in [[13-OIDC-for-SSO]].

## Prerequisites

- A local or lab OpenID Provider.
- An application that can act as a relying party.
- A registered client with an exact redirect address.
- Synthetic identities.
- A maintained OpenID Connect library.

## Step-by-step integration

1. Register the client. Record the client identifier and the exact redirect address.
2. Fetch discovery data. Confirm the issuer matches the expected value.
3. Generate a random state and nonce. Store them in the user's session.
4. Build the authorization request. Include `scope=openid`, client identifier, redirect address, state, nonce, and a PKCE challenge.
5. Redirect the browser to the provider.
6. After authentication, receive the code at the redirect address.
7. Compare the returned state with the stored value.
8. Exchange the code at the token endpoint with the verifier and client authentication.
9. Validate the ID token. Check signature, issuer, audience, expiry, nonce, and algorithm.
10. Map the subject to a local account.
11. Create a local session and set a cookie.
12. Log the event with a correlation identifier.

## PKCE details

The client generates a verifier and derives a challenge. It sends the challenge in the request. At the token endpoint it sends the verifier. An attacker who steals the code cannot exchange it.

Current guidance says public clients must use PKCE and authorization servers must support it and mitigate downgrade. The `S256` method is the only method that does not expose the verifier. See RFC 7636 and RFC 9700.

## Validation code

The following function checks an already decoded token. A real client uses a maintained library.

```python
import time

ISS = "https://idp.lab.example"
AUD = "synthetic-app-alpha"

def check(claims: dict, nonce: str) -> bool:
    if claims.get("iss") != ISS:
        return False
    aud = claims.get("aud")
    audience = [aud] if isinstance(aud, str) else list(aud or [])
    if AUD not in audience:
        return False
    if int(time.time()) >= int(claims.get("exp", 0)):
        return False
    return claims.get("nonce") == nonce

print(check({"iss": ISS, "aud": AUD, "exp": int(time.time()) + 60,
             "nonce": "synthetic-nonce-1"}, "synthetic-nonce-1"))
```

Expected output is `True`. A wrong issuer, audience, nonce, or expired token returns `False`. Security considerations: signature validation is still required.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common errors

- A discovery issuer mismatch.
- A redirect address that differs by a trailing slash.
- A missing nonce check.
- A token signed with an unexpected algorithm.
- A key cache that never refreshes.

## Security analysis

A broken redirect check enables token theft. A missing nonce enables replay. A missing audience check enables cross-client access. A token in browser storage enables theft by script.

## Extended integration guidance

### Client registration details

A registration record should contain the client identifier, the exact redirect addresses, the allowed grant types, the allowed scopes, and the client authentication method.

Current guidance says public clients must use PKCE. Authorization servers must support it and mitigate downgrade. A confidential client should also use PKCE. The S256 method is the only one that does not expose the verifier.

A registration with a wildcard redirect address is a vulnerability. A development wildcard must be removed before production.

### Discovery validation

Discovery lets a client avoid hard-coded endpoints. The client fetches a JSON document and reads the endpoints and key set address. It must validate the issuer value.

The issuer in discovery must equal the issuer in every ID token. A mismatch indicates a hostile document or a configuration error. A multi-tenant provider includes a tenant path in the issuer.

Caching matters. Fetch discovery once and cache it. Refresh on an unknown key identifier. A client that fetches on every login creates a dependency on the provider.

### ID token validation in depth

Validation is a sequence of checks.

1. Confirm the token has three parts and a supported algorithm.
2. Select the key by identifier from the cached key set.
3. Verify the signature.
4. Confirm the issuer matches the configured value.
5. Confirm the audience contains the client identifier.
6. Confirm expiry and issue time are acceptable with small leeway.
7. Confirm the nonce matches the stored value.
8. Confirm authentication time and context meet policy.

A token that fails any check is rejected. Decoding is not validation.

### Algorithm confusion

A token header names an algorithm. A naive client may trust it. An attacker can substitute a symmetric algorithm and sign with the public key. The defence is to pin the allowed algorithm at the client.

### Key rotation

The provider publishes a key set with identifiers. A client caches the set. When an unknown key identifier appears, the client refetches once. If the key is still unknown, reject the token.

A cache that never refreshes breaks after rotation. A cache that refetches on every request creates an outage dependency.

### Token storage

An ID token is needed only at login. A client can validate it, extract the subject, and discard it. An access token belongs at a server that calls the API. A refresh token belongs in protected server storage.

A backend-for-frontend pattern keeps tokens at a server and gives the browser an opaque session cookie. This reduces token theft.

### Logout integration

OpenID Connect defines front-channel and back-channel logout. A relying party should implement a logout endpoint and validate the token. A logout at one relying party ends only its session. A global logout starts at the provider.

### Testing checklist

- First login succeeds.
- Second login is silent.
- Wrong state is rejected.
- Wrong nonce is rejected.
- Wrong audience is rejected.
- Expired token is rejected.
- Unknown key triggers one refresh.
- Logout reaches the application.

## Extended discussion

This section covers client registration, discovery, validation, key rotation, and testing.

### Client registration in detail

A registration records the client identifier, exact redirects, allowed grants, allowed scopes, and authentication method. Public clients must use PKCE. Authorization servers must support it and mitigate downgrade. S256 is the only method that does not expose the verifier.

### Discovery validation

Discovery provides endpoints and keys. The issuer in discovery must equal the issuer in tokens. A mismatch fails. Cache discovery and refresh on an unknown key.

### Validation sequence

Confirm three parts and a supported algorithm. Select the key by identifier. Verify the signature. Confirm issuer, audience, expiry, issue time, nonce, authentication time, and context. A failure at any step rejects the token.

### Algorithm confusion

A token header names an algorithm. A naive client trusts it. An attacker substitutes a symmetric algorithm. Pin the allowed algorithm at the client.

### Key rotation

Cache the key set. Refetch once on an unknown identifier. Reject if still unknown. A cache that never refreshes breaks. A cache that refetches every request creates a dependency.

### Testing

Test first login, silent second login, wrong state, wrong nonce, wrong audience, expired token, key refresh, and logout.

## Additional depth

The theme of OIDC SSO integration benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

OIDC SSO integration depends on exact registration, PKCE, state and nonce, full ID token validation, and a session created only after validation.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) - IETF. September 2015. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) - IETF. May 2015. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Learn: OIDC integration](https://learn.microsoft.com/azure/active-directory/develop/v2-protocols-oidc) - Microsoft. Accessed 2026-11-27.
