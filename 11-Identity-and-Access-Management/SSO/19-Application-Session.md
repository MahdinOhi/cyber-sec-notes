---
title: Application Session
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - application-session
  - session-store
  - cookie
  - logout
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OWASP Session Management Cheat Sheet
  - NIST SP 800-63-4
  - OpenID Connect Core 1.0
---

# Application Session

> [!info]+ Key idea
>
> An application session is the local state an application keeps after it accepts proof from the IdP. It is separate from the IdP session and must be created only after full validation.

## Why this note exists

The application session is where the user actually works. It is created after SSO proof arrives. If it is created too early or stored badly, the whole SSO design is weakened. This note explains how to build and protect it.

## Definition

An application session is the period of trust between a browser and one application. It begins when the application validates proof from the IdP. It ends on timeout, logout, or revocation.

The application stores a local session record. The browser holds a cookie scoped to the application domain. The cookie contains an opaque identifier.

> [!important]+ Create the session only after validation
>
> An application must validate the assertion or token before it creates a session. Creating the session first and validating later is a serious flaw. See [[12-SAML-for-SSO]] and [[13-OIDC-for-SSO]].

## Session record contents

A useful application session record contains the following.

- A hash of the session identifier.
- The subject identifier from validated proof.
- The issuer and the assertion or token identifier.
- The authentication time and method.
- The local idle and absolute expiry times.
- Any roles or attributes needed for authorization.
- The state of the session.

Storing the issuer and assertion identifier enables binding. An investigator can connect a local session to the IdP authentication event. See [[04-Authentication-and-Application-Session]].

## Session identifier rules

The identifier must be unpredictable. Use a cryptographically secure random source with at least 128 bits of entropy. Never derive it from a username or a timestamp.

Rotate the identifier at authentication. This defeats session fixation. Rotate it again on step-up and at intervals during long sessions.

Store only a hash of the identifier in the database. If the database leaks, an attacker cannot use the hashes as session cookies.

## Cookie attributes

The application cookie should be Secure, HttpOnly, and SameSite=Lax where possible. It should be scoped to the exact application host.

A cookie with SameSite=None must also be Secure. It is used only when a cross-site flow needs it. A cookie with SameSite=Strict may break an SSO redirect. Test the flow before choosing.

## Storage designs

Three storage designs are common.

- Server-side sessions. Only an opaque identifier goes to the browser. The record lives in a shared store. Revocation is easy. This is the safest default.
- Client-side signed cookies. The state lives in the cookie with a signature. Scaling is easy. Revocation is hard.
- Tokens as sessions. A JWT is presented on each request. Validation is required on every request. Revocation needs a deny list.

A multi-application lab should use server-side sessions. They make logout and revocation testable.

## Session boundary diagram

The diagram below shows the application session beside the IdP session. Each has its own cookie.

```mermaid
flowchart LR
  B["Browser"] -->|"IdP cookie"| IDP["IdP session"]
  B -->|"App A cookie"| A["Application A session"]
  B -->|"App B cookie"| C["Application B session"]
  IDP -->|"proof"| A
  IDP -->|"proof"| C
```

## Authorization in the session

An application often stores roles in the session. This avoids repeated directory lookups. The risk is staleness. If a role changes at the IdP, the application keeps the old role until the session ends.

Mitigations include short sessions, re-checking authorization at sensitive actions, and pushing role changes through a revocation event. A high-value application should not rely indefinitely on roles captured at login.

## Security analysis

Spoofing: an attacker steals or fixes a session identifier. Random values and rotation defeat fixation. Cookie flags reduce theft.

Tampering: an attacker changes client-side state. Signatures or opaque identifiers defend.

Repudiation: a session action cannot be traced. Log session creation with the assertion identifier.

Information disclosure: a cookie contains personal data. Keep it opaque.

Denial of service: session creation floods the store. Rate limit and expire old records.

Elevation of privilege: stale roles grant access. Re-check at sensitive actions.

Residual risk includes a stolen cookie from an active session. Short idle timeouts limit the window.

## Practical example: creating a session record

