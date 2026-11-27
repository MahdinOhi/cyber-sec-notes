---
title: Session Cookies
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - cookies
  - session-cookie
  - samesite
  - httponly
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6265 HTTP State Management Mechanism
  - OWASP Session Management Cheat Sheet
  - MDN Web Docs Set-Cookie
---

# Session Cookies

> [!info]+ Key idea
>
> Session cookies carry the identifier that links a browser to a server-side session. Their attributes decide when the browser sends them and who can read them. Wrong attributes turn a convenient mechanism into a theft path.

## Why this note exists

Cookies are the transport for SSO sessions. A correct protocol design can still fail because of a cookie attribute. This note explains each attribute in plain language and shows how cookies create the session boundary.

## What a cookie is

A cookie is a small piece of data that a server asks a browser to store. The browser sends it back with later requests to the same domain. In SSO the cookie usually holds an opaque session identifier, not the session data itself.

RFC 6265 defines the HTTP cookie mechanism. A server sets a cookie with a `Set-Cookie` response header. The browser stores it according to its attributes.

## Key attributes

A typical session cookie header looks like this.

```http
Set-Cookie: session=synthetic-random-identifier; Path=/app; Secure; HttpOnly; SameSite=Lax
```

The attributes have the following meaning.

- `session=...` is the name and value. The value is opaque.
- `Path=/app` limits which paths receive the cookie.
- `Secure` means the browser sends the cookie only over HTTPS.
- `HttpOnly` means JavaScript cannot read the cookie.
- `SameSite=Lax` limits cross-site sending while allowing top-level navigation.

Other attributes exist. `Domain` widens the scope to a parent domain. `Max-Age` and `Expires` set a persistent lifetime. `SameSite=None` allows cross-site sending and requires `Secure`.

> [!warning]+ Keep the cookie opaque
>
> A cookie must not contain personal data, roles, or tokens in readable form. A readable cookie leaks information to browser tools and logs. Store only a random identifier.

## SameSite in detail

SameSite controls whether a browser attaches a cookie to cross-site requests.

- Strict withholds the cookie on all cross-site requests. Strong against cross-site request forgery but may break login redirects.
- Lax sends the cookie on top-level navigations using a safe method. It works for most SSO flows.
- None sends the cookie on all cross-site requests. It must be Secure. It increases exposure to cross-site request forgery.

A flow that crosses sites should be tested with the chosen value. A value that is too strict produces a silent login failure. A value that is too loose creates risk.

## Session boundary diagram

Cookies are scoped to domains. The browser does not send an IdP cookie to an application. This separation creates the two-session model.

```mermaid
flowchart LR
  B["Browser"] -->|"IdP domain cookie"| IDP["IdP session"]
  B -->|"App A domain cookie"| A["Application A session"]
  B -->|"App B domain cookie"| C["Application B session"]
```

The diagram shows why logging out of one application does not log out the others. Each cookie belongs to a different domain.

## Cookie theft and defences

An attacker may steal a cookie through cross-site scripting, malware, or network interception.

Cross-site scripting can read a cookie if HttpOnly is absent. With HttpOnly, script cannot read it, but the browser still sends it. An attacker may still call endpoints as the user.

Network interception is prevented by TLS and the Secure attribute. A cookie without Secure may be sent over HTTP and captured.

Malware on the endpoint can read browser storage. No cookie attribute protects against full endpoint compromise. Short lifetimes and step-up reduce the damage.

## Cookie rotation

Rotation replaces the identifier after a security event. The most important event is authentication. An attacker who planted an identifier before login must not be able to use it afterwards.

Rotation also happens on step-up and at intervals. A rotated identifier invalidates the old one. A request with the old identifier should be treated as a replay and rejected.

## Practical example: inspecting cookies

A learner can observe cookies in browser developer tools. The following JavaScript runs in the browser console and lists cookie metadata for the current site. It shows only names and attributes, never values in a note.

