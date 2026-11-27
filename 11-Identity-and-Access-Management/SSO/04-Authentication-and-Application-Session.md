---
title: Authentication and Application Session
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - sessions
  - authentication-session
  - application-session
  - session-binding
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Session Management Cheat Sheet
  - OpenID Connect Core 1.0
---

# Authentication and Application Session

> [!info]+ Key idea
>
> SSO creates two different sessions. The IdP session records that the user authenticated. The application session records that the application accepted that authentication. They have different owners, cookies, and timeouts.

## Why this note exists

Many SSO failures are session failures. A user logs out and can still enter an application. A user signs into one application and expects the next application to know them. An administrator disables an account and access continues for hours. All of these come from confusion between the authentication session and the application session.

This note separates the two. It describes their lifecycles, their storage, and the way they relate. It explains why the boundary between them is a security control rather than an implementation detail.

## The two-session model

An authentication session, often called the IdP session, exists between the browser and the identity provider. It begins when the IdP successfully authenticates the user. It ends when it expires or when logout removes it.

An application session exists between the browser and one application. It begins when that application validates proof from the IdP and creates a local session record. It ends when it expires or when the application destroys it.

The two sessions are independent in storage. The IdP cookie is scoped to the IdP domain. Each application cookie is scoped to its own domain. A browser enforces this separation using the same-origin policy and cookie rules.

The diagram below shows the boundary. The two application sessions depend on the IdP session at creation time. After creation they run on their own.

```mermaid
flowchart LR
  BR["Browser"] -->|"IdP session cookie"| IDP["Authentication session"]
  BR -->|"App A session cookie"| APP1["Application A session"]
  BR -->|"App B session cookie"| APP2["Application B session"]
  IDP -->|"signed proof at creation"| APP1
  IDP -->|"signed proof at creation"| APP2
```

> [!important]+ The boundary is a trust decision
>
> An application session is proof that the application accepted an authentication at some moment. It is not a live connection to the IdP. The IdP may no longer consider the user signed in while the application still does. See [[23-Logout-Propagation]].

## Lifecycle of the IdP session

The IdP session follows a clear sequence.

1. The user arrives at the IdP without a valid session cookie.
2. The IdP authenticates the user with the required factors.
3. The IdP creates a session record with a subject, an authentication time, a method, and an expiry.
4. The IdP sets a cookie containing a random session identifier. The cookie carries Secure, HttpOnly, and an appropriate SameSite value.
5. On later requests the browser sends the cookie. The IdP looks up the session and decides whether to prompt again.
6. The session expires after an idle or absolute timeout, or it is destroyed by logout.

The session record should not contain the raw cookie value. It should contain a hash or an opaque identifier that can be looked up safely. A database breach should not hand an attacker live session identifiers.

Idle timeout ends a session after a period of inactivity. Absolute timeout ends a session at a fixed time after creation, no matter how active the user is. NIST SP 800-63-4 discusses these patterns for digital identity. A good design uses both.

## Lifecycle of the application session

The application session follows a parallel but separate sequence.

1. The application receives proof from the IdP through the browser.
2. The application validates the proof. It checks signature, issuer, audience, time window, and request binding.
3. On success the application creates a local session record. The record stores a subject identifier, the authentication time, the authentication method, and a local expiry.
4. The application sets a cookie scoped to its own domain.
5. On later requests the application reads its cookie and looks up the local record.
6. The session ends on timeout, logout, or administrative revocation.

The application must not treat an ID token or assertion as its session store. Tokens are evidence presented at creation time. A signed token may be short lived and may not be updated when the user's privileges change. A local session record lets the application enforce its own policy and revoke access.

## Binding the two sessions

Binding means recording which IdP authentication event created an application session. A useful application session record contains the issuer, the subject identifier, the authentication time, the authentication method, and the identifier of the assertion or token.

Binding enables three behaviours.

- Step-up. The application can compare the recorded method with the method required for a sensitive action. If the session used only a password, the application requests a fresh MFA authentication.
- Revocation. When an administrator disables a user, the application can find every local session bound to that subject.
- Audit. An investigator can connect an application action to the IdP authentication event that enabled it.

Without binding, an application knows only that some authentication happened. It cannot answer basic questions during an incident.

## Session identifiers