The code below builds a synthetic session record. It does not implement a web framework.

```python
import hashlib
import os
import secrets
from datetime import datetime, timedelta, timezone

def hash_identifier(value: str) -> str:
    return hashlib.sha256(value.encode("utf-8")).hexdigest()

identifier = secrets.token_urlsafe(32)
now = datetime.now(timezone.utc)
record = {
    "session_id_hash": hash_identifier(identifier),
    "subject": "synthetic-user-07",
    "issuer": "https://idp.lab.example",
    "auth_time": now.isoformat(),
    "idle_expires_at": (now + timedelta(minutes=30)).isoformat(),
    "absolute_expires_at": (now + timedelta(hours=8)).isoformat(),
}
print("identifier length:", len(identifier))
print("record keys:", sorted(record.keys()))
```

Purpose: the code shows identifier generation and record fields. Prerequisites: Python 3. Dependencies: none. The `os` import is unused here; a real programme would load settings from the environment.

Expected output shows an identifier length around 43 characters and a sorted list of keys. Security considerations: a real application uses a framework session store. Limitations: no cookie is set and no database is written.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Creating a session from an unverified token.
- Reusing the pre-login identifier.
- Storing the raw identifier in the database.
- Encoding roles in a readable cookie.
- Extending absolute expiry on every request.
- Ignoring logout signals from the IdP.

## Session creation timing

The moment of session creation matters. An application should create a local session only after the proof is validated. A common bug is to create the session when the callback arrives and validate the token afterwards. If validation fails, a partial session remains.

A safe order is as follows. Validate the assertion or token. Extract the subject and context. Check that the subject maps to a local account. Apply authorization policy. Create the session record. Set the cookie. Log the event.

Each step should fail closed. A failure at any step produces no session.

## Session binding in practice

Binding means storing which assertion or token created the session. A useful record contains the issuer, the subject, the authentication time, the method, and the assertion identifier.

Binding enables three behaviours. Step-up compares the recorded method with the method required for a sensitive action. Revocation finds every session for a disabled subject. Audit connects an application action to the IdP authentication event.

Without binding, an application knows only that some authentication happened. It cannot answer basic questions during an incident.

## Multi-server sessions

A single application server can keep sessions in memory. A fleet needs shared storage. A request from the same user may reach a different server each time.

A shared store such as Redis or a database makes the record available everywhere. It must be protected and monitored. An attacker who reads it can impersonate users.

Sticky routing sends a user to one server. It breaks when that server fails. Stateless client-side cookies avoid storage but weaken revocation.

Server-side storage with a shared store is the safest default for SSO applications.

## Session expiry and renewal

Idle expiry resets on activity. Absolute expiry does not. A correct implementation treats background polling as non-activity.

Renewal replaces the identifier while keeping the record. It limits the value of a stolen identifier. Rotation happens at login, at step-up, and at intervals.

A request with an expired or rotated identifier should be rejected and the session should be ended. A silent redirect to the IdP may then create a new session if the IdP session is still valid.

## Application session and authorization

The session often carries roles. A role captured at login becomes stale if it changes. A design should either keep sessions short or re-check authorization at sensitive actions.

A high-value application should not rely on a role stored for eight hours. A change in group membership should take effect quickly. A revocation event can prompt re-evaluation.

## Testing the application session

A lab should verify the following.

1. A session is created only after valid proof.
2. Invalid proof produces no session.
3. The identifier rotates at login.
4. Cookies are Secure and HttpOnly.
5. Idle and absolute expiry both work.
6. Logout removes the record and the cookie.
7. A disabled subject can no longer use an existing session.

Each test produces a log record. Negative tests prove the trust boundaries work.

## Session stores at scale

A single server can keep sessions in local memory. A fleet of servers cannot. A user's next request may reach a different instance.

A shared store such as Redis or a database solves this. Every server reads the same record. The store becomes a sensitive system. Restrict network access, authenticate servers, and encrypt sensitive fields.

Sticky routing keeps a user on one server. It fails when that server dies. A failed server means a wave of unexpected logouts.

