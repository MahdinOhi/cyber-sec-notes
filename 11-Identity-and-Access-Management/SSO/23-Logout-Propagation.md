---
title: Logout Propagation
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - logout
  - single-logout
  - front-channel
  - back-channel
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Front-Channel Logout 1.0
  - OpenID Connect Back-Channel Logout 1.0
  - OASIS SAML 2.0
---

# Logout Propagation

> [!info]+ Key idea
>
> Logout propagation tells every application that a user has logged out. Because SSO creates several sessions, ending one session does not end the others. Propagation is what makes logout complete.

## Why this note exists

A user logs out of an application and expects to be signed out everywhere. Often they are not. This mismatch is the most common SSO complaint. It happens because sessions are separate.

This note explains how logout propagates, the protocols involved, and why it frequently fails.

## The problem

SSO creates an IdP session and one session per application. Ending a session at one layer leaves the others intact.

A logout at an application ends only that application session. The IdP session remains. The user can sign into another application silently.

A logout at the IdP ends the central session. Applications still hold local sessions unless they receive a signal.

Complete logout requires three things. End the IdP session. Notify every application. Destroy every application session.

## Where logout starts

Logout may start at two places.

- Relying party initiated logout. The user clicks logout in an application. The application ends its session and may redirect to the IdP to end that session too.
- IdP initiated logout. The user logs out at the IdP portal. The IdP ends its session and signals all relying parties.

The second form is the only one that can reach every application from one action.

## OpenID Connect logout

OpenID Connect defines two logout mechanisms.

Front-channel logout uses the browser. The IdP returns a page with hidden requests to each relying party's logout endpoint. The browser visits them and the applications clear cookies. This works without direct network access from the IdP to the applications.

Back-channel logout uses direct server-to-server requests. The IdP sends a logout token to each relying party. The application validates it and ends the session. This is more reliable because it does not depend on the browser rendering a page.

A design should prefer back-channel where supported. Front-channel is a fallback for applications that cannot accept direct requests.

## SAML single logout

SAML defines a single logout profile. The user requests logout at one participant. Logout requests travel to the other participants through the browser or directly. Each participant ends its session and replies.

SAML single logout depends on participants tracking session identifiers. A session that was created before a restart may not be tracked. A missed request leaves a session alive.

## Logout propagation diagram

The diagram below shows IdP initiated logout with both channels.

```mermaid
flowchart TD
  U["User requests logout"] -->|"ends session"| IDP["IdP"]
  IDP -->|"front-channel via browser"| B["Browser"]
  B -->|"logout at"| APP1["Application A"]
  B -->|"logout at"| APP2["Application B"]
  IDP -->|"back-channel request"| APP3["Application C"]
  IDP -->|"clear IdP session"| U
```

## Security of logout requests

A logout request must be bound to the user's session. An attacker who can forge a logout request could end another user's session. This is a denial of service.

OpenID Connect front-channel logout includes a session identifier or a claims parameter. The application checks it against the local session. Back-channel logout uses a signed logout token. The application validates it.

SAML logout requests should be signed or carried over a protected channel. An unsigned request from an unexpected source should be rejected.

## Why logout fails

Common reasons include the following.

- The application does not implement a logout endpoint.
- The application ignores the logout signal.
- The IdP does not know all sessions held by an application.
- A front-channel request is blocked by a browser privacy feature.
- A local session was created before the application joined SSO.
- The user logged out at one application but not at the IdP.

Each reason leaves a live session. Short timeout limits the impact.

## Practical example: handling a back-channel logout token

The following function illustrates the checks an application performs. It does not verify the signature.

```python
EXPECTED_ISSUER = "https://idp.lab.example"
EXPECTED_AUDIENCE = "synthetic-app-alpha"

def logout_token_ok(claims: dict) -> bool:
    if claims.get("iss") != EXPECTED_ISSUER:
        return False
    aud = claims.get("aud")
    audiences = [aud] if isinstance(aud, str) else list(aud or [])
    if EXPECTED_AUDIENCE not in audiences:
        return False
    events = claims.get("events", {})
    return "http://schemas.openid.net/event/backchannel-logout" in events

print(logout_token_ok({
    "iss": EXPECTED_ISSUER,
    "aud": EXPECTED_AUDIENCE,
    "events": {"http://schemas.openid.net/event/backchannel-logout": {}},
}))
```

Expected output is `True` for the sample. A wrong issuer or audience returns `False`. Security considerations: signature validation is still required. Limitations: no replay cache is shown.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Security analysis

Spoofing: an attacker forges a logout request. Validate the token or signature.

Tampering: an attacker changes a session identifier in a front-channel request. Bind the identifier to the session.

Repudiation: a logout is not logged. Record source, subject, and result.

Information disclosure: a logout URL contains a session identifier in logs. Use a posted token where possible.

Denial of service: an attacker floods the logout endpoint. Rate limit and validate.

Elevation of privilege: not usually relevant, but a forged logout of an administrator can disrupt operations.

Residual risk includes applications that ignore signals. Timeout remains the backstop.

## Common mistakes

- Offering logout only at the application.
- Implementing front-channel only when back-channel is available.
- Accepting unsigned logout requests.
- Not tracking session identifiers per application.
- Assuming a browser will complete hidden requests reliably.
- Skipping logout tests for new applications.

## Front-channel versus back-channel

Front-channel logout travels through the browser. The IdP returns a page that loads each application logout endpoint. The browser makes the requests. This works when the IdP cannot reach the applications directly.

