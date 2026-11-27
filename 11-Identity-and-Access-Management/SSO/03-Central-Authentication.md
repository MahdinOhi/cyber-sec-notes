---
title: Central Authentication
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - centralized-authentication
  - aaa
  - ldap
  - radius
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - RFC 2865 RADIUS
  - RFC 4510 LDAP
---

# Central Authentication

> [!info]+ Key idea
>
> Central authentication moves the decision "is this user genuine" into one shared service. Applications ask that service for proof instead of checking credentials themselves. This gives consistent policy and one place to defend.

## Why this note exists

A small application can store its own users and check its own passwords. That design fails at scale. A company with dozens of applications would maintain dozens of password stores, dozens of password policies, and dozens of reset workflows. Central authentication removes that duplication.

This note explains what central authentication means, how it differs from local and distributed authentication, and what components make it work. It also explains the price of centralisation: a single high-value target and a dependency that must stay available.

## Definition

Central authentication is an arrangement in which one service performs authentication for many relying applications. The service owns the credential store, applies the authentication policy, and returns a result that applications trust.

The central service is often called an identity provider or an authentication server. The applications are relying parties or service providers. The result may be a signed assertion, a token, or a simple accept or reject answer on an internal network.

Three properties define the model.

1. One credential store. Passwords, certificates, or MFA secrets are held in one controlled place.
2. One policy point. Rules about password strength, lockout, and MFA apply everywhere.
3. One audit trail. Authentication events are recorded in one system.

> [!important]+ Authentication is not the same as authorization
>
> A central authentication service answers "who is this user". It does not necessarily answer "what may this user do". Authorization may stay inside each application or move to a separate policy service. See [[04-Authentication-and-Application-Session]].

## Local, central, and distributed authentication

It helps to compare three models.

Local authentication keeps credentials in each application. Each application checks the password. This is simple and works offline. It fails at scale and produces inconsistent policy.

Central authentication keeps credentials in one service. Applications ask the service to authenticate. This gives consistency and central audit. It creates a dependency and a high-value target.

Distributed authentication spreads the decision across cooperating services. Kerberos is a classic example. A key distribution centre issues tickets, and service verifies tickets locally without contacting the centre on every request. Federation is another form of distributed trust. See [[02-Identity-Federation]].

In practice these models overlap. A central IdP may use a distributed Kerberos backend for desktops. An application may do local authorization after central authentication. The labels describe where the credential check happens, not every part of the system.

| Model | Credential store | Policy location | Availability behaviour | Typical use |
|---|---|---|---|---|
| Local | Each application | Each application | Works during network outage | Standalone tools |
| Central | One authentication service | One policy point | New logins fail if service is down | Enterprise SSO |
| Distributed | Coordinating services | Agreed protocol rules | Can survive partial outage | Kerberos realms, federations |

## Architecture

A central authentication system has several logical components. They may run on one host or be split across services.

- A credential repository holds password verifiers, certificate references, or MFA secrets. It must never hold plaintext passwords.
- An authentication service evaluates the presented factor or factors. It applies lockout and policy rules.
- A policy store holds rules about password strength, MFA requirements, and conditions such as time or location.
- A session service creates and tracks IdP sessions after a successful authentication.
- A token or assertion service issues signed proof that applications can verify.
- An audit service records authentication events.
- A directory interface connects the system to user and group data.

The diagram below shows the components and two relying applications.

```mermaid
flowchart TD
  U["User at browser"] -->|"credential and MFA"| AS["Central authentication service"]
  AS -->|"reads verifier"| CR["Credential repository"]
  AS -->|"applies rules"| POL["Policy store"]
  AS -->|"creates session"| SESS["Session service"]
  AS -->|"issues signed proof"| TOK["Token service"]
  AS -->|"writes event"| AUD["Audit service"]
  TOK -->|"proof delivered to"| APP1["Application A"]
  TOK -->|"proof delivered to"| APP2["Application B"]
```

The trust boundary is between the token service and the applications. Applications must verify the proof. They should not assume that a request arrived from the authentication service simply because it claims to have done so.

## The authentication flow

A central authentication flow usually follows these steps.

1. An application receives a request with no local session. It redirects the user to the central service.
2. The central service checks for an existing IdP session cookie.
3. If none exists, the service presents a login form or starts a passwordless method.
4. The user submits a factor. The service looks up the verifier in the credential repository.
5. The service applies policy. It checks lockout state, MFA requirements, and conditions.
6. On success the service creates an IdP session and writes an audit event.
7. The service issues a signed assertion or token.
8. The browser carries the proof back to the application.
9. The application validates the proof and creates a local session.

