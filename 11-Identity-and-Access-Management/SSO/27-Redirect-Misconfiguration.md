---
title: Redirect Misconfiguration
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - redirect-uri
  - open-redirect
  - oauth-2.0
  - token-theft
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Authentication Cheat Sheet
---

# Redirect Misconfiguration

> [!info]+ Key idea
>
> A redirect address tells the IdP where to send proof. If it is not matched exactly, an attacker can route a code or assertion to a hostile site. Exact string matching is required.

## Why this note exists

Redirect handling is a small piece of configuration with a large security impact. A wildcard or a prefix comparison can turn a secure login into token theft.

## The role of the redirect address

In an SSO flow the application sends a redirect address to the IdP. The IdP uses it after authentication. The proof travels to that address.

If the IdP accepts any address supplied by the client, an attacker can start a flow with their own address. The victim authenticates. The IdP sends proof to the attacker.

> [!important]+ Exact string matching
>
> RFC 9700 requires exact redirect URI string matching. A registered value must match the requested value exactly. Normalisation, prefix checks, and wildcard matching are not acceptable.

## Attack variants

- Unregistered redirect. The IdP accepts any address.
- Prefix match. The IdP accepts any path under the registered host.
- Wildcard. The IdP accepts a pattern.
- Open redirector in the application. The application itself redirects to an attacker after receiving proof.
- Scheme confusion. A custom scheme is accepted for a confidential client.

## Prefix attack example

A registered address is `https://app.lab.example/callback`. An attacker requests `https://app.lab.example/callback/steal`. A prefix check accepts it. The code is delivered to a path the attacker controls.

Exact matching rejects this. The table below shows the difference.

| Requested value | Prefix check | Exact match |
|---|---|---|
| https://app.lab.example/callback | accept | accept |
| https://app.lab.example/callback/steal | accept | reject |
| https://app.lab.example/callback?x=1 | accept | reject |
| https://evil.example/callback | reject | reject |

## Practical example: exact matching

```python
REGISTERED = "https://app.lab.example/callback"

def allowed(candidate: str) -> bool:
    return candidate == REGISTERED

for value in [REGISTERED, REGISTERED + "/steal", REGISTERED + "?x=1"]:
    print(value, "->", allowed(value))
```

Expected output is `True` only for the registered value. Security considerations: the registered value must be set through a trusted process. Limitations: no URL parsing is used because parsing invites normalisation.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Open redirectors

An application may have an endpoint that redirects to a URL from a query parameter. This is an open redirector. An attacker can use it as the final step of an SSO flow.

The IdP may see a correct redirect address. The application then redirects the browser onward. If proof is in the URL or a fragment, it may leak.

A modern authorization code flow reduces this because the code is exchanged server to server. The application should still avoid open redirects and validate any return address against an allow list.

## State and code injection

A missing state parameter lets an attacker inject a code into a victim's browser. The victim's client exchanges the attacker's code. The attacker then gains access to the victim's account at that client. This is a login CSRF attack.

State binds the response to a browser session. It must be random and single use. See [[07-Browser-Based-SSO]].

## Security analysis

Spoofing: an attacker receives proof meant for the application. Exact matching and state defend.

Tampering: an attacker changes the redirect value. TLS and exact matching defend.

Repudiation: a redirect failure is not logged. Log the requested value and result.

Information disclosure: a code appears in a hostile site's logs. Short-lived single-use codes reduce this.

Denial of service: a flood of bad redirect requests. Rate limit.

Elevation of privilege: a code from another context is accepted. Validate state and audience.

Residual risk includes an application with an open redirector.

## Common mistakes

- Using a wildcard during development and keeping it.
- Comparing only the host.
- Normalising the URL before comparison.
- Omitting state.
- Logging full callback URLs with codes.

## Registration hygiene

A client registration should list exact redirect addresses. A wildcard should never appear in production.

A development environment may use a wildcard for convenience. That value must be removed before go-live. A checklist item prevents this.

A retired application should have its registration removed. An old registration with a valid redirect address is a live risk.

## Open redirectors in detail

An open redirector is an endpoint that sends a user to a URL from a parameter. An attacker can use it as part of a login flow.

If proof travels in a URL, an open redirector can send it to the attacker. A code is short lived and single use, which reduces but does not remove the risk.

A design should validate any return URL against an allow list. A relative path is safer than an arbitrary absolute URL.

## Scheme and host confusion

A custom scheme may be registered for a mobile application. A confidential web client should not accept a custom scheme. An attacker may register a similar scheme on a device.

Host confusion occurs when the IdP compares only part of the address. A host-only match accepts any path and any query on that host. Exact matching prevents this.

## State binding

State is a random value generated by the client before the redirect. It is stored in the user's session. The IdP echoes it back. The client compares the two.

A missing state allows login cross-site request forgery. An attacker can inject a code into a victim's client. The client exchanges it and associates the attacker's account with the victim's session.

State must be random, single use, and checked before the code is exchanged.

## Testing

A lab should verify the following.

1. The registered address is accepted.
2. A path variation is rejected.
3. A query variation is rejected.
4. A different host is rejected.
5. A wrong state value is rejected.
6. An open redirector does not forward proof.

Each test should produce an audit record.

## Extended discussion

This section covers registration hygiene, open redirectors, scheme confusion, and state binding.

### Registration hygiene

A client registration should list exact redirect addresses. A wildcard should never appear in production. A development wildcard must be removed before go-live. A retired application should have its registration removed.

### Open redirectors

An open redirector sends a user to a URL from a parameter. An attacker can use it as the final step of a login flow. A modern code flow reduces the risk because the code is exchanged server to server. The application should still validate any return URL against an allow list.

### Scheme and host confusion

A custom scheme may be registered for a mobile application. A confidential web client should not accept it. Host confusion occurs when the IdP compares only part of the address. Exact matching prevents this.

### State binding

State is a random value generated before the redirect and stored in the session. The IdP echoes it. The client compares them. A missing state allows login cross-site request forgery. State must be random, single use, and checked before the code is exchanged.

### Testing checklist

Confirm that the registered address is accepted, a path variation is rejected, a query variation is rejected, a different host is rejected, and a wrong state is rejected. Each test should produce an audit record.

## Additional depth

The theme of redirect validation benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Redirect misconfiguration lets an attacker route SSO proof to a hostile site. Exact string matching, a random state value, and avoidance of open redirectors are the main defences.

## References

- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) - IETF. October 2012. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Issuer Identification, RFC 9207](https://www.rfc-editor.org/rfc/rfc9207) - IETF. June 2022. Accessed 2026-11-27.
- [OWASP Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [Microsoft Learn: Redirect URI guidance](https://learn.microsoft.com/azure/active-directory/develop/reply-url) - Microsoft. Accessed 2026-11-27.
