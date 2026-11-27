---
title: Session Revocation
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - revocation
  - session-invalidation
  - leaver
  - incident-response
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Session Management Cheat Sheet
  - RFC 7009 OAuth 2.0 Token Revocation
---

# Session Revocation

> [!info]+ Key idea
>
> Session revocation ends a session immediately because of an event. Timeout ends it on a timer. Revocation is what makes a leaver or an incident take effect before the timer expires.

## Why this note exists

An administrator disables an account. A user reports a stolen laptop. An attacker is detected using a session. In each case waiting for timeout is too slow. Revocation is the control that ends access now.

This note explains what can be revoked, how revocation propagates in SSO, and where it often fails.

## What can be revoked

Several artifacts can be revoked.

- The IdP session record.
- One or more application session records.
- An access token or refresh token.
- A signing certificate or public key.
- A client registration.
- A user account.

These are different. Disabling an account stops new authentication. It does not automatically destroy existing sessions. Revoking a refresh token stops renewal. It may not stop a current access token.

> [!important]+ Proof revocation is not session revocation
>
> Revoking a token does not end an application session that was already created. The application keeps its local session until it receives a logout signal or its timeout ends. See [[04-Authentication-and-Application-Session]].

## Revocation triggers

Common triggers include the following.

- A leaver event from the joiner-mover-leaver process.
- A privilege change that requires old sessions to end.
- A detected compromise of an account or a device.
- A stolen session cookie or token.
- A federation partner compromise.
- An administrative action.

Each trigger should produce a logged event. A revocation without a record cannot be audited.

## Revocation in SSO

SSO has several session layers. A complete revocation reaches all of them.

1. Disable the account at the IdP or directory.
2. Destroy the IdP session record.
3. Revoke issued tokens or refresh tokens where supported.
4. Send logout signals to applications.
5. Destroy each application session record.
6. Remove stale local accounts in applications.

Skipping steps creates residual access. A user whose account is disabled may still work in an application whose session was not ended. See [[29-Logout-Failures]].

The diagram below shows the propagation path.

```mermaid
flowchart TD
  T["Revocation trigger"] -->|"disable account"| D["Directory and IdP"]
  D -->|"destroy session"| IS["IdP session"]
  D -->|"logout signal"| A1["Application A session"]
  D -->|"logout signal"| A2["Application B session"]
  D -->|"revoke tokens"| TK["Token store"]
```

## Token revocation

OAuth 2.0 defines a token revocation endpoint in RFC 7009. A client can ask the authorization server to revoke a token. The effect depends on the token type.

An opaque token can be revoked by removing it from the server store. Validation then fails.

A JWT is self-contained. A resource server may validate it locally without contacting the server. Revocation requires a deny list or a short lifetime. A long-lived JWT cannot be recalled easily.

Refresh tokens should be revoked on logout and on compromise. Current guidance says refresh tokens for public clients must be sender-constrained or rotated. See the OAuth 2.0 category of this domain.

## Key and certificate revocation

If a signing key is compromised, revoking sessions is not enough. An attacker can sign new proof. The public key must be removed from the published set or metadata.

Applications cache keys. A revoked key may still be accepted until the cache refreshes. A design should support an immediate refresh path and a bounded cache lifetime.

A certificate in SAML metadata must be replaced. A partner must stop accepting the old certificate. An overlap window is used for rotation, but a compromise requires immediate removal.

## Client registration revocation

A compromised application client should have its registration disabled. This stops it obtaining new tokens. Existing tokens may remain valid until expiry. Sessions created by that client should also be ended.

## Practical example: revoking sessions for a subject

A lab may keep session records in a small store. The following function marks all sessions for a subject as ended.

```python
def revoke_subject_sessions(sessions: list, subject: str) -> int:
    count = 0
    for session in sessions:
        if session["subject"] == subject and session["state"] == "active":
            session["state"] = "revoked"
            count += 1
    return count

sessions = [
    {"subject": "synthetic-user-07", "state": "active"},
    {"subject": "synthetic-user-07", "state": "active"},
    {"subject": "synthetic-user-08", "state": "active"},
]
print("revoked:", revoke_subject_sessions(sessions, "synthetic-user-07"))
```

Expected output is `revoked: 2`. The third session is unchanged. Security considerations: a real store needs a transaction and an audit record. Limitations: no logout signal is sent.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Security analysis

Spoofing: an attacker keeps using a session after a compromise. Immediate revocation limits this.

Tampering: an attacker clears a revocation flag. Protect the store and log changes.

Repudiation: a revocation is not logged. Record trigger, actor, subject, and time.

Information disclosure: a revocation API reveals which users exist. Restrict it.

Denial of service: an attacker triggers mass revocation. Require authorization for bulk actions.

Elevation of privilege: an under-privileged administrator revokes sessions broadly. Use role checks.

Residual risk includes sessions in applications that ignore logout signals. Short timeouts reduce the window.

## Common mistakes

- Disabling an account but not ending its sessions.
- Revoking a token and assuming the session ended.
- Forgetting to revoke refresh tokens.
- Caching keys forever after a compromise.
- Skipping the audit record.
- Not testing revocation in a lab.

## Revocation and the leaver process

A leaver event is the most common revocation trigger. The joiner-mover-leaver process disables the account. SSO adds extra steps.

The directory marks the account disabled. The IdP refuses new authentication. The IdP ends its session. Applications receive logout signals. Local application accounts are removed by provisioning. Tokens and refresh tokens are revoked.

A review should confirm each step. A disabled account with a live application session is a known gap.

## Revocation during an incident