Steps 4 and 5 are where security lives. A service that checks a password but ignores MFA policy gives a false sense of strength. A service that enforces lockout only in one code path can be bypassed.

## Common central services

Several technologies implement central authentication. Each has a place.

LDAP, the Lightweight Directory Access Protocol, standardised in RFC 4510 and related documents, provides directory access and simple bind operations. It can be used for credential checking but by itself does not provide modern SSO features.

RADIUS, the Remote Authentication Dial-In User Service defined in RFC 2865, centralises authentication and accounting for network access. It is common in VPN and wireless settings. It carries attributes such as a shared secret and an answer of accept or reject.

Kerberos, defined in RFC 4120, provides ticket-based authentication with mutual authentication inside a domain. It is the default mechanism in many Windows domains. See [[15-Kerberos-SSO]].

SAML and OpenID Connect provide web SSO with signed statements. They are the usual choice for applications reached through a browser. See [[12-SAML-for-SSO]] and [[13-OIDC-for-SSO]].

A modern IdP often exposes several of these interfaces at once. It may speak LDAP to an old application, SAML to a legacy portal, and OpenID Connect to a new service. An identity broker can translate between them. See [[11-Identity-Broker]].

> [!warning]+ Do not build credential checks from scratch
>
> Password hashing, MFA secret handling, and cryptographic verification must use maintained libraries. A hand-written verifier is likely to contain timing bugs or logic errors. See the Authentication and MFA categories of this domain for the correct primitives.

## Benefits of centralisation

Central authentication delivers concrete advantages.

- Consistent policy. One password rule and one MFA rule apply to every connected application.
- Faster change. A new MFA method is deployed once and becomes available everywhere.
- Simpler deprovisioning. Disabling an account stops new access across the estate.
- Better detection. Authentication events gather in one place, so unusual patterns are visible.
- Lower application complexity. Applications stop managing password storage and reset flows.

These benefits explain why central authentication is the default in enterprise design. The trade-off is concentration of risk.

## Availability and dependency

A central service is a single point for new logins. If it fails, nobody can start a fresh session. Existing application sessions usually continue because they are independent. This distinction matters during an incident.

Designers reduce the dependency in several ways.

1. Run multiple IdP instances behind a load balancer with a shared session store.
2. Keep application sessions valid until their own expiry so existing work continues.
3. Cache signing keys in applications. Refresh on an unknown key identifier rather than on every request.
4. Set a bounded timeout on calls to the IdP so an application does not hang.
5. Define a break-glass path for emergency access to critical applications.
6. Monitor authentication volume and alert on an abnormal drop.

A cached key is a small trust anchor. If a key is revoked, a cache that never expires will keep trusting it. Set a maximum cache lifetime and support an immediate revocation path.

## Security analysis

The assets in central authentication are the credential repository, the signing key, session cookies, policy rules, and audit records. Each has a threat profile.

Spoofing: an attacker presents stolen credentials or a stolen session cookie. MFA reduces the value of a stolen password. Cookie attributes reduce the value of a stolen identifier. See [[24-Session-Fixation-and-Hijacking]].

Tampering: an attacker changes a policy rule or a token claim. Signatures and access control on the management plane protect these values.

Repudiation: an incomplete audit log prevents investigation. Record issuer, subject, application, method, result, and time.

Information disclosure: a log or an error message leaks a credential or a token. Never print these values.

Denial of service: an attacker floods the login endpoint or the token endpoint. Rate limiting and progressive delay help.

Elevation of privilege: an application accepts proof intended for another audience. Audience validation and narrow client registration prevent this. See [[30-Excessive-Trust]].

The most serious risk is compromise of the central service. An attacker who controls the IdP can authenticate as any user and sign valid statements. No application-level check detects this. Protection of the IdP is therefore the highest priority. See [[25-IdP-Compromise]].

Residual risk includes insider access at the IdP, dependency on the directory backend, and misconfiguration of connected applications. These cannot be removed by protocol design alone.

## Practical example: checking a central policy decision

A lab may record policy decisions in a small JSON file. The script below reads that file and reports whether a synthetic authentication satisfied the policy. It is illustrative code for a learning environment, not a production policy engine.

