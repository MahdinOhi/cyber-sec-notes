---
title: IdP Session
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - idp-session
  - session-cookie
  - authentication-session
  - timeout
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Session Management Cheat Sheet
  - OpenID Connect Core 1.0
---

# IdP Session

> [!info]+ Key idea
>
> The IdP session records that a user authenticated at the identity provider. It is held with a cookie scoped to the IdP domain. It enables silent sign-on to other applications and is a high-value target.

## Why this note exists

The IdP session is the centre of the SSO experience. It is why the second application does not ask for a password. It is also a bearer credential that an attacker wants. This note explains its lifecycle, its storage, and its protection.

## Definition

An IdP session is the period of trust between a browser and the identity provider after authentication. It begins when the IdP successfully authenticates a user. It ends on expiry or logout.

The session is represented by two things. The server holds a session record. The browser holds a cookie with an opaque session identifier. The identifier is a random value that refers to the server record.

> [!important]+ The IdP session is not an application session
>
> A valid IdP session does not grant access to an application. The user must still visit each application and present proof. Each application creates its own session. See [[04-Authentication-and-Application-Session]].

## Session record contents

A server-side IdP session record should contain the following.

- A session identifier or a hash of it.
- The subject identifier.
- The authentication time.
- The authentication method and assurance context.
- An idle expiry time.
- An absolute expiry time.
- The state of the session, such as active or ended.
- A correlation identifier for audit.

The record must not contain a password, an MFA secret, or a token. A database breach should not hand an attacker credentials.

## Cookie attributes

The browser cookie should have these attributes.

- Secure, so it is sent only over HTTPS.
- HttpOnly, so JavaScript cannot read it.
- SameSite set to Lax where the flow permits.
- A path scoped to the IdP.
- A domain scoped to the IdP host, not a parent domain shared with applications.

The diagram below shows the session boundary. The IdP cookie is not visible to applications.

```mermaid
flowchart LR
  B["Browser"] -->|"IdP cookie only to IdP"| IDP["IdP session"]
  IDP -->|"proof at login"| APP1["Application A session"]
  IDP -->|"proof at login"| APP2["Application B session"]
```

## Lifecycle

The lifecycle has several stages.

1. Creation. After successful authentication the IdP creates a record and sets a cookie.
2. Use. On later requests the browser sends the cookie. The IdP looks up the record and decides whether to prompt again.
3. Renewal. An idle timeout may reset on activity. An absolute timeout does not.
4. End. Logout or expiry destroys the record and clears the cookie.

A session identifier should be rotated at authentication. An attacker who planted a known identifier before login cannot then reuse it. This prevents session fixation. See [[24-Session-Fixation-and-Hijacking]].

## Silent sign-on

When a user visits a new application, the application redirects to the IdP. If an IdP session exists, the IdP can issue proof without showing a login page. This is silent sign-on.

Silent sign-on is a feature and a risk. It means a user who walks away from an unlocked workstation can sign into new applications. It also means an attacker with a stolen IdP cookie can do the same. Short idle timeouts reduce the window.

## Session storage at scale

A single IdP server can keep sessions in memory. A fleet needs shared storage. A request from the same user may reach a different instance.

Options include a shared database or cache, sticky routing, and stateless cookies. A shared store gives strong revocation. Sticky routing fails when the chosen server dies. Stateless cookies are hard to revoke.

A shared store must be protected. An attacker who can read it can impersonate users. Encrypt sensitive fields and restrict network access.

## Security analysis

Spoofing: an attacker steals the IdP cookie. HttpOnly, Secure, and short lifetimes reduce this. MFA at the IdP reduces the value of a stolen password.

Tampering: an attacker changes a cookie value. Opaque server-side identifiers have no meaning to change.

Repudiation: a login event is not recorded. Log creation, use, and end with a correlation identifier.

Information disclosure: a cookie contains personal data. Keep the cookie opaque.

Denial of service: session creation is flooded. Rate limit the login endpoint.

Elevation of privilege: an old session survives account disablement. Check account state on each use, not only at creation.

Residual risk includes malware on the user's device. A stolen session cookie from an active session is hard to distinguish from the user.

## Practical example: session validation logic

The following Python function illustrates a session check. It uses a synthetic session record.

