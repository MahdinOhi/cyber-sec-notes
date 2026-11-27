---
title: Session Fixation and Hijacking
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - session-fixation
  - session-hijacking
  - cookie-theft
  - token-theft
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OWASP Session Management Cheat Sheet
  - NIST SP 800-63-4
  - RFC 6265 HTTP State Management Mechanism
---

# Session Fixation and Hijacking

> [!info]+ Key idea
>
> Session fixation plants a known identifier before login. Session hijacking steals a valid identifier after login. Rotation defeats fixation; cookie protection and short lifetimes reduce hijacking.

## Why this note exists

An attacker does not need a password to use an SSO session. They need a session identifier. This note explains the two main ways attackers get one and the controls that stop them.

## Session fixation

Session fixation occurs when an attacker sets a session identifier that the victim will use. The attacker knows the value in advance. When the victim authenticates, the application associates that identifier with the victim's account. The attacker then presents the same identifier and gains access.

Fixation works when an application accepts an identifier from a URL, a form, or a cookie set before login and does not change it at authentication.

A typical attack path follows these steps.

1. The attacker obtains a valid session identifier from the application.
2. The attacker induces the victim to visit a link that sets or uses that identifier.
3. The victim authenticates.
4. The application keeps the same identifier and attaches it to the victim's session.
5. The attacker uses the identifier.

The diagram below shows the flow.

```mermaid
sequenceDiagram
  participant A as "Attacker"
  participant V as "Victim browser"
  participant APP as "Application"
  A->>APP: "Obtain session identifier"
  A->>V: "Induce visit with known identifier"
  V->>APP: "Request with planted identifier"
  V->>APP: "Authenticate"
  APP->>APP: "Rotate identifier at login"
  APP->>V: "New session identifier"
  A->>APP: "Present old identifier, rejected"
```

## Defeating fixation

The primary defence is rotation. The application issues a new session identifier at authentication. The old value becomes invalid. An attacker who planted the old value cannot use it.

Additional defences include the following.

- Never accept a session identifier from a URL.
- Reject a cookie that has no matching server-side session at login.
- Rotate again on step-up and at intervals.
- Treat a presentation of an old identifier as a replay and end the session.

Rotation must happen in every login path. A team that rotates in the standard flow but forgets a callback flow leaves a gap.

## Session hijacking

Session hijacking occurs when an attacker steals a valid identifier after login. The attacker then acts as the user.

Common theft methods include the following.

- Cross-site scripting reads a cookie that is not HttpOnly.
- Malware reads browser storage.
- An attacker on an unencrypted network captures a cookie without Secure.
- A token appears in a log or an error message.
- A referrer header leaks a URL containing a session identifier.

The diagram below shows a theft path across two applications.

```mermaid
flowchart TD
  A["Attacker steals App A cookie"] -->|"replay"| APP["Application A"]
  A -->|"use IdP session"| IDP["IdP"]
  IDP -->|"silent proof"| APP2["Application B"]
  APP2 -->|"new session for attacker"| A
```

## Defences against hijacking

- Set Secure and HttpOnly on session cookies.
- Use SameSite to reduce cross-site request forgery.
- Keep session identifiers opaque and out of URLs.
- Filter tokens from logs and error messages.
- Use short idle timeouts.
- Bind a session to properties such as device where practical.
- Require step-up authentication for sensitive actions.
- Detect unusual use of a session, such as a sudden change of address.

Sender-constrained tokens reduce theft value. DPoP and mutual TLS bind a token to a client key. See the OAuth 2.0 category of this domain.

## Detection

A fixed or stolen session has detectable signs.

- The same identifier appears from two different addresses at once.
- A session changes user agent or location abruptly.
- A session identifier is presented after it was rotated.
- A login is followed by a rapid access to many applications.

A detection rule should produce an alert and step-up challenge rather than an immediate block where possible.

## Practical example: rotation check

The following Python function illustrates rotation logic.

```python
def rotate_session(store: dict, old_id: str, subject: str) -> str:
    import secrets
    new_id = secrets.token_urlsafe(32)
    if old_id in store:
        store[old_id]["state"] = "invalid"
    store[new_id] = {"subject": subject, "state": "active"}
    return new_id

store = {"planted-id": {"subject": None, "state": "active"}}
new = rotate_session(store, "planted-id", "synthetic-user-07")
print("old state:", store["planted-id"]["state"])
print("new length:", len(new))
```

Expected output shows the old state as `invalid` and a new identifier length around 43. Security considerations: a real store uses a transaction. Limitations: no cookie is set.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Security analysis

Spoofing: an attacker uses a planted or stolen identifier. Rotation and cookie flags defend.

Tampering: an attacker changes a cookie value. Opaque identifiers defend.

Repudiation: a session theft is not logged. Log session use with a correlation identifier.

Information disclosure: an identifier appears in a URL or log. Filter and avoid URLs.

Denial of service: an attacker triggers rotation repeatedly. Rate limit.

Elevation of privilege: a stolen session of an administrator. Step-up and short timeouts help.

Residual risk includes endpoint malware. No web control removes it.

## Common mistakes

- Accepting a session identifier from a query string.
- Skipping rotation after login.
- Setting HttpOnly on only some cookies.
- Logging full callback URLs.
- Using long-lived sessions for privileged access.
- Ignoring replay of an old identifier.

## Fixation in SSO flows

SSO has extra fixation surfaces. A callback URL may contain a session reference. A state value may be used as a session identifier. An IdP may accept a pre-set cookie.

A safe flow rotates the identifier at every authentication event. The IdP rotates its session identifier. Each application rotates its identifier after it validates proof.

