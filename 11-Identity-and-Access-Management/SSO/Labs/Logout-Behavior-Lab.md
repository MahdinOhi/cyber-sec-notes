---
title: Logout Behavior Lab
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - lab
  - logout
  - session-boundary
  - synthetic
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Front-Channel Logout 1.0
  - OpenID Connect Back-Channel Logout 1.0
  - OWASP Session Management Cheat Sheet
  - NIST SP 800-63-4
  - Docker documentation
  - Security Assertion Markup Language (SAML) 2.0
  - Microsoft Learn OIDC logout
---

# Logout Behavior Lab

> [!info]+ Key idea
>
> This lab uses synthetic identities in an isolated environment. It never uses a production credential or a real personal identity.

## Lab Title
Logout Behavior Lab: observe what survives application logout and IdP logout.

## Objective
Compare application-initiated logout with IdP-initiated logout. Observe session survival, test logout propagation, and verify that a forged logout request is rejected.

## Difficulty
Intermediate. Complete the Multi-App SSO Lab first.

## Estimated Duration
One to two hours.

## Prerequisites
- The multi-app environment from [[Multi-App-SSO-Lab|Multi-App SSO Lab]].
- Browser developer tools.
- Back-channel logout configured on the IdP and applications.
- Synthetic identities only.

## Environment
The lab uses the same three domains. Each logout path is observed.

```mermaid
flowchart TD
  U["User requests logout"] -->|"at application"| A["Application A session ends"]
  U -->|"at IdP"| IDP["IdP session ends"]
  IDP -->|"back-channel"| A
  IDP -->|"back-channel"| B["Application B session ends"]
```

## Required Tools
- Docker Compose stack with two applications.
- An IdP that supports back-channel logout.
- A browser with cookie inspection.

## Setup Instructions
Register a back-channel logout endpoint at each application. Configure the IdP to send logout tokens. Use synthetic clients. Do not place a client secret in a note; load it from the environment.

```python
import os
print("logout endpoints configured:",
      os.environ.get("LAB_LOGOUT_ENDPOINTS", "app-a,app-b"))
```

Purpose: the script confirms the configured endpoints. Expected output lists two names. Security considerations: no secret is printed.

## Test Identities
Use `synthetic-user-07` for normal logout tests. Use `synthetic-admin-01` for a privileged session test.

## Step-by-Step Procedure
1. Sign in at Application A. Confirm the session.
2. Sign in at Application B. Confirm silent sign-on.
3. Log out at Application A. Try to open Application B. Record whether it still works.
4. Log in again at Application A. Then log out at the IdP.
5. Try to open both applications. Record whether either still works.
6. Inspect cookies for all three hosts. Record which remain.
7. Send an unsigned logout request to an application. Confirm rejection.
8. Inspect logout records at the IdP and each application.

## Commands and Code
Inspect cookie presence after each step using developer tools. A summary can be recorded manually.

```text
after_app_logout: app_a_cookie=absent app_b_cookie=present idp_cookie=present
after_idp_logout: app_a_cookie=absent app_b_cookie=absent idp_cookie=absent
```

Purpose: the text records observations. It contains no real values. Expected results depend on configuration. Record what you actually observe.

## Expected Results
Expected results follow.

- Application logout ends only that application session.
- IdP logout ends all sessions when propagation works.
- A forged logout request is rejected.
- Each logout produces an audit record.

## Technical Explanation
Application logout ends the local record only. The IdP session remains. The user can sign into another application silently. This is why a full logout must start at the IdP.

Back-channel logout sends a signed token directly to each application. The application validates it and ends the session. Front-channel logout uses the browser and is less reliable.

A forged logout request must be rejected. Otherwise an attacker could end another user's session. See [[23-Logout-Propagation]] and [[29-Logout-Failures]].

### Additional lab background

### Why logout is distributed

SSO creates several sessions. A Windows logon may exist. The IdP session exists. Each application has a session. Ending one does not end the others.

A logout that ends only the application session is a partial logout. The user can return to the IdP and sign into another application silently. This is the most common user complaint about SSO.

### Front-channel mechanics

Front-channel logout uses the browser. The IdP returns a page containing requests to each application logout endpoint. The browser makes those requests. This works when the IdP cannot reach the applications directly.

A browser privacy feature may block hidden requests. A slow application may cause the chain to stop. A front-channel logout is therefore less reliable.

### Back-channel mechanics

Back-channel logout uses direct requests between servers. The IdP sends a signed logout token. The application validates signature, issuer, audience, and the logout event. It ends the session.

Back-channel is more reliable. It needs network access from the IdP to each application.

### Validating a logout token

A logout token is a signed JWT. It contains an events claim naming the back-channel logout event. It may contain a subject and a session identifier. The application uses these to find the local session.

An unsigned or wrongly addressed token must be rejected. A forged logout is a denial of service against a user.

### The role of timeouts

Applications that do not support logout keep sessions until timeout. A short absolute timeout limits the window. Timeout is the backstop when propagation fails.

### Recording observations

A lab report should list which cookies remained after each logout step. It should record whether each application still worked. It should note the log entries at each participant.

| Step | App A | App B | IdP |
|---|---|---|---|
| App logout | ended | active | active |
| IdP logout | ended | ended | ended |

### Safety note

Use synthetic identities only. Do not paste cookies or tokens into notes. Keep the lab isolated. Clear browser cookies at the end.
### Extended procedure notes

#### Comparing the two logout paths

Perform the exercise twice. In the first run, configure only front-channel logout. In the second run, add back-channel logout. Compare which sessions end.