```javascript
const cookies = document.cookie.split(";").map((item) => item.trim());
console.log("Cookie names visible to script:", cookies.map((c) => c.split("=")[0]));
console.log("Note: HttpOnly cookies are not visible here by design.");
```

Purpose: the snippet shows which cookies JavaScript can read. Prerequisites: a browser and a lab application. Dependencies: none.

Expected output lists cookie names that are not HttpOnly. A session cookie with HttpOnly will not appear. That absence is a security feature. Security considerations: do not paste real cookie values into notes. Limitations: the snippet cannot show attributes such as Secure or SameSite. Those appear in developer tools.

> [!note]+ Code validation status
>
> The snippet is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Security analysis

Spoofing: an attacker uses a stolen identifier. Rotation and short lifetimes help.

Tampering: an attacker changes a client-side cookie. Opaque identifiers or signatures defend.

Repudiation: a session action is not logged. Log a hash of the identifier.

Information disclosure: a cookie contains data. Keep it opaque.

Denial of service: a flood of session ids. Rate limit creation.

Elevation of privilege: a broad Domain attribute lets a subdomain read the cookie. Scope the cookie narrowly.

Residual risk includes endpoint malware. No attribute removes that.

## Common mistakes

- Omitting HttpOnly on a session cookie.
- Scoping the cookie to a shared parent domain.
- Using SameSite=None without Secure.
- Putting a JWT or role list in a readable cookie.
- Keeping the pre-login identifier after authentication.
- Never clearing the cookie on logout.

## Cookies in the SSO flow

Several cookies appear during a login. The IdP session cookie records authentication. The application session cookie records acceptance. A temporary binding cookie may carry a state reference. A consent cookie may record a decision.

Each cookie is scoped to its own domain. The browser enforces separation. An application cannot read the IdP cookie.

A temporary binding cookie often holds only an opaque reference. The real state lives in server storage. This avoids trusting the browser with the decision.

## Cookie attributes in detail

The Domain attribute widens scope. A cookie set for example.lab is sent to every subdomain. A compromised subdomain can then read it if HttpOnly is absent. Prefer a host-only cookie with no Domain attribute.

The Path attribute limits which paths receive the cookie. It is not a security boundary against a hostile script on the same host.

Max-Age and Expires create persistent cookies. A session cookie without these is removed when the browser closes. A persistent session cookie survives a restart and is useful for remembered sign-in but increases exposure.

Prefixes such as __Secure- and __Host- enforce stricter rules in modern browsers. A team can use them where the deployment supports them.

## Cross-site request forgery

A browser attaches cookies to requests from other sites unless SameSite prevents it. An attacker can cause a request that changes state using the victim's session.

SameSite=Lax blocks many such requests while allowing top-level navigation. A state parameter in the SSO flow adds another layer. A sensitive state-changing action should require a token or a fresh confirmation.

## Cookie inspection in a lab

A learner can use browser developer tools to inspect cookies. The table below summarises what to check.

| Field | Expected value |
|---|---|
| Secure | Yes |
| HttpOnly | Yes for session cookies |
| SameSite | Lax or Strict where flow allows |
| Domain | Exact host |
| Path | Application path |
| Expires | Session or bounded |

A mismatch is a common cause of login failures. A cookie set without Secure on a staging server may be carried into production with the flag missing.

## Cookie replacement and rotation

Rotation replaces the identifier. The server must invalidate the old value. A request with the old value should be treated as a replay.

Logout should clear the cookie by setting an expired value. Server-side state should also be removed. Clearing the cookie alone is not enough because an attacker may have a copy.

## Cookie scope and the same-origin policy

The browser sends a cookie only to the domain and path for which it is set. This is the same-origin policy applied to cookies. It creates the boundary between the IdP and each application.

A cookie with a broad Domain attribute is sent to every subdomain. A vulnerable subdomain can then be used to read or influence the session. Host-only cookies are safer.

A path limit is convenient but is not a strong security boundary. A script on the same host can often reach other paths.