A request that presents an old identifier after rotation should be treated as replay. The application should end the affected session and log the event.

## Hijacking across applications

A stolen application cookie affects one application. A stolen IdP cookie can affect all applications because the attacker can obtain silent proof for each one.

This is why the IdP cookie deserves the strongest protection. It should be Secure, HttpOnly, host-only, and short lived. Step-up authentication should be required for sensitive actions even when an IdP session exists.

## Token theft

A bearer token can be used by anyone who holds it. An access token in browser storage is exposed to scripts. A token in a log is exposed to anyone with log access.

A design should keep tokens server side. It should filter logs. It should use short lifetimes and sender-constrained tokens where supported.

Current OAuth guidance says refresh tokens for public clients must be sender-constrained or rotated. DPoP and mutual TLS bind a token to a client key. See the OAuth 2.0 category of this domain.

## Detection rules

Useful detection signals include the following.

- Two addresses use the same identifier at once.
- A session changes device or location abruptly.
- A rotated identifier is presented again.
- Many applications are reached in a short interval.
- A sensitive action follows a login from an unusual context.

A rule should challenge rather than block where possible. A step-up prompt verifies the user without denying legitimate work.

## Recovery after theft

When theft is confirmed, revoke the session, end all sessions for the subject, rotate tokens, and require reauthentication. Review logs for actions taken during the window. See [[22-Session-Revocation]].

## Testing

A lab should verify the following.

1. A planted identifier is rejected or rotated at login.
2. A cookie cannot be read by script when HttpOnly is set.
3. A cookie is not sent over HTTP when Secure is set.
4. A replayed old identifier fails.
5. A token in a log is filtered.

Use synthetic identifiers only. Never paste a real cookie into a note.

## Attack prerequisites

A fixation attack needs the application to accept a pre-set identifier. This happens when a URL parameter is accepted or a cookie is set before login and kept.

A hijacking attack needs a way to read or capture the identifier. Cross-site scripting, malware, network interception, and log leakage are common sources.

An attacker cannot use a random identifier they do not know. This is why entropy in generation matters.

## Impact in an SSO estate

A stolen application cookie affects one application. A stolen IdP cookie can reach many applications through silent sign-on.

An attacker with an IdP cookie can request proof for any registered application. Each application sees a valid token. Validation passes because the IdP is legitimate.

This is why IdP cookie protection is the highest priority. Short idle timeouts and step-up for sensitive actions reduce the damage.

## Sender-constrained tokens

A bearer token is usable by anyone who holds it. A sender-constrained token is usable only by the client that holds a related key.

DPoP, defined in RFC 9449, binds a token to a public key through a proof sent with each request. Mutual TLS, described in RFC 8705, binds a token to a client certificate.

These mechanisms reduce the value of a stolen token. They add complexity and are most useful for APIs. See the OAuth 2.0 category of this domain.

## Cross-site scripting defenses

HttpOnly prevents a script from reading a session cookie. A content security policy reduces the chance of a script running at all. Input validation and output encoding reduce the chance of injection.

A script may still call endpoints as the user because the browser sends the cookie. Sensitive actions should require a fresh confirmation or token.

## Detection and response

A detection rule should watch for simultaneous use from different addresses, abrupt changes in device or location, replay of rotated identifiers, and rapid access to many applications.

A response should end the affected session, revoke tokens, and require reauthentication. It should review actions taken during the window. See [[22-Session-Revocation]].

## Detailed STRIDE review

Spoofing: an attacker uses a planted or stolen identifier. Rotation, entropy, and cookie flags defend.

Tampering: an attacker changes a cookie value. Opaque identifiers defend.

Repudiation: a theft is not logged. Log session use with a correlation identifier.

Information disclosure: an identifier appears in a URL or log. Avoid URLs and filter logs.

Denial of service: an attacker triggers rotation repeatedly. Rate limit.

Elevation of privilege: a stolen administrator session. Step-up and short timeouts help.

Residual risk includes endpoint malware.

## Deep dive: attacker techniques

### Fixation setup

A fixation attack needs the application to accept a pre-set identifier. A URL parameter is a common source. A cookie set before login and kept afterwards is another.

The attacker obtains a valid identifier, induces the victim to use it, and waits for authentication. The application then associates the known value with the victim.

### Rotation as the defence

Rotation issues a new identifier at authentication. The old value becomes invalid. An attacker who planted it cannot use it.

Rotation must happen in every login path. A hidden callback flow that skips rotation is a gap.

### Hijacking sources

Cross-site scripting reads a cookie without HttpOnly. Malware reads browser storage. An insecure cookie is captured on the network. A token appears in a log. A URL leaks through history or referrer headers.

### Bearer tokens

A bearer token is usable by whoever holds it. Sender-constrained tokens reduce this. DPoP and mutual TLS bind a token to a client key. See the OAuth 2.0 category.

### Detection

Signals include simultaneous use from different addresses, abrupt location changes, replay of rotated identifiers, and rapid access to many applications.

### Response

End the affected session, revoke tokens, require reauthentication, and review actions during the window. See [[22-Session-Revocation]].

### Testing

A lab should confirm that a planted identifier is rejected, that script cannot read an HttpOnly cookie, that a replayed identifier fails, and that logs are filtered.

## Additional depth

The theme of session fixation and hijacking defences benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Session fixation plants an identifier before login. Session hijacking steals one after login. Rotation defeats fixation. Cookie attributes, short timeouts, and step-up reduce hijacking. Detection completes the defence.

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [RFC 6265 HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) - IETF. April 2011. Accessed 2026-11-27.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
