---
title: IdP Compromise
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - idp-compromise
  - signing-key
  - incident-response
  - high-value-target
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - RFC 9700 OAuth Security Best Current Practice
  - OpenID Connect Core 1.0
  - Security Assertion Markup Language (SAML) 2.0
  - Microsoft Learn security guidance
---

# IdP Compromise

> [!info]+ Key idea
>
> An attacker who controls the identity provider can authenticate as any user and sign valid proof for every application. Application-level validation cannot detect a hostile IdP. Protecting the IdP is the highest priority in SSO.

## Why this note exists

SSO concentrates authority in one service. That is efficient and dangerous. This note examines what happens when the IdP is compromised and how an organisation responds.

## What compromise means

An IdP compromise may take several forms.

- An administrator account is taken over.
- A signing key is stolen.
- The IdP software is modified.
- The credential repository is breached.
- The directory connector is abused.
- A federation link is altered.

Each form has a different impact. A stolen signing key lets an attacker issue proof offline. A compromised administrator can change policy and client registrations.

> [!important]+ Validation cannot detect a hostile IdP
>
> A signed assertion from a compromised IdP passes every check. The signature is genuine and the issuer is correct. The only defence is to protect the IdP and to rotate keys when compromise is suspected. See [[06-Centralized-IdP]].

## Attack paths

An attacker may gain control through several paths.

1. Phishing an administrator who has IdP management rights.
2. Exploiting a vulnerability in the IdP software.
3. Stealing a signing key from a poorly protected host.
4. Abusing a service account with excessive directory rights.
5. Modifying metadata to add an attacker-controlled issuer.
6. Using a stolen session to reach the management plane.

A privileged access path with phishing-resistant MFA reduces the first risk. Patch management reduces the second. Hardware key storage reduces the third.

## Impact across the estate

A compromised IdP affects every relying application. The attacker can issue proof for any subject. Applications validate it and create sessions.

Existing sessions may also be at risk. An attacker with management access can end sessions or create new ones. Audit logs may be altered if they stay only at the IdP.

The blast radius is the whole SSO circle. This is the central trade-off of SSO. See [[01-SSO-Fundamentals]].

## Detection

Useful signals include the following.

- A signing key is used from an unexpected process or host.
- An administrator logs in from an unusual location.
- A new client registration appears with a wildcard redirect address.
- A federation link changes without a change ticket.
- Authentication volume spikes for a privileged subject.
- Audit events are missing or out of order.

Logs must be exported to a separate system. An attacker who controls the IdP should not be able to erase evidence easily. See [[36-SSO-Audit-Logging]].

## Incident response

A response follows a clear sequence.

1. Contain the IdP. Isolate affected instances and preserve evidence.
2. Determine whether signing keys were exposed.
3. Rotate signing keys if exposure is possible.
4. End all IdP sessions.
5. Signal relying applications to end their sessions.
6. Revoke tokens and refresh tokens.
7. Review audit records for changes and unusual authentications.
8. Rebuild from a known clean state.
9. Restore service with new keys and heightened monitoring.

Applications must be able to handle key rotation. A team that has never tested rotation will discover problems during an incident.

## Key rotation during a compromise

Planned rotation uses an overlap window. Both old and new public keys are accepted for a period. This prevents outages.

Compromise rotation is different. The old key may be in an attacker's hands. It must be removed immediately. Applications must fetch the new key at once.

A design should support both modes. A planned overlap and an emergency immediate cutover need different configuration.

## Hardening the IdP

Preventive controls include the following.

- Store signing keys in a hardware security module or managed key service.
- Require phishing-resistant MFA for administrators.
- Separate administration roles from everyday accounts.
- Restrict management access to a privileged network path.
- Export logs to an independent system.
- Review client registrations and federation links quarterly.
- Patch the IdP software on a defined schedule.
- Test backup and restore procedures.

Residual risk remains because the IdP is a single authority. Defence in depth reduces the chance of compromise.

## Practical example: detecting a new client registration

A lab may export client registrations as JSON. The script below reports any registration with a wildcard redirect address.

```python
import json
import os

with open(os.environ["LAB_CLIENT_REGISTRATIONS"], encoding="utf-8") as handle:
    clients = json.load(handle)

for client in clients:
    for uri in client.get("redirect_uris", []):
        if "*" in uri:
            print("review:", client["client_id"], uri)
```

