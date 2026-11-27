---
title: Timeout Policy
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - timeout
  - idle-session
  - absolute-session
  - session-policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Session Management Cheat Sheet
  - ISO/IEC 27001 control guidance
---

# Timeout Policy

> [!info]+ Key idea
>
> A timeout policy ends sessions after a period of use. Idle timeout stops an abandoned session. Absolute timeout caps a session no matter how active it is. Both are needed in SSO.

## Why this note exists

Sessions that never end are a liability. A user who walks away leaves a usable credential. An attacker with a stolen cookie has a long window. Timeout policy is the control that limits these risks.

This note explains the types of timeout, how to coordinate them across an SSO estate, and how to set them.

## Idle timeout

Idle timeout ends a session after a period of inactivity. Activity resets the timer. A user who is actively working is not interrupted.

A typical idle timeout for a general application is fifteen to thirty minutes. A high-value application may use a shorter value. A low-value read-only application may use longer.

The activity that resets the timer must be real user activity. A background polling request should not count. A design that resets the timer on every request lets an attacker keep a stolen session alive.

## Absolute timeout

Absolute timeout ends a session at a fixed time after creation. Activity does not extend it. This caps the total lifetime of a session and the usefulness of a stolen identifier.

A typical absolute timeout is eight to twelve hours. A privileged session may be shorter. A design should use both idle and absolute timeout.

After absolute timeout the user must authenticate again. In SSO the IdP may have a valid session. The application can redirect to the IdP and obtain proof silently. This is acceptable if the IdP session is also bounded.

## Coordinating timeouts in SSO

An SSO estate has several sessions. Each has a timeout.

- The IdP session idle and absolute timeouts.
- Each application session idle and absolute timeouts.
- Token lifetimes, which are separate from sessions.

Three coordination patterns exist.

1. IdP timeout longer than application timeout. When the application session expires, the IdP issues proof silently. Smooth but means the IdP session is long lived.
2. IdP timeout shorter than application timeout. The user keeps working after the IdP session ended. Surprising and weaker.
3. Equal timeouts. Predictable but more prompts.

A design should choose deliberately and document the choice. See [[04-Authentication-and-Application-Session]].

## Timeout diagram

The diagram below shows two sessions with different idle timers.

```mermaid
flowchart LR
  A["User authenticates"] -->|"start IdP timer"| B["IdP session 8 hours"]
  A -->|"start app timer"| C["Application session 30 minutes"]
  C -->|"expires first"| D["Silent re-login via IdP"]
  B -->|"expires later"| E["Full login required"]
```

## Setting values

NIST SP 800-63-4 discusses session management. It allows reauthentication after inactivity and sets expectations for secure session handling. An organisation should derive values from its own risk assessment.

Factors that shorten timeouts include data sensitivity, privileged access, and shared workstations. Factors that allow longer timeouts include dedicated devices and low sensitivity.

A recovery or break-glass session should have a short absolute timeout and loud logging.

## Revocation versus timeout

A timeout ends a session automatically. Revocation ends it immediately because of an event. An event might be a user disablement, a detected theft, or a policy change.

Timeout alone is too slow for an incident. Revocation is required. A design should support both. See [[22-Session-Revocation]].

## Security analysis

Spoofing: a stolen cookie is used before timeout. Short idle timeouts reduce the window.

Tampering: a client extends its own timeout. Server-side timers prevent this.

Repudiation: a timeout event is not logged. Log the reason for session end.

Information disclosure: an abandoned session exposes data. Idle timeout limits this.

Denial of service: an attacker forces many session creations. Rate limit.

Elevation of privilege: stale roles persist in a long session. Short absolute timeout and re-checks help.

Residual risk includes a session stolen and used immediately. No timeout prevents that.

## Practical example: timeout evaluation

The following Python function evaluates a session against both timers.

```python
from datetime import datetime, timezone

def parse(value: str) -> datetime:
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

def within_timeout(record: dict) -> bool:
    now = datetime.now(timezone.utc)
    idle_ok = now < parse(record["idle_expires_at"])
    absolute_ok = now < parse(record["absolute_expires_at"])
    return idle_ok and absolute_ok

record = {
    "idle_expires_at": "2030-01-01T00:00:00Z",
    "absolute_expires_at": "2030-01-01T00:00:00Z",
}
print("within policy:", within_timeout(record))
```

Expected output is `within policy: True` for future times. A past idle or absolute time returns `False`. Security considerations: server clocks must be synchronised. Limitations: no activity reset logic is shown.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Using only idle timeout with no absolute ceiling.
- Resetting the timer on background requests.
- Setting different timeouts without understanding the effect.
- Storing the expiry in a client-readable cookie.
- Ignoring clock synchronisation.
- Treating a token expiry as a session timeout.

## Timeouts in tokens versus sessions

A token expiry and a session timeout are different. A token expiry bounds the life of proof. A session timeout bounds the life of local state.

An ID token may expire in minutes while an application session lasts hours. This is correct. The token was evidence at login. The session is the ongoing state.

A refresh token may last longer and renew access tokens. Its lifetime is another timer. A design should document all timers in one place.

## Configuring timeouts in practice

A policy should state the idle and absolute values for each session type. It should state which activity resets the idle timer. It should state what happens at expiry.