A session identifier must be unpredictable. It should be generated by a cryptographically secure random source with at least 128 bits of entropy. A sequential number or a value derived from a username is unsafe.

The identifier travels in a cookie. The cookie should have the following properties.

- Secure, so the browser sends it only over HTTPS.
- HttpOnly, so JavaScript cannot read it. This limits the effect of cross-site scripting.
- SameSite set to Lax or Strict where the application flow allows it. This limits cross-site request forgery.
- A path scoped to the application.
- No sensitive data encoded inside the value.

The server should rotate the session identifier after authentication. Without rotation, an attacker who planted a known identifier before login can reuse it afterwards. This is session fixation. See [[24-Session-Fixation-and-Hijacking]] and [[20-Session-Cookies]].

## Timeout coordination

IdP and application timeouts must be coordinated. Three patterns appear in practice.

1. The IdP timeout is longer than the application timeout. When the application session expires, a redirect to the IdP returns proof silently. This is common and gives a smooth experience.
2. The IdP timeout is shorter than the application timeout. The user can keep working in an application after the IdP session ended. This surprises users and weakens logout.
3. The timeouts are equal. Both end together. This is predictable but causes more prompts.

A design should choose deliberately and document the choice. A high-value application should use shorter timeouts than a low-value one. See [[21-Timeout-Policy]].

## Security analysis

The main assets are the two session identifiers and the records behind them. Threats differ by session.

For the IdP session, an attacker may steal the cookie through cross-site scripting, malware, or a network position. HttpOnly and Secure reduce this risk. MFA at risky moments reduces the value of a stolen session.

For the application session, an attacker may steal the cookie or fix it before login. Rotation at login defeats fixation. SameSite and anti-CSRF tokens defeat cross-site request forgery.

A third threat is mismatch. If the application session outlives the IdP session and logout does not propagate, the user believes they are logged out while the application remains open. This is one of the most common SSO complaints. See [[29-Logout-Failures]].

A fourth threat is stale authorization. If the application stores roles in the session and the roles change at the IdP, the application keeps the old roles until the session ends. A design should either keep sessions short or re-check authorization at sensitive actions.

Residual risk remains because sessions are bearer credentials. Anyone who holds a valid identifier can use it. Sender-constrained tokens and device binding reduce this but add complexity.

## Practical example: an application session record

The following JSON shows a synthetic session record. It contains no secret value and no real personal data.

```json
{
  "session_id_hash": "sha256-of-random-identifier",
  "subject": "synthetic-user-07",
  "issuer": "https://idp.lab.example/realms/cyberlab",
  "auth_time": "2026-11-27T09:15:00Z",
  "auth_method": "pwd-plus-totp",
  "assertion_id": "synthetic-assertion-4417",
  "created_at": "2026-11-27T09:15:05Z",
  "idle_expires_at": "2026-11-27T09:45:05Z",
  "absolute_expires_at": "2026-11-27T17:15:05Z"
}
```

Purpose: the record binds the local session to the IdP authentication event. Prerequisites: a local lab application with a session store. Dependencies: none. All values are synthetic.

A small Python function can decide whether a session is still valid. It uses the standard library only.

```python
import json
import os
from datetime import datetime, timezone

def parse(value: str) -> datetime:
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

with open(os.environ["LAB_SESSION_RECORD"], encoding="utf-8") as handle:
    session = json.load(handle)

now = datetime.now(timezone.utc)
idle_valid = now < parse(session["idle_expires_at"])
absolute_valid = now < parse(session["absolute_expires_at"])
print("session valid:", idle_valid and absolute_valid)
```

The function parses timestamps and compares them with the current time. Expected output is `session valid: True` for a recently created record. If the record is older than the idle expiry, the output is `session valid: False`. If the file is missing, Python raises `FileNotFoundError`. If a timestamp is malformed, the parser raises a value error.

Security considerations: the record stores a hash of the session identifier, not the identifier itself. The code does not validate a token; that happens before the record is created. Limitations: the example ignores clock skew and does not touch the session store.

> [!note]+ Code validation status
>
> The code is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Using the ID token as the application session cookie.
- Creating the application session before validating the assertion.
- Keeping the same session identifier before and after login.
- Extending idle expiry on every request without an absolute limit.
- Storing the raw cookie value in the session database.
- Forgetting to destroy application sessions during logout.
- Treating a federated login as a fresh authentication for a sensitive action.