An incident changes the order. The first action is containment. End all sessions and rotate signing keys if they may be exposed. Revoke refresh tokens. Then investigate.

A broad revocation affects every user. A design should support both per-subject and global revocation. A global action needs strong authorization and a loud audit record.

## Revocation APIs

A revocation interface should be authenticated and authorized. It should record the actor, the trigger, the subject, and the result. It should support a reason code.

Bulk revocation should be rate limited and reviewed. An attacker with a stolen administrator session must not be able to end every session silently.

## Token revocation details

An opaque token is revoked by deleting it from the server store. A JWT is self-contained. A resource server that validates locally needs a deny list or short lifetime.

Refresh tokens should be revoked on logout and on compromise. Current guidance says public client refresh tokens must be sender-constrained or rotated. Rotation detects theft because an old token is no longer accepted.

## Application cooperation

An application must honour a logout signal. Many do not. A revocation design should include a list of applications and their support for logout.

Applications that cannot receive a signal should have short sessions. The timeout then becomes the backstop for revocation.

## Testing revocation

A lab should verify the following.

1. Disabling a subject stops new authentication.
2. The IdP session is destroyed.
3. Application sessions are ended by logout signals.
4. Refresh tokens can no longer be used.
5. A cached key is refreshed after rotation.
6. The audit record lists every action.

Each test needs a negative case. A subject not targeted should keep working.

## Revocation scope

Revocation can be narrow or broad.

A single-session revocation ends one browser session. It is useful when a user reports a suspicious prompt on one device.

A per-subject revocation ends every session for one user. It is used for a leaver or a confirmed account compromise.

A global revocation ends every session in the system. It is used after a signing key compromise or an IdP breach. It needs strong authorization and loud logging.

A design should support all three. A system that only supports global revocation causes unnecessary disruption.

## Revocation across session layers

SSO has several layers. A complete revocation reaches each one.

1. The account is disabled or marked for revocation.
2. The IdP destroys its sessions.
3. Tokens and refresh tokens are revoked.
4. Applications receive logout signals.
5. Applications destroy local sessions.
6. Provisioning removes local accounts.
7. Signing keys are rotated if exposed.

Each step is independent. A failure in one leaves residual access. A checklist should be used during an incident.

## Revocation events and audit

A revocation record should include the trigger, the actor, the subject, the time, and the result. It should list which layers were reached.

An incident report needs to answer whether every session ended. A record that says only account disabled cannot answer that.

## Token revocation specifics

An opaque token can be removed from the server store. Validation then fails immediately.

A JWT is self-contained. A resource server that validates locally does not contact the server. Revocation requires a deny list or a short lifetime. A deny list must be distributed to every resource server.

Refresh tokens should be revoked on logout and on compromise. Rotation detects replay. Current guidance says public client refresh tokens must be sender-constrained or rotated.

## Key revocation specifics

A compromised signing key lets an attacker issue valid proof. Ending sessions does not stop new ones. The public key must be removed from the published set.

Applications cache keys. A revoked key may be accepted until the cache expires. A design should support immediate refresh and a bounded cache lifetime.

In SAML the signing certificate in metadata must be replaced. A partner must stop accepting the old certificate. An overlap window is for planned rotation, not compromise.

## Detailed STRIDE review

Spoofing: an attacker keeps using a session after a compromise. Immediate revocation limits this.

Tampering: an attacker clears a revocation flag. Protect the store and log changes.

Repudiation: a revocation is not logged. Record trigger, actor, subject, and result.

Information disclosure: a revocation API reveals which users exist. Restrict it.

Denial of service: an attacker triggers mass revocation. Require authorization.

Elevation of privilege: an under-privileged administrator revokes broadly. Use role checks.

Residual risk includes applications that ignore logout signals.

## Deep dive: revocation engineering

### Levels of revocation

A single-session revocation ends one browser session. A per-subject revocation ends every session for one user. A global revocation ends all sessions. A design should support all three.

A global revocation needs strong authorization and loud logging. An attacker with a stolen administrator session must not be able to trigger it silently.

### The leaver workflow

A leaver event should do the following. Disable the account. End IdP sessions. Revoke tokens. Signal applications. Destroy local sessions. Remove local accounts. Rotate keys if exposure is possible.

Each step is independent. A failure leaves residual access. A checklist should be used.

### Token revocation

An opaque token is revoked by removing it from the store. A JWT is self-contained. A local validating resource server needs a deny list or short lifetime.

Refresh tokens should be revoked on logout and on compromise. Rotation detects replay. An old token presented again signals theft.

### Key revocation

A compromised signing key lets an attacker issue new proof. Ending sessions does not stop that. The public key must be removed from the published set.

Applications cache keys. A revoked key may be accepted until the cache refreshes. A design should support immediate refresh.

### Application cooperation

An application must honour a logout signal. Many do not. A revocation design should list applications and their support.

Applications that cannot receive signals need short sessions. Timeout becomes the backstop.

### Audit

A revocation record should include trigger, actor, subject, time, and result. It should list which layers were reached. An incident report needs to know whether every session ended.

### Testing

A lab should confirm that disabling a subject stops new logins, ends IdP sessions, reaches applications, revokes refresh tokens, and produces a complete audit record.

## Additional depth

The theme of session revocation procedures benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Session revocation ends access immediately. In SSO it must reach the IdP session, tokens, and every application session. A leaver or an incident is not contained until all layers are handled.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [OAuth 2.0 Token Revocation, RFC 7009](https://www.rfc-editor.org/rfc/rfc7009) - IETF. August 2013. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