A common pattern is an idle timeout of thirty minutes and an absolute timeout of eight hours for a general application. A privileged portal may use fifteen minutes and two hours. A low-risk read-only tool may use longer.

A reauthentication after timeout should use the IdP if a session is valid. If the IdP session is expired, a full login is required.

## Timeouts and user experience

Short timeouts improve security but cause prompts. A user in the middle of a long form may lose work. A design can warn before expiry and offer an extension that is still bounded by the absolute timeout.

An extension must require user action. A silent background extension defeats the policy.

## Clock synchronisation

All timers depend on accurate clocks. Network Time Protocol should synchronise IdP, applications, and session stores. A clock that jumps forward ends sessions early. A clock that drifts back extends them.

A small leeway is acceptable for token validation. It should be bounded and documented.

## Timeout audit events

A timeout event should be logged with the reason. Reasons include idle, absolute, administrative revocation, user logout, and security event. A record that says only session ended cannot support an investigation.

Logs should include a subject and a session identifier that is not the cookie value.

## Testing timeouts

A lab should verify the following.

1. An idle session expires after the configured period.
2. Activity resets the idle timer.
3. Background polling does not reset it.
4. Absolute expiry occurs regardless of activity.
5. A warning appears before expiry where configured.
6. Reauthentication works after expiry.

Use a short test value in the lab so the tests finish quickly.

## Relationship to token lifetimes

A token lifetime bounds the validity of proof. A session timeout bounds the validity of local state. They are independent.

An ID token may expire in minutes. The application session may last hours. This is normal because the token is evidence at login, not a session manager.

A refresh token may last days. It renews access tokens. If it is stolen, an attacker can maintain access. Rotation and sender constraints reduce this. See the OAuth 2.0 category of this domain.

A design document should list every timer in one table. A missing entry is a common source of surprising behaviour.

## Choosing values by risk

A risk assessment should drive timeout values.

| Factor | Effect on timeout |
|---|---|
| Sensitive data | Shorter |
| Privileged role | Shorter |
| Shared workstation | Shorter |
| Dedicated device | May be longer |
| Read-only low impact data | May be longer |
| Regulatory requirement | Follow the rule |

A general application often uses thirty minutes idle and eight hours absolute. A privileged portal may use fifteen minutes and two hours. These are examples, not universal rules.

## Warning and extension

A user in the middle of work may lose data at timeout. A warning shortly before expiry lets the user extend. The extension must reset idle only and must respect the absolute ceiling.

An automatic background extension defeats the policy. A click or a meaningful interaction should be required.

## Timeouts and logout

Timeout and logout are different events. A timeout ends a session automatically. A logout ends it by request. Both should be logged with the reason.

A logout propagation failure leaves a session alive. The timeout is the backstop. A short absolute timeout limits the damage of a missed logout signal. See [[23-Logout-Propagation]].

## Detailed STRIDE review

Spoofing: a stolen cookie is used before timeout. Short idle timeouts reduce the window.

Tampering: a client extends its own timer. Server-side timers prevent this.

Repudiation: a timeout event is not logged. Log reason and subject.

Information disclosure: an abandoned session exposes data. Idle timeout limits this.

Denial of service: an attacker forces many session creations. Rate limit.

Elevation of privilege: stale roles persist in a long session. Short absolute timeout and re-checks help.

Residual risk includes immediate use of a stolen session. No timeout prevents that.

## Deep dive: timeout engineering

### Two timers

Idle timeout ends a session after inactivity. Absolute timeout ends it at a hard ceiling. A design should use both.

Idle timeout alone lets a session live forever with periodic activity. Absolute timeout alone interrupts active users. Together they balance security and usability.

### What counts as activity

A background polling request should not reset the idle timer. Only meaningful user activity should. A design that resets on every request lets an attacker keep a stolen session alive.

### Warning and extension

A warning before expiry lets a user save work. An extension should require a user action. It must respect the absolute ceiling. A silent automatic extension defeats the policy.

### Token timers

A token expiry bounds proof. A session timeout bounds local state. A refresh token has its own lifetime. A design document should list all timers in one table.

### Clock synchronisation

All timers depend on accurate clocks. Network Time Protocol should keep systems synchronised. A small leeway is acceptable for token validation. It should be bounded.

### Timeout versus revocation

A timeout ends a session automatically. Revocation ends it because of an event. An incident requires revocation. Timeout is the backstop.

### Values by risk

A general application may use thirty minutes idle and eight hours absolute. A privileged portal may use fifteen minutes and two hours. These are examples, not rules. A risk assessment should drive the values.

### Logging

A timeout event should record the reason. Reasons include idle, absolute, logout, revocation, and security event. A record that says only session ended cannot support an investigation.

## Additional depth

The theme of session timeout coordination benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Timeout policy limits how long sessions remain usable. Idle timeout ends abandoned sessions. Absolute timeout caps total lifetime. SSO designs must coordinate IdP, application, and token timers deliberately.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [ISO/IEC 27001:2022 control guidance](https://www.iso.org/standard/82875.html) - ISO. 2022. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [Microsoft Learn: Conditional access session controls](https://learn.microsoft.com/azure/active-directory/conditional-access/concept-conditional-access-session) - Microsoft. Accessed 2026-11-27.
- [CISA guidance on session management](https://www.cisa.gov/secure-by-design) - CISA. Accessed 2026-11-27.
