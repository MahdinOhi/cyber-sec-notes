---
title: Token and Session Theft
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - token-theft
  - session-theft
  - bearer-token
  - dpop
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Authentication Cheat Sheet
---

# Token and Session Theft

> [!info]+ Key idea
>
> Tokens and session cookies are bearer credentials. Anyone who holds one can use it until it expires or is revoked. Theft is therefore a direct path to account access.

## Why this note exists

An attacker who steals a password faces MFA. An attacker who steals an active session may not. This note explains how tokens and cookies are stolen and how the damage is limited.

## What is stolen

Several artifacts have value.

- An IdP session cookie. It can produce silent proof for many applications.
- An application session cookie. It grants access to one application.
- An access token. It authorizes API calls.
- A refresh token. It can produce new access tokens.
- An ID token. It proves an authentication event, though it is usually short lived.

## Theft paths

- Cross-site scripting reads a cookie without HttpOnly.
- Malware reads browser storage or memory.
- A token appears in a log or an error message.
- A token is placed in a URL and leaks through history or referrer headers.
- A network attacker captures an insecure cookie.
- A browser extension reads storage.

## Bearer token properties

A bearer token is usable by whoever presents it. The server does not check who the presenter is. This is why an access token must be protected in transit and at rest.

Bearer tokens are defined in RFC 6750. TLS protects them in transit. Secure storage protects them at rest. Short lifetime limits the damage of theft.

## Sender-constrained tokens

A sender-constrained token is usable only by the holder of a key. Two mechanisms are common.

DPoP, defined in RFC 9449, binds a token to a public key. The client sends a proof with each request. A stolen token without the key cannot be used.

Mutual TLS, described in RFC 8705, binds a token to a client certificate. The TLS connection proves possession of the private key.

These mechanisms are most valuable for APIs. See the OAuth 2.0 category of this domain.

## Refresh token risk

A refresh token often lives longer than an access token. A stolen refresh token can produce many access tokens. Current guidance says refresh tokens for public clients must be sender-constrained or rotated.

Rotation replaces a refresh token on each use. An old token presented again signals theft. The server then revokes the family.

## Diagram of theft and use

```mermaid
flowchart TD
  A["Attacker steals token or cookie"] -->|"present to"| APP["Application or API"]
  APP -->|"validation passes"| ACCESS["Access granted"]
  A -->|"use IdP cookie"| IDP["IdP"]
  IDP -->|"silent proof"| APP2["Other applications"]
```

## Detection

Useful signals include simultaneous use from different addresses, abrupt location change, rapid access to many applications, and replay of a rotated token.

A response should end the affected session, revoke tokens, and require reauthentication. See [[22-Session-Revocation]].

## Security analysis

Spoofing: an attacker uses a stolen artifact. Short lifetimes and sender constraints help.

Tampering: an attacker changes a token. Signature validation detects it.

Repudiation: a theft is not logged. Log use with a correlation identifier.

Information disclosure: a token appears in a log. Filter logs and avoid URLs.

Denial of service: an attacker floods validation. Rate limit.

Elevation of privilege: a stolen privileged session. Step-up reduces it.

Residual risk includes endpoint malware. No protocol fully protects a compromised device.

## Practical example: checking log filtering

```python
SENSITIVE = ("authorization:", "bearer ", "id_token=", "code=")

def safe_line(line: str) -> bool:
    lower = line.lower()
    return not any(token in lower for token in SENSITIVE)

for line in ["GET /dashboard 200", "Authorization: Bearer synthetic-value"]:
    print(safe_line(line), "|", line[:24])
```

Expected output shows `True` for the safe line and `False` for the header line. Security considerations: a real logger uses structured filtering. Limitations: the list is incomplete.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Storage locations and risks

Where a token is stored decides who can read it.

A server-side session store is the safest place. The browser holds only an opaque cookie. A script cannot read an HttpOnly cookie.

Browser local storage is readable by any script on the origin. A cross-site scripting flaw yields every token stored there.

A browser memory variable is less persistent but still readable by scripts. A refresh token in memory disappears on reload, which hurts user experience.

A log file is readable by operations staff and by anyone who breaches the logging system. Tokens must be filtered.

## Token lifetime trade-off

A short lifetime reduces theft value. A long lifetime reduces user prompts.

Access tokens are usually short lived. Refresh tokens last longer and are rotated. Sessions have idle and absolute timeouts.

A design should choose lifetimes from risk. A privileged API should use short tokens and sender constraints.

## Sender constraint adoption

DPoP binds a token to a key. The client proves possession on each request. A stolen token without the key fails.

Mutual TLS binds a token to a certificate. The TLS handshake proves possession.

Both mechanisms require client support. A design should adopt them for high-value APIs first. See the OAuth 2.0 category of this domain.

## Detection and response details

A detection rule should watch for simultaneous use, location changes, and replay.

On confirmation, the response should end the affected session, revoke tokens, rotate keys if needed, and require reauthentication. Logs should be reviewed for actions during the window.

## Real-world scenario

An attacker injects a script into a web application and reads access tokens from local storage. They call APIs from their own machine. The API sees a valid token and serves requests.

A backend-for-frontend pattern would have kept the tokens on a server. The browser would hold only a session cookie. The script could call endpoints but could not read the token.

## Extended discussion

This section covers storage locations, lifetime trade-offs, sender constraints, and worked scenario.

### Storage locations

A server-side session store is safest. The browser holds only an opaque cookie. Browser local storage is readable by any script on the origin. A script can read tokens from memory. A log file is readable by operations staff and by attackers.

A backend-for-frontend pattern keeps tokens at a server. The browser receives an opaque session cookie. This reduces theft.

### Lifetime trade-offs

A short lifetime reduces theft value. A long lifetime reduces prompts. Access tokens are usually short. Refresh tokens last longer and are rotated. Sessions have idle and absolute timeouts. A design should choose from risk.

### Sender constraints

DPoP binds a token to a key and sends proof with each request. Mutual TLS binds a token to a client certificate. A stolen token without the key fails. These mechanisms are most valuable for APIs.

### Worked scenario

An attacker injects a script and reads access tokens from local storage. They call APIs from their own machine. The API sees a valid token and serves requests. A backend-for-frontend pattern would have kept the tokens on a server.

### Detection and response

Watch for simultaneous use, location changes, and replay. On confirmation, end the session, revoke tokens, rotate keys if needed, and require reauthentication. Review logs for actions during the window.

## Additional depth

The theme of token and session theft benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Token and session theft bypasses passwords. Protect cookies with attributes, keep tokens server side, use short lifetimes, and apply sender constraints where supported.

## References

- [Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) - IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Demonstrating Proof of Possession, RFC 9449](https://www.rfc-editor.org/rfc/rfc9449) - IETF. September 2023. Accessed 2026-11-27.
- [Mutual TLS Client Certificate Bound Access Tokens, RFC 8705](https://www.rfc-editor.org/rfc/rfc8705) - IETF. February 2020. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [RFC 6265 HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) - IETF. April 2011. Accessed 2026-11-27.