Purpose: the script flags a common sign of a malicious registration. Prerequisites: Python 3 and a lab export. Dependencies: none. Expected output lists any suspicious entries; no output means none were found. Security considerations: the file contains no secrets. Limitations: it does not detect a subtle host change.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Keeping signing keys on a web server.
- Allowing password-only administrator login.
- Keeping logs only at the IdP.
- Never practicing key rotation.
- Treating an internal IdP as trusted by default.
- Forgetting to review federation links.

## Attack surface of the IdP

The IdP exposes several interfaces. Each is a potential entry point.

The browser front channel serves login pages and redirects. It is public and receives untrusted input. A vulnerability here may let an attacker bypass authentication.

The token endpoint issues tokens. It accepts codes and client credentials. A flaw may let an attacker exchange a stolen code.

The discovery endpoint publishes keys. A compromise here may let an attacker publish their own key.

The administration plane manages users, clients, and federation links. It is the most sensitive interface. It should be reachable only from a privileged network with strong MFA.

The directory connector reads identity data. A compromised connector may feed false data into decisions.

## Detection engineering

A robust detection programme watches several signals.

- Signing key use from an unexpected process or host.
- New client registrations with unusual redirect addresses.
- Changes to federation metadata or signing certificates.
- Authentication volume spikes for privileged subjects.
- Audit events that are missing or out of sequence.
- Logins from locations that differ from the user's baseline.

Correlation across IdP and application logs is essential. A single IdP event may not reveal the full attack. See [[36-SSO-Audit-Logging]].

## Recovery planning

An organisation should prepare before an incident.

1. Document the key rotation procedure and test it.
2. Keep an independent copy of audit logs.
3. Maintain a list of all relying applications and their owners.
4. Define a global revocation procedure.
5. Prepare a clean rebuild image.
6. Schedule a practice incident exercise.

A team that has never practiced rotation will struggle during a real compromise.

## Hardening checklist

- Hardware-backed signing keys.
- Phishing-resistant MFA for all administrators.
- Separate everyday and administrative accounts.
- Restricted management network path.
- Log export to an independent system.
- Quarterly review of clients and federation links.
- Timely patching.
- Tested backup and restore.
- Least privilege for service accounts.

## Real-world scenario

An administrator at a company falls for a phishing page and enters credentials and a one-time code. The attacker gains access to the IdP management plane. They register a new client with a wildcard redirect address and begin issuing tokens.

Detection catches the new registration within minutes. The team disables the administrator account, removes the client, rotates the signing key, and ends all sessions. Applications fetch the new key. No data is lost.

The response worked because rotation had been practiced and logs were exported.

## Extended discussion

This section covers signing key protection, detection engineering, recovery planning, and a worked scenario.

### Signing key protection in detail

The signing key is the root of trust. A private key on a web server can be read by anyone who compromises that host. A hardware security module or a managed key service keeps the key in a protected boundary. The IdP asks the key service to sign. The key never appears in application memory.

A key identifier lets relying parties select the right key. A rotation publishes a new key with a new identifier. Relying parties fetch it on first use.

### Detection engineering

A detection programme watches several signals. A signing key used from an unexpected process is suspicious. A new client registration with a wildcard redirect is suspicious. A federation certificate change without a ticket is suspicious. A spike in authentication for a privileged subject is suspicious.

Correlation across IdP and application logs is essential. A single IdP event rarely shows the whole attack. A correlation identifier links them.

### Recovery planning

An organisation should prepare before an incident. Document the rotation procedure and test it. Keep independent audit logs. Maintain a list of relying applications and owners. Define global revocation. Prepare a clean rebuild image. Schedule a practice exercise.

A team that has never practiced rotation will struggle during a real compromise. A lab exercise makes the steps familiar.

### Worked scenario

An administrator falls for a phishing page. The attacker gains the management plane. They register a client with a wildcard redirect and issue tokens.

Detection catches the new registration. The team disables the administrator, removes the client, rotates the key, and ends all sessions. Applications fetch the new key. The response works because rotation was practiced and logs were exported.

### Residual risk

No application-level check detects a valid statement from a hostile IdP. This is the unavoidable cost of central trust. The only answer is defence in depth around the IdP.

## Additional depth

The theme of IdP compromise response benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

An IdP compromise defeats application-level validation because the attacker can issue genuine proof. The response is containment, key rotation, session revocation, and rebuild. Prevention focuses on keys, administrators, logs, and patching.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [Microsoft Learn: Security best practices for identity](https://learn.microsoft.com/azure/active-directory/develop/identity-platform-integration-checklist) - Microsoft. Accessed 2026-11-27.
- [CISA Secure by Design](https://www.cisa.gov/secure-by-design) - CISA. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