```python
import os
from datetime import datetime, timezone

def parse(value: str) -> datetime:
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

def session_active(record: dict) -> bool:
    if record["state"] != "active":
        return False
    now = datetime.now(timezone.utc)
    return (now < parse(record["idle_expires_at"])
            and now < parse(record["absolute_expires_at"]))

print("active:", session_active({
    "state": "active",
    "idle_expires_at": "2030-01-01T00:00:00Z",
    "absolute_expires_at": "2030-01-01T00:00:00Z",
}))
```

Expected output is `active: True` for a future expiry. A record with state `ended` returns `False`. Security considerations: the code does not check account state or validate a cookie. Limitations: no clock skew handling.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Setting the IdP cookie domain to a shared parent domain.
- Omitting HttpOnly or Secure.
- Extending the absolute expiry on every request.
- Storing the raw identifier in the database.
- Failing to check account state after creation.
- Ignoring logout propagation.

## IdP session in different protocols

The IdP session appears in every SSO protocol with a different name.

In OpenID Connect it is the session at the OpenID Provider. The OP may expose session management endpoints that let a relying party check whether the session is still active. Session management is distinct from logout.

In SAML it is the session at the identity provider. The SAML Web Browser SSO profile does not define the session itself, but implementations keep one. Single logout depends on the IdP knowing which sessions it issued.

In Kerberos the equivalent is the ticket-granting ticket held by the workstation. It represents the authenticated session with the KDC. See [[15-Kerberos-SSO]].

The underlying idea is the same. The user authenticates once. The central service remembers. Later proof is issued from that memory.

## Session fixation at the IdP

The IdP session can also be fixed. An attacker who plants an IdP session identifier before the victim authenticates may gain access. The defence is the same as for applications. The IdP rotates the session identifier at authentication and rejects the old value.

IdPs should also bind the session to the authentication event. A session created after a weak method should not silently become a strong session. A step-up authentication should produce a new session context.

## Session cookies and the browser

The browser stores the IdP cookie for the IdP domain. It sends the cookie only to that domain. This is why an application cannot read the IdP session.

SameSite affects the flow. A Lax cookie is sent on top-level navigation, so a redirect from an application to the IdP carries the cookie. A Strict cookie may be withheld, causing a login prompt. A None cookie is sent everywhere and needs Secure.

A team should test cookie behaviour in each supported browser. Browser rules change and a flow that worked last year may fail after an update.

## Monitoring the IdP session

Useful signals include session creation rate, session end reasons, idle expiries, absolute expiries, and concurrent sessions per subject. A high number of concurrent sessions for one subject may indicate credential sharing or theft.

Audit records should include a session identifier that is not the cookie value. A hash of the identifier works. The record should also include the issuer, subject, authentication method, and result.

A correlation identifier that appears in both IdP and application logs lets an investigator follow a login across the estate. See [[36-SSO-Audit-Logging]].

## Advanced: device-bound sessions

Some IdPs bind a session to a device identifier or a certificate. A stolen cookie then fails from a different device. This raises security but adds complexity for users who change devices.

Device binding is one input to a risk decision. It should not be the only control. Short timeouts and step-up remain necessary.

## Common mistakes revisited

- Allowing a session to survive account disablement without a state check.
- Using a cookie domain shared with applications.
- Never rotating the identifier at login.
- Keeping sessions alive indefinitely through activity.
- Logging the session cookie value.

## Detailed lifecycle states

An IdP session moves through several states. Understanding them helps an administrator debug authentication problems.

The first state is new. The IdP has just authenticated the user and created a record. No proof has been issued from it yet.

The second state is active. The record is valid and the IdP will issue proof on request. Most of the session life is spent here.

The third state is expired. The idle or absolute timer has passed. The record may still exist but is no longer usable. The IdP should treat it as if it were gone.

The fourth state is ended. An explicit logout or revocation destroyed the record. A cookie presented after this point matches nothing.

A session record should record when each state began. An audit trail then shows the full history.

## Session identifiers and lookup

The cookie carries an opaque identifier. The IdP uses it as a key into the session store. A random value with at least 128 bits of entropy is appropriate.

A store should not keep the raw identifier. A hash is enough for lookup and is safer if the store leaks. The lookup must be constant time where the store supports it.

A session identifier from a cookie must never appear in a URL. A URL is stored in history, logs, and referrer headers. A cookie is a better carrier.

## Concurrency and multiple sessions

A user may have sessions in several browsers or on several devices. Each is separate. A logout on one device should not necessarily end sessions on others, unless the user chooses global logout.