```json
{
  "subject": "synthetic-user-07",
  "method": "password-plus-totp",
  "policy": {
    "require_mfa": true,
    "allowed_hours": {"start": 8, "end": 18}
  },
  "event_hour": 11
}
```

Purpose: the file describes one authentication event and the policy that applies to it. Prerequisites: a local directory and a text editor. Dependencies: none. All values are synthetic.

```python
import json
import os

path = os.environ["LAB_POLICY_EVENT"]
with open(path, "r", encoding="utf-8") as handle:
    event = json.load(handle)

mfa_ok = (not event["policy"]["require_mfa"]) or "totp" in event["method"]
window = event["policy"]["allowed_hours"]
time_ok = window["start"] <= event["event_hour"] < window["end"]

if mfa_ok and time_ok:
    print("decision: allow")
else:
    print("decision: deny")
```

The script checks two conditions. The first condition requires MFA when the policy says so. The second condition checks the hour against an allowed window. Expected output is `decision: allow` for the sample. If the method is changed to `password-only` or the hour to `20`, the output becomes `decision: deny`.

Security considerations: this example does not implement a real policy engine. It does not check group membership, device state, or risk signals. A production system uses a maintained policy engine and logs the decision. Limitations: the file is static and the time window is simplified. Testing can modify the JSON and confirm both outcomes.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Comparison with password synchronisation

Some organisations try to centralise by copying passwords to each application. This is password synchronisation, not central authentication. The credential still lives in many places. A breach of one application exposes the shared password. Password synchronisation also struggles with MFA because the second factor is not a password that can be copied.

Central authentication keeps the credential in one place and sends only signed proof. This is a stronger model. See [[05-SSO-vs-Password-Synchronization]].

## Common mistakes

- Allowing applications to read the credential repository directly.
- Applying policy only at the login page and not at token refresh.
- Forgetting to log failed authentications.
- Using a single shared service account for all application connections.
- Treating a successful LDAP bind as a complete authentication decision without checking group or MFA policy.
- Letting the central service issue proof without a clear audience value.

## Advanced considerations

At large scale, central authentication faces directory latency, key rotation, and multi-region operation. A read replica of the directory can speed up lookups. Key rotation needs overlapping trust and a tested rollover procedure. Multi-region deployments need a shared session store or sticky routing.

In a Zero Trust design, central authentication is one input. The policy decision also considers device health, network location, and requested resource sensitivity. A central service that returns only a binary result cannot support rich policy. It should release authentication context such as method and time, and let a policy engine decide.

## Inside the credential repository

The credential repository is the most sensitive component of a central authentication service. Its design deserves careful attention.

A password verifier must be a salted, memory-hard hash produced by a maintained function such as Argon2id, bcrypt, scrypt, or PBKDF2. The vault stores the verifier and the salt. It never stores the password itself. When a user authenticates, the service recomputes the verifier from the submitted password and compares it in constant time. See the Authentication category of this domain for the detailed algorithms.

MFA secrets need similar protection. A time-based one-time password (TOTP) shared secret is as sensitive as a password. It should be encrypted at rest with a key held in a separate key service. Recovery codes should also be stored as hashes. A breach of the repository should not hand an attacker usable second factors. See the MFA category of this domain.

Certificates and public keys are less sensitive because they are public. Private keys used for signing assertions are extremely sensitive. They belong in a hardware security module or a managed key service. The authentication service asks the key service to sign a statement. It never handles the private key bytes directly.

Access to the repository should be limited to the authentication service identity. Administrators should use a privileged access path that records each action. A help desk that can read verifiers is a help desk that can impersonate users.

## Directory integration

Central authentication rarely owns all identity data. A directory such as LDAP or Active Directory usually holds user and group objects. The authentication service queries the directory to confirm that an account exists and is enabled.

A typical lookup proceeds as follows.

1. The service receives a submitted identifier.
2. It maps the identifier to a directory distinguished name or searches by a unique attribute.
3. It reads account state, group membership, and attribute values.
4. It applies policy using those attributes.
5. It performs or delegates the credential check.

A subtle risk is the difference between authentication and account state. A correct password for a disabled account must be rejected. A service that checks only the password and ignores the account state creates a serious gap. The same applies to expired accounts and locked accounts.

Directory queries should be bounded. A search with a wide filter can return too many objects and slow the service. A query that follows referrals outside the intended domain can leak information. Use a dedicated service account with read-only rights and a narrow search base.