## Persistent versus session cookies

A cookie without Max-Age or Expires is a session cookie. The browser removes it when the session ends. This is appropriate for high-value sessions.

A persistent cookie survives a browser restart. It supports a remembered sign-in experience. It also extends the window in which a stolen cookie is useful.

A design should choose based on sensitivity. A privileged portal should not use a persistent cookie by default.

## Cookie prefixes

Modern browsers support prefixes that enforce attributes. A name beginning with __Secure- requires Secure and an HTTPS origin. A name beginning with __Host- additionally requires a host-only cookie with path slash.

These prefixes prevent a subdomain or an insecure page from setting a protected cookie. A team can use them where supported.

## Cookie handling in logout

Logout must clear the cookie and destroy the server record. Clearing the cookie alone is insufficient because a stolen copy remains usable until the record ends.

A logout response sets the cookie with an expired value. The browser then removes it. A back-channel logout may not reach the browser, so the application must also invalidate the record.

## Cookies and cross-site request forgery

A browser attaches cookies to cross-site requests unless SameSite prevents it. An attacker can cause a state-changing request using the victim's session.

SameSite=Lax blocks many such requests while allowing top-level navigation. A state parameter in the SSO flow adds another defence. A sensitive action should require a fresh token or confirmation.

## Detailed STRIDE review

Spoofing: an attacker uses a stolen cookie. Secure, HttpOnly, and short lifetimes reduce this.

Tampering: an attacker changes a client-side value. Opaque identifiers defend.

Repudiation: a session action is not logged. Log a hash of the identifier.

Information disclosure: a readable cookie leaks data. Keep it opaque.

Denial of service: a flood of session ids. Rate limit creation.

Elevation of privilege: a broad Domain attribute exposes the cookie to a subdomain. Scope narrowly.

Residual risk includes endpoint malware, which no attribute prevents.

## Deep dive: cookie mechanics

### RFC 6265 basics

A cookie is a name-value pair with attributes. The server sets it with a Set-Cookie header. The browser stores it and sends it with matching requests.

The Domain attribute controls which hosts receive the cookie. The Path attribute controls which paths. A host-only cookie is scoped to one host and is safer.

### Security attributes

Secure prevents sending over HTTP. HttpOnly prevents script access. SameSite limits cross-site sending. Together they reduce theft and cross-site request forgery.

A cookie with SameSite=None must be Secure. A cookie with SameSite=Strict may break a redirect flow. Test before choosing.

### Prefixes

The __Secure- prefix requires Secure and HTTPS. The __Host- prefix additionally requires a host-only cookie with path slash. These prevent a subdomain or insecure page from setting a protected cookie.

### Persistent cookies

A cookie without Max-Age or Expires is a session cookie. The browser removes it when the browser closes. A persistent cookie survives restart.

A high-value session should not be persistent. A low-risk remembered sign-in may be.

### Cookies in logout

Logout must clear the cookie and destroy the server record. Clearing only the cookie leaves a stolen copy usable. Destroying only the record leaves a cookie that points nowhere.

### Cookies and the session boundary

The IdP cookie is scoped to the IdP host. Application cookies are scoped to their hosts. The browser enforces separation. This is why an application cannot read the IdP session.

### Inspection

A learner should inspect cookies in browser developer tools. Check Secure, HttpOnly, SameSite, Domain, Path, and expiry. A mismatch is a common cause of login failures.

## Additional depth

The theme of session cookie attributes benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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


## Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

Session cookies carry opaque identifiers between browser and server. Secure, HttpOnly, and SameSite are the core attributes. Cookie scoping creates the boundary between IdP and application sessions. Rotation and short lifetimes limit theft.

## References

- [RFC 6265 HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) - IETF. April 2011. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/docs/Web/HTTP/Headers/Set-Cookie) - Mozilla. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [Microsoft Learn: SameSite cookie changes](https://learn.microsoft.com/aspnet/core/security/samesite) - Microsoft. Accessed 2026-11-27.