Back-channel logout travels directly between servers. The IdP sends a signed logout token to each application. This is more reliable because it does not depend on the browser.

A design should prefer back-channel where supported. Front-channel remains useful for applications that cannot accept direct requests.

## Logout token validation

A back-channel logout token is a signed JWT. The application validates signature, issuer, audience, and expiry. It checks that the events claim contains the back-channel logout event. It must reject a token that contains a nonce in certain contexts to prevent confusion with an ID token.

The application uses the subject and session identifier in the token to find the local session. A subject alone may match several sessions. A session identifier is more precise.

## SAML single logout limitations

SAML single logout requires each participant to track sessions. A session created before a server restart may not be tracked. A logout request may be lost in a browser redirect chain. A user may close the browser before it completes.

A design should set session lifetimes short enough that a missed signal has limited impact.

## Logout at account termination

A leaver event should trigger global logout. This is different from a user clicking logout. The IdP should end all sessions for the subject and signal every application.

Provisioning should remove the local account. A local account that still accepts a password bypasses SSO entirely. See [[22-Session-Revocation]].

## Observability

A logout should produce records at the IdP and at each application. A correlation identifier ties them together. An investigator can then confirm which sessions ended.

A missing application record is a signal that the application ignored the logout. A monitor should alert on this.

## Testing logout

A lab should verify the following.

1. Logout at one application ends only that session.
2. Logout at the IdP ends the IdP session.
3. Back-channel logout reaches every registered application.
4. Front-channel logout clears application cookies.
5. A forged logout request is rejected.
6. A new login after logout works.

Use two applications and synthetic accounts. Record which sessions survive each step.

## Logout endpoints

An application that supports logout exposes a dedicated endpoint. The endpoint accepts a logout request or token. It ends the local session and clears the cookie.

A front-channel endpoint may receive a browser request. It should be idempotent because a browser may retry. It should not redirect to the IdP in a way that creates a loop.

A back-channel endpoint receives a direct request. It should authenticate the IdP and validate the token. It should return a clear status.

An endpoint that simply deletes a cookie is incomplete. The server record must also be removed.

## Logout and session identifiers

An IdP tracks which applications a user visited. It may store a session identifier per relying party. At logout it uses these identifiers in the signals.

An application that does not report its session identifier cannot be targeted precisely. The IdP may send a subject-only logout. The application then ends all sessions for that subject.

A subject-only logout affects multiple devices. It is appropriate for a global logout but not for a single-device logout.

## RP-initiated logout

OpenID Connect defines RP-initiated logout. The user clicks logout at the application. The application ends its session and redirects to the IdP end-session endpoint.

The IdP ends its session and may signal other applications. The result depends on IdP configuration.

A logout that ends only the application session is a partial logout. It is a common user complaint. A design should state which kind of logout each interface performs.

## Logout in SAML

SAML single logout uses LogoutRequest and LogoutResponse messages. The messages may travel through the browser or directly.

Each participant must know the sessions it holds. A participant that cannot map the request to a session may ignore it. A short session lifetime covers this gap.

## Reliability considerations

Front-channel logout depends on the browser loading several pages. A privacy feature that blocks hidden requests can break it. A slow application can cause the chain to stop.

Back-channel logout does not depend on the browser. It needs direct network access from the IdP to each application. A design should use it where possible.

## Detailed STRIDE review

Spoofing: an attacker forges a logout request. Validate tokens and signatures.

Tampering: an attacker changes a front-channel parameter. Bind it to the session.

Repudiation: a logout is not logged. Record source, subject, and result.

Information disclosure: a logout URL contains a session identifier in logs. Prefer posted tokens.

Denial of service: an attacker floods the logout endpoint. Rate limit.

Elevation of privilege: forged logout of an administrator disrupts operations. Validate origin.

Residual risk includes applications that ignore signals.

## Deep dive: logout mechanisms

### Endpoints

An application that supports logout exposes a dedicated endpoint. A front-channel endpoint receives a browser request. It should be idempotent. A back-channel endpoint receives a direct request with a signed token.

An endpoint that only deletes a cookie is incomplete. The server record must also be removed.

### Logout tokens

A back-channel logout token is a signed JWT. The application validates signature, issuer, audience, expiry, and events claim. It uses the subject and session identifier to find the local session.

A token with a wrong audience must be rejected. A forged logout is a denial of service.

### RP initiated logout

OpenID Connect defines RP initiated logout. The user clicks logout at the application. The application ends its session and redirects to the IdP end-session endpoint.

The result depends on IdP configuration. A partial logout ends only the application session. A full logout reaches the IdP and other applications.

### SAML logout

SAML single logout uses LogoutRequest and LogoutResponse. Messages may travel through the browser or directly. Each participant must track sessions. A missed request leaves a session alive.

### Reliability

Front-channel logout depends on browser requests. A privacy feature may block them. Back-channel does not. A design should prefer back-channel where possible.

### Observability

A logout should produce records at every participant. A missing application record signals that the application ignored the signal. A correlation identifier ties the records.

### Testing

A lab should test application logout, IdP logout, both channels, forged requests, and login after logout.

## Additional depth

The theme of logout propagation mechanisms benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Logout propagation ends every SSO session after a logout. OpenID Connect and SAML define mechanisms, but they must be configured and honoured. A robust design uses back-channel logout where possible and short timeouts as a backstop.

## References

- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [Microsoft Learn: OIDC logout](https://learn.microsoft.com/azure/active-directory/develop/v2-protocols-oidc) - Microsoft. Accessed 2026-11-27.