## Authentication context and step-up

A central service can return more than a simple accept. It can describe how authentication happened. This description is called authentication context or authentication assurance. It may include the method, the time, the number of factors, and whether a phishing-resistant method was used.

Authentication context enables step-up. A user may sign in with a password for routine access. When the user reaches a sensitive action such as changing a recovery method, the application asks the IdP for a fresh authentication with a stronger method. The IdP prompts for MFA and returns a new context. The application grants the sensitive action only after it sees the stronger context.

See the MFA category of this domain for assurance levels and the NIST SP 800-63-4 definitions of acceptable methods. The important design rule is that context must be signed. An unsigned method value can be changed by a client.

## Session propagation between central and local

After central authentication succeeds, two sessions exist. The IdP session records the authentication at the central service. The application session records the decision at the application. These sessions have different lifetimes and different cookies.

The application should bind its local session to the authentication context it received. If a session was created after a single-factor login, a later step-up must be reflected. Some systems store the authentication time and method in the session record and check it at sensitive actions.

When the central service ends the IdP session, applications must be told. OpenID Connect defines front-channel and back-channel logout mechanisms. SAML defines a single logout profile. An application that ignores these signals keeps a live local session after the user believes they have logged out. See [[23-Logout-Propagation]] and [[29-Logout-Failures]].

## Real-world scenario: a mixed estate

Consider a company with three application groups. A legacy intranet uses Integrated Windows Authentication. A SAML portal uses a central IdP. A new customer-facing service uses OpenID Connect.

The company deploys one central IdP connected to its directory. It configures Kerberos for the intranet, SAML for the portal, and OpenID Connect for the new service. All three paths consult the same directory and the same MFA policy. Audit records from all three land in one log store.

An administrator disables a leaver's account in the directory. New logins stop on all three paths within one replication interval. Existing sessions continue until timeout, so the company also runs a session revocation job. This scenario shows why central authentication is valuable and why session handling still needs separate attention.

## Detailed STRIDE review

A structured review of central authentication follows.

Spoofing threats include credential stuffing against the login endpoint and replay of a stolen session cookie. Mitigations include MFA, rate limiting, cookie flags, and device binding where appropriate.

Tampering threats include modification of an unsigned attribute or a policy record. Mitigations include signatures, access control on management interfaces, and integrity monitoring.

Repudiation threats arise when the service records only successful logins. An attacker who fails many times leaves no trace. Mitigations include logging failures with a subject and source address.

Information disclosure threats include verbose errors that reveal whether an account exists. Use a generic error message for both unknown users and wrong passwords.

Denial of service threats include floods against the token endpoint and expensive password hash checks. Use rate limits and a bounded number of concurrent verifications.

Elevation of privilege threats include an application that receives proof without an audience restriction. Use exact client registration and validate every field.

This review shows that central authentication is not one control. It is a collection of controls around one service.

## Operating the service

A central authentication service produces metrics that matter. Authentication success rate, failure rate, MFA challenge rate, lockout count, token issue count, and latency are useful. A sudden change in any of these may signal an attack or a configuration error.

Key management is an operational duty. Signing keys rotate on a schedule. During rotation the service signs with the new key and publishes it. Applications must fetch the new key. An overlap period lets both keys verify. After the overlap the old key is removed. A cutover without overlap breaks logins.

Configuration changes need review. A change to MFA policy affects every application. A change to an accepted issuer affects federation. A change to a redirect address may open a route for token theft. Keep changes in version control and require a second reviewer.

## Additional depth

The theme of central authentication services and protocol choices benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

### Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

Central authentication puts the credential check and the policy in one service. Applications consume signed proof. The model gives consistency, simpler administration, and better audit. Its cost is a high-value target and a dependency that must be engineered for availability.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Lightweight Directory Access Protocol (LDAP): Technical Specification Road Map, RFC 4510](https://www.rfc-editor.org/rfc/rfc4510) - IETF. June 2006. Accessed 2026-11-27.
- [Remote Authentication Dial-In User Service (RADIUS), RFC 2865](https://www.rfc-editor.org/rfc/rfc2865) - IETF. June 2000. Accessed 2026-11-27.
- [The Kerberos Network Authentication Service (V5), RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) - IETF. July 2005. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Microsoft Learn: Authentication in Azure Active Directory](https://learn.microsoft.com/azure/active-directory/authentication/overview-authentication) - Microsoft. Accessed 2026-11-27.