## Session storage designs

Applications choose where to keep the session record. The choice affects security and scale.

Server-side sessions store only a random identifier in the cookie. The record lives in memory or a database. This gives strong revocation because deleting the record ends the session immediately. It requires shared storage when several application servers exist.

Client-side sessions store the whole state in a signed or encrypted cookie. This scales without shared storage. Revocation is harder because a stolen cookie stays valid until expiry. A design that uses client-side state must include a short lifetime and a server-side revocation list if logout matters.

Signed tokens used as sessions are a third pattern. A JWT held by the browser presents claims on every request. Validation must check signature, issuer, audience, and expiry on every request. Revocation requires a deny list because a JWT cannot be recalled. See [[28-Token-and-Session-Theft]].

For SSO, server-side sessions are usually the safest default. They make logout and administrative revocation practical.

## Rotation and renewal

Rotation replaces a session identifier with a new one while keeping the same session record. It happens at authentication and at intervals during a long session. Rotation limits the window in which a stolen identifier is useful.

Renewal extends an expiry. Idle renewal resets the idle timer on activity. Absolute renewal does not exist by design; the absolute ceiling stays fixed. A system that resets both timers on every request can keep a session alive forever.

A careful implementation rotates on login, on step-up, and at a fixed interval. It uses a single-use ticket when renewing across a redirect. If the old identifier is presented after rotation, the application treats it as a replay and ends the session.

## Coordinating logout across both sessions

Logout touches both sessions in a specific order.

1. The user requests logout at an application or at the IdP.
2. The IdP ends its session and removes the IdP cookie.
3. The IdP sends logout signals to relying applications. SAML uses the single logout profile. OpenID Connect uses front-channel or back-channel logout.
4. Each application removes its local session record and cookie.
5. The browser may still hold cookies that were not removed. A front-channel logout uses hidden requests to clear them.

The order matters. If an application is told to log out before the IdP session ends, a silent re-login may occur. If a logout signal is dropped, the application session survives.

Applications must treat logout signals carefully. A front-channel logout arrives as a request from the browser. It should be bound to the IdP session so an attacker cannot log out another user. See [[23-Logout-Propagation]].

## Real-world scenario: the stubborn session

A common support ticket reads as follows. A user logs out of a portal. They close the browser. They open a different application in the same estate and they are signed in without a prompt. The user believes SSO ignored the logout.

The explanation is usually one of two causes. The IdP session may not have ended because the user logged out at the application rather than at the IdP. The application may have ended its own session but the IdP cookie remained. Or the IdP session ended but the second application ignored the logout signal and kept its local session.

A good design fixes both causes. It offers a single logout action at the IdP. It configures back-channel logout for applications that support it. It sets application timeouts short enough that a missed logout signal has a limited lifetime. It records both the IdP logout and each application logout in the audit log.

## Security analysis in depth

A STRIDE review of the two-session model identifies several concrete controls.

Spoofing of a session is prevented by random identifiers, Secure and HttpOnly cookies, and rotation after login. MFA at the IdP reduces the chance that an attacker reaches the point of session creation.

Tampering with a cookie is prevented by signatures if client-side state is used, and by opaque identifiers if server-side state is used. A server-side opaque value has no meaning to the client, so there is nothing to tamper with.

Repudiation is addressed by logging the authentication time, session creation, and session destruction. The log should include an assertion identifier so the chain can be followed.

Information disclosure is prevented by keeping the cookie opaque and by never storing personal data in it. A cookie that contains an email-style address leaks information to logs and browser tools.

Denial of service can target the session store. A flood of session creations can exhaust memory. Rate limiting and bounded session lifetimes help.

Elevation of privilege can occur when a session records stale roles. Re-checking authorization at sensitive actions limits this.

Residual risk includes session theft by malware. No cookie attribute protects against an attacker running code as the user. Short lifetimes and step-up authentication reduce the damage.

## Testing the boundary

A student can verify the model in a local lab with three steps.

1. Sign in to Application A and record the two cookies in browser developer tools.
2. Sign in to Application B and confirm that the IdP cookie is unchanged while a new application cookie appears.
3. Log out at Application A and try to open Application B. If access still works, the application session survived. Then log out at the IdP and repeat.