An IdP should support both per-session and per-subject logout. Per-session logout ends one browser session. Per-subject logout ends every session for the user. An incident requires the second form.

An administrator should be able to see the number of active sessions for a subject. A sudden increase may indicate credential sharing or a stolen cookie.

## Authentication assurance in the session

The session record should hold the authentication method and time. A method such as a security key gives higher assurance than a password.

This context travels with proof issued from the session. An application can require a stronger context for a sensitive action. If the session has only a weak context, the IdP can prompt for step-up.

A design should not recompute assurance from a cookie. The context must come from the validated authentication event.

## Real-world scenario: the travelling user

A user signs in at the office in the morning. The IdP session has an eight-hour absolute timeout. In the afternoon the user connects from another country. The IdP sees a new address.

A risk policy may require a fresh MFA prompt. The IdP challenges the user. After success it updates the session context. Proof issued afterwards carries the stronger method and a new authentication time.

If the user instead walks away and someone else uses the same browser, a short idle timeout limits the window. Step-up for sensitive actions adds another barrier.

## Detailed STRIDE review

Spoofing: an attacker uses a stolen cookie. Secure and HttpOnly attributes, rotation, and short idle timeouts reduce this. Device binding raises the bar further.

Tampering: an attacker changes the session value. Opaque server-side records give nothing useful to change.

Repudiation: an authentication is not recorded. Log session creation, state changes, and end with a correlation identifier.

Information disclosure: a cookie contains identifiable data. Keep it opaque and hash it in storage.

Denial of service: an attacker creates many sessions. Rate limit the login endpoint and expire old records.

Elevation of privilege: a session from a weak method is used for a sensitive action. Carry signed context and require step-up.

Residual risk includes endpoint malware. No server-side control removes an attacker with local code execution.

## Deep dive: session internals

### Why the session record lives on the server

A session cookie could carry all the state. Some designs do this with signed cookies. The advantage is that no server storage is needed. The disadvantage is weak revocation. A signed cookie remains valid until it expires. An administrator cannot end it early.

A server-side record solves this. The cookie carries only an identifier. The server can delete the record at any time. Logout and revocation become reliable. The cost is a shared store when several servers exist.

For SSO, reliable revocation matters more than avoiding storage. A stolen IdP cookie can reach every application. The ability to end it immediately is worth the store.

### Identifier generation

A session identifier must be unpredictable. A cryptographically secure random generator with at least 128 bits of entropy is appropriate. A sequential value or a value derived from a timestamp is unsafe.

The cookie should contain no meaning. A readable identifier invites tampering and leaks information. An opaque random value is best.

### Hashing in storage

The server should store a hash of the identifier. A lookup uses the hash. If the store leaks, an attacker gets hashes that cannot be used as cookies. This is a small design choice with a large benefit.

### Rotation events

Rotation happens at authentication, at step-up, and at intervals. Each rotation invalidates the old identifier. A request with an old value is a replay. The correct response is to end the session and log the event.

A common mistake is to rotate only in the main login path. A callback flow or a remembered-login flow may skip rotation. An attacker who finds that path can fix a session.

### Assurance and context

The session should record how authentication happened. A password-only login gives lower assurance than a hardware-backed method. The context travels with proof issued from the session.

An application can require stronger context for a sensitive action. If the session is weak, the IdP prompts for step-up. This pattern lets one IdP serve different assurance needs.

### Multiple sessions per subject

A user may have sessions on a workstation, a phone, and a tablet. Each is separate. A logout on one device should not end the others unless the user chooses global logout.

The IdP should support per-session and per-subject termination. An incident requires per-subject. A casual logout from a shared device may require per-session.

### Monitoring

Useful signals include session creation rate, concurrent sessions per subject, end reasons, and duration. A sudden increase in concurrent sessions may indicate a stolen cookie.

Logs should include a correlation identifier that appears in application logs. See [[36-SSO-Audit-Logging]].

## Additional depth

The theme of IdP session management benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

The IdP session records authentication at the identity provider. Its cookie is scoped to the IdP domain and enables silent sign-on. It must be protected with cookie attributes, short timeouts, rotation, and audit.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Session Management 1.0](https://openid.net/specs/openid-connect-session-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [RFC 6265 HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) - IETF. April 2011. Accessed 2026-11-27.
- [Microsoft Learn: Session management](https://learn.microsoft.com/azure/active-directory/develop/v2-protocols-oidc) - Microsoft. Accessed 2026-11-27.