Stateless cookies avoid a store but make revocation hard. A signed cookie stays valid until expiry. A design that needs logout should prefer server-side state.

## Session identifiers in detail

An identifier must be unpredictable. Use a cryptographically secure generator with at least 128 bits of entropy. A sequential number is unsafe.

Rotate the identifier after authentication. The pre-login value is known to the browser and possibly to an attacker. A new value after login breaks fixation.

Store a hash of the identifier, not the value. A database breach then yields hashes rather than usable cookies.

## Authorization state in the session

An application often stores roles in the session. This is efficient but creates staleness. A role change at the IdP does not update the session.

Three mitigations exist. Keep sessions short. Re-check authorization at sensitive actions. Push a revocation event when roles change.

A high-value application should use at least two of these. A low-risk application may accept staleness for the sake of simplicity.

## Session creation checklist

A safe creation sequence follows.

1. Receive proof from the IdP through the browser.
2. Validate signature, issuer, audience, time, and request binding.
3. Extract the subject and authentication context.
4. Map the subject to a local account without trusting a query parameter.
5. Apply local authorization policy.
6. Rotate the identifier from the pre-login state.
7. Create the server-side record.
8. Set the cookie with Secure and HttpOnly.
9. Log creation with the assertion identifier.

A failure at any step produces no session. A partial session is a vulnerability.

## Real-world scenario: stale roles

A user moves from the finance team to the engineering team. Group membership changes at the IdP. The user still holds an application session created before the move. The session contains the finance role.

The user opens a finance report. The application checks the role in the session and allows access. The user should no longer have that access.

A fix requires either a short session or a policy re-check at the resource. A sensitive application should re-check. This scenario shows why session state is a security decision.

## Detailed STRIDE review

Spoofing: an attacker uses a planted identifier. Rotation at login defeats fixation.

Tampering: an attacker changes client-side state. Opaque identifiers or signatures defend.

Repudiation: a session action is not logged. Log creation with the assertion identifier.

Information disclosure: a cookie contains personal data. Keep it opaque.

Denial of service: session creation floods the store. Rate limit and expire old records.

Elevation of privilege: stale roles grant access. Re-check at sensitive actions.

Residual risk includes a stolen active cookie. Short idle timeouts and step-up reduce it.

## Deep dive: local session engineering

### Creation order

The application must validate proof before creating a session. A safe order is validate, extract subject, map to local account, apply authorization, rotate identifier, create record, set cookie, log.

A failure at any step produces no session. A partial session is a vulnerability because it may grant access before validation completes.

### Shared storage

A fleet of application servers cannot keep sessions in local memory. A user's next request may reach a different server. A shared store makes the record available everywhere.

The store is sensitive. An attacker who reads it can impersonate users. Restrict network access, authenticate servers, and encrypt sensitive fields.

### Sticky routing

Sticky routing sends a user to the same server. It avoids a shared store. It fails when the server dies. A failed server produces a wave of logouts. It wastes capacity because load is uneven.

### Stateless sessions

A signed cookie can carry the whole session state. This scales without storage. Revocation is hard because the cookie stays valid. A deny list can help but adds a store back.

For SSO, server-side sessions are the safer default.

### Rotation

The identifier rotates at login, at step-up, and at intervals. Rotation invalidates the old value. A replay of the old value should end the session.

### Binding to proof

The session record should name the issuer, subject, authentication time, method, and assertion identifier. This binding supports step-up, revocation, and audit.

An unbound session cannot answer which authentication created it. An investigator is then stuck.

### Authorization freshness

Roles stored in a session become stale. A role change at the IdP does not update the session. A design should keep sessions short, re-check at sensitive actions, or push revocation events.

### Testing

A lab should confirm that invalid proof creates no session, that the identifier rotates, that cookies are protected, that both timeouts work, and that logout removes the record.

## Additional depth

The theme of application session management benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

An application session is local state created after SSO proof is validated. It must use an unpredictable identifier, a protected cookie, and a server-side record. Its lifetime and revocation are independent of the IdP session.

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [RFC 6265 HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) - IETF. April 2011. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