The expected result depends on configuration. With back-channel logout configured, Application B should lose its session after IdP logout. Without it, Application B keeps its session until its own timeout. Recording both outcomes teaches the boundary more clearly than any diagram.

## Session at scale

A single application server can keep sessions in local memory. A fleet of servers cannot. A request from the same user may reach a different server each time. If the session lives only in one server's memory, the user appears logged out at random.

Three solutions are common.

- Sticky sessions route a user to the same server. This works but breaks when that server fails and wastes capacity.
- Shared session storage such as Redis or a database makes the record available to every server. This is the usual choice. The store itself must be protected and monitored.
- Stateless client-side state avoids shared storage but weakens revocation.

A shared session store introduces its own trust boundary. An attacker who can read it can impersonate users. Encrypt sensitive fields at rest, restrict network access, and authenticate application servers to the store.

Session records should have a time-to-live at the store as well as in the application. Expired records are removed automatically. This prevents unbounded growth. A cleanup job also removes records for subjects whose accounts were disabled.

## Authentication assurance in the session

The session record should capture assurance, not only identity. Assurance describes how confident the system can be that the authentication was genuine. A password-only login has lower assurance than a phishing-resistant method such as a security key.

NIST SP 800-63-4 defines authenticator assurance levels. A session that records the method can compute its level. An application can then require a minimum level for an action. This is the mechanism behind step-up authentication.

The assurance value must come from the IdP in signed form. If the application guesses it from the login page flow, an attacker can change the path. A signed authentication context claim is the standard approach. See the MFA category of this domain.

## Session termination reasons

A session can end for several reasons. Each reason has a different audit meaning.

- Idle timeout ends the session after inactivity. This is routine.
- Absolute timeout ends the session at a hard ceiling. This is routine.
- User logout ends the session by request. This is routine.
- Administrative revocation ends a session because of a policy change or incident. This is significant.
- Security event ends the session because of detected risk. This is significant.
- Protocol logout signal ends the session because another party requested it. This is significant.

An audit record should state the reason. A log that records only `session ended` cannot distinguish a normal timeout from an incident response action. This matters during investigations.

## Common implementation pitfalls

Several mistakes appear repeatedly in application code.

- Creating the session before the assertion is fully validated. The application then trusts an attacker-supplied identity.
- Storing the subject identifier from an unverified query parameter. Always derive the subject from validated proof.
- Reusing the pre-authentication cookie after login. Always rotate.
- Setting the cookie domain too broadly so subdomains can read it. Scope the cookie to the exact host.
- Missing the Secure flag on a staging deployment. Staging often uses HTTP, so teams disable the flag and carry the mistake into production.
- Extending idle expiry on background polling requests. A polling endpoint should not count as user activity.
- Ignoring the authentication time claim. An old assertion should be rejected.

Each pitfall is small in code and large in consequence. A review checklist should include all of them.

## Relationship to tokens

Tokens and sessions serve different roles. A token is evidence. It is issued at authentication time and carried between parties. A session is state. It lives at one party and describes an ongoing relationship.

An application may receive an ID token, validate it, and then discard it. The application keeps only its own session record. On later requests the browser presents the application cookie, not the ID token. This pattern is common in server-rendered web applications.

An application that calls an API on behalf of the user keeps an access token as well as a session. The access token authorizes the API call. The session identifies the user to the application. The two expire independently. A robust client refreshes the access token when needed and ends the session when logout occurs.

Confusing these artifacts causes bugs. A team that stores an ID token in a session cookie loses the ability to revoke access. A team that stores an access token in a cookie exposes a bearer credential to the browser. Keep tokens in the appropriate store and keep sessions in the appropriate store.

## Key takeaways

The two-session model is the foundation for the rest of this category. A learner should remember four rules. First, the IdP session and the application session are not the same thing. Second, proof from the IdP creates the application session but is not the application session. Third, logout and revocation must reach every session that exists. Fourth, the authentication method and time belong in the session record because they enable step-up and audit.

## Summary

The IdP session and the application session are separate trust records. The first proves authentication at the central service. The second proves acceptance at one application. Binding them supports step-up, revocation, and audit. Confusing them causes logout failures and weak security.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [Microsoft Learn: Session management guidance](https://learn.microsoft.com/azure/active-directory/develop/v2-protocols-oidc) - Microsoft. Accessed 2026-11-27.