Front-channel depends on the browser loading each logout endpoint. A privacy setting may block it. Back-channel uses direct requests and is more reliable.

#### Inspecting the logout token

A back-channel logout token is a signed JWT. Decode it in a lab tool. Read the issuer, audience, subject, session identifier, and events claim. Confirm it names the back-channel logout event.

The application must validate the token before acting. A forged token should be rejected.

#### Session identifiers in logout

A logout token may carry a session identifier. The application uses it to find the exact session. Without it, the application may end all sessions for the subject. That is correct for a global logout but wrong for a single-device logout.

#### Verifying cookie removal

After logout, inspect the cookies for all three hosts. An ended session should have no cookie, or a cookie with an expired value. A remaining cookie does not always mean a remaining session; the server record matters more.

Check both. A cookie without a server record is harmless. A server record without a cookie may still be used if an attacker copied the value.

#### Handling failure

If a logout signal is missed, the application session remains. The absolute timeout is the backstop. Record the configured timeout and confirm that an unended session eventually expires.

#### Report structure

A report should include a table of session states after each logout step, the cookies observed, the validation results for the logout token, and the audit records from all participants. It should state which logout model was used.

#### Safety reminder

Use synthetic identities. Do not paste tokens or cookies into the report. Keep the environment isolated. Clear all browser state at the end.

### Further observations and exercises

#### Comparing logout models

Run the exercise with front-channel only, then with back-channel as well. Front-channel depends on the browser loading endpoints. Back-channel uses direct requests. Compare which sessions end reliably.

#### Validating the logout token

A back-channel logout token is signed. Decode it. Read issuer, audience, subject, session identifier, and events claim. Confirm the events claim names back-channel logout. A forged token should be rejected.

#### Session identifier precision

A logout token may carry a session identifier. The application uses it to find the exact session. Without it, the application may end all sessions for the subject. That is correct for global logout but wrong for one device.

#### Cookie removal

After logout, inspect cookies for all three hosts. An ended session should have no usable cookie. A cookie without a server record is harmless. A server record with a copied cookie is still a risk.

#### Timeouts as a backstop

An application that ignores logout keeps its session until timeout. Record the configured absolute timeout. Confirm that the session eventually expires.

#### Audit completeness

Each logout should produce records at the IdP and each application. A missing record means a participant ignored the signal. A correlation identifier ties the records.

#### Final reflection

Logout is distributed because sessions are distributed. A complete logout ends the central session and every dependent session. Validation stops forged requests. Timeouts cover failures.


### Additional exercise detail

#### Front-channel request mechanics

A front-channel logout response contains requests to each application logout endpoint. The browser loads them. Each application clears its session. The IdP cannot confirm that every request succeeded.

#### Back-channel request mechanics

A back-channel request is sent directly to the application. The application validates the token before acting. It returns a status. The IdP knows which applications responded.

#### Session mapping

A logout token may name a session identifier. The application uses it to find the exact session. If it names only a subject, all sessions for that subject are ended. The difference matters on shared devices.

#### Cookie state

An application should clear its cookie on logout. It should also remove the server record. A cookie without a record is harmless. A record with a copied cookie is a risk until it expires.

#### Forged logout

Send an unsigned logout request. Confirm the application rejects it. A forged logout is a denial of service against a user.

#### Report completeness

A complete report lists the session state after each step, the cookies observed, the validation result for the logout token, and the audit records from every participant. It states the logout model used and any sessions that survived.


### Extended reference material

#### Why logout is a distributed problem

SSO creates a central session and several local sessions. Ending one does not end the others. A logout that ends only the application session leaves the IdP session intact. The user can return and sign into another application silently.

#### The two logout channels

Front-channel logout uses the browser. The IdP returns a page with requests to each application. The browser makes those requests. This works without direct network access.

Back-channel logout uses direct requests. The IdP sends a signed token to each application. This is more reliable because it does not depend on the browser.

#### Validating the signal

A logout request must be bound to the user session. A forged request could end another user session. A back-channel token is signed. The application checks issuer, audience, and the logout event.

#### The backstop

An application that cannot receive a logout signal keeps its session until timeout. A short absolute timeout limits the window. Timeout is the backstop when propagation fails.

#### Recording the result

A lab report should show session state after each step. It should list cookies, validation results, and audit records. It should state which logout model was used and which sessions survived.

#### Final check

Confirm that application logout ends only that application, that IdP logout ends all sessions when configured, that forged requests are rejected, and that records exist at every participant.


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


## Verification
Verify the following.

1. After application logout, Application B still works.
2. After IdP logout, neither application works.
3. No session cookie remains for an ended session.
4. The forged request produced an error.
5. Logout records exist at all three participants.

## Troubleshooting
- If IdP logout does not reach applications, check back-channel registration.
- If a cookie remains, check logout cookie clearing.
- If a forged request succeeds, fix token validation.
- If records are missing, check logging configuration.

## Security Considerations
- Use synthetic identities only.
- Do not paste cookies or tokens into notes.
- Keep the lab isolated.
- Clear sessions after the exercise.

## Cleanup
Stop containers with `docker compose down -v`. Clear browser cookies for the lab hosts. Delete temporary files.

## Review Questions
1. Why did Application B survive Application A's logout?
2. Which logout model is more reliable and why?
3. Why must a logout token be validated?
4. What is the backstop when logout propagation fails?
5. How would you prove that logout reached every application?

## References
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [Docker documentation](https://docs.docker.com/) - Docker. Accessed 2026-11-27.
- [Microsoft Learn: OIDC logout](https://learn.microsoft.com/azure/active-directory/develop/v2-protocols-oidc) - Microsoft. Accessed 2026-11-27.
