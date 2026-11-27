---
title: Centralized IdP
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - identity-provider
  - centralized-idp
  - architecture
  - high-availability
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OpenID Connect Core 1.0
  - OASIS SAML 2.0
---

# Centralized IdP

> [!info]+ Key idea
>
> A centralized identity provider is the single service that authenticates users and issues signed proof for many applications. It owns the credential store, the session, the signing keys, and the policy. Protecting it is the highest priority in an SSO design.

## Why this note exists

The identity provider sits at the centre of SSO. Everything else depends on it. A reader who understands the IdP understands why SSO is both powerful and dangerous. This note examines the IdP as a system. It describes its components, its deployment, its trust anchors, and its failure modes.

## Definition and role

A centralized IdP is an identity provider that serves an entire organisation or estate from one logical service. It authenticates principals and issues assertions or tokens that relying applications accept.

The word "centralized" describes the logic, not necessarily the physical deployment. One logical IdP may run on several servers in several locations. What matters is that there is one policy, one issuer identity, one credential store, and one set of signing keys.

The IdP has four responsibilities.

1. Authenticate users with the required factors.
2. Maintain the IdP session after authentication.
3. Issue signed proof that describes the authentication.
4. Publish the information applications need to validate that proof.

> [!important]+ The IdP is a high-value target
>
> An attacker who controls the IdP can authenticate as any user and sign valid statements for any application. Application-level validation cannot detect this. See [[25-IdP-Compromise]].

## Components of a centralized IdP

A production IdP is a collection of services. Each has a distinct job.

- The front channel handles browser requests. It serves login pages, accepts credentials, and issues redirects.
- The authentication engine evaluates factors. It calls the credential repository and enforces lockout.
- The credential repository stores verifiers and MFA secrets. It never stores plaintext passwords.
- The directory connector reads user and group data from an external directory.
- The policy engine decides which factors are required and whether conditions are met.
- The session service creates and tracks IdP sessions.
- The token service issues ID tokens, access tokens, or SAML assertions, signed with managed keys.
- The key service holds signing keys and performs signing operations without exposing private keys.
- The discovery or metadata endpoint publishes issuer, endpoints, and public keys.
- The audit service records authentication and administration events.
- The administration plane manages clients, users, policies, and federation links.

The diagram below shows the SSO architecture from the IdP point of view. Two relying applications consume signed proof.

```mermaid
flowchart TD
  U["User at browser"] -->|"login request"| FC["IdP front channel"]
  FC -->|"factor check"| AE["Authentication engine"]
  AE -->|"verifier lookup"| CR["Credential repository"]
  AE -->|"user data"| DC["Directory connector"]
  AE -->|"decision rules"| PE["Policy engine"]
  AE -->|"create session"| SS["Session service"]
  AE -->|"sign proof"| TS["Token service"]
  TS -->|"uses"| KS["Key service"]
  TS -->|"signed proof"| APP1["Application A"]
  TS -->|"signed proof"| APP2["Application B"]
  AE -->|"event"| AU["Audit service"]
  DISC["Discovery and metadata endpoint"] -->|"public keys"| APP1
  DISC -->|"public keys"| APP2
```

The front channel is the only component the browser touches directly. The other components sit behind it. An application never reads the credential repository. It only verifies proof from the token service.

## The session boundary

The IdP maintains its own session. Each application maintains a separate session. The IdP cookie is scoped to the IdP host. Application cookies are scoped to their own hosts. The browser enforces this separation.

The diagram below shows that boundary. It is the same structure introduced in [[01-SSO-Fundamentals]] with the IdP components made explicit.

```mermaid
flowchart LR
  B["Browser"] -->|"IdP cookie"| SSESS["IdP session service"]
  B -->|"App A cookie"| A["Application A session"]
  B -->|"App B cookie"| C["Application B session"]
  SSESS -->|"assertion at login"| A
  SSESS -->|"assertion at login"| C
```

An IdP session does not grant access by itself. The user must still visit an application and present proof. An application session does not prove that the IdP session still exists. This is why logout must be propagated.

## Issuer identity

Every IdP has an issuer identifier. It is a URL that uniquely names the IdP. The issuer appears in tokens and assertions. Applications compare it with the expected value.

The issuer value must be stable. A change breaks every relying party. It must also be exact. A trailing slash or a different hostname causes a mismatch. A common failure is a discovery document that advertises one issuer while tokens carry another. A relying party must reject this.

In a multi-tenant IdP, the issuer may include a tenant path. Each tenant has a distinct issuer value. Applications must be configured for the correct tenant. See [[31-Cross-Tenant-Identity-Errors]].

## Key management

Signing keys are the trust anchor of the IdP. A compromised signing key allows an attacker to forge valid proof. Key management is therefore the most sensitive operational duty.

A well-designed key service has the following properties.

- Private keys never leave a protected boundary. A hardware security module or a managed key service performs signing.
- Public keys are published at a discovery or metadata address.
- Keys have identifiers so relying parties can select the right key.
- Rotation is planned with an overlap window. Old and new public keys are both published during the window.
- Compromise has a revocation path. A removed public key stops validation of statements signed by the compromised key.

A relying party should cache public keys with a bounded lifetime. On an unknown key identifier it should refetch once. A cache that never refreshes breaks after rotation. A cache that refetches on every request creates a dependency on the metadata endpoint.

## Deployment models

A centralized IdP can be deployed in several ways.

- On-premise. The organisation runs the IdP in its own data centre. Control is high. Operational burden is high.
- Cloud-hosted. A vendor runs the IdP as a service. Operations are simpler. The organisation trusts the vendor.
- Hybrid. An on-premise directory synchronises to a cloud IdP. Both worlds coexist. See [[09-Cloud-SSO]].
- Broker model. A broker connects several IdPs and applications. See [[11-Identity-Broker]].

The choice affects where credentials live and who can change policy. A cloud IdP still requires strong administrative controls. Moving the service does not remove responsibility.

## High availability

Because every new login depends on the IdP, availability matters. A typical design uses several instances behind a load balancer. The instances share session state through a replicated store. Signing keys are shared through the key service.

A failure in one instance should not end user sessions. A failure in the session store is more serious. Designers use a replicated store with a quorum and a bounded failover time.

Applications should tolerate a short IdP outage. They keep existing sessions alive until their own timeout. They cache public keys. They do not call the IdP on every request. A design that validates every request against the IdP turns a brief outage into a total outage.

## Security analysis

A STRIDE review of the IdP follows.

Spoofing: an attacker steals credentials or an IdP session cookie. MFA, cookie flags, and risk-based checks reduce this.

Tampering: an attacker changes a token claim or a client registration. Signatures protect tokens. Access control on the administration plane protects registrations.

Repudiation: an incomplete audit log hides an administrator action. Log every configuration change with an actor.

Information disclosure: an error page reveals user existence or a token appears in a log. Use generic errors and strict log filtering.

Denial of service: an attacker floods the login endpoint. Use rate limits and a proof-of-work challenge where appropriate.

Elevation of privilege: an administrator account is compromised. Use privileged access controls and separate administration roles.

The residual risk is concentration. One IdP compromise affects the whole estate. Organisations reduce this with strong administrative isolation, hardware key protection, and careful monitoring.

## Practical example: checking discovery consistency

A relying party should confirm that the issuer in discovery matches the issuer it expects. The script below reads a synthetic discovery document. It uses only the Python standard library.

```json
{
  "issuer": "https://idp.lab.example/realms/cyberlab",
  "authorization_endpoint": "https://idp.lab.example/realms/cyberlab/protocol/openid-connect/auth",
  "token_endpoint": "https://idp.lab.example/realms/cyberlab/protocol/openid-connect/token",
  "jwks_uri": "https://idp.lab.example/realms/cyberlab/protocol/openid-connect/certs"
}
```

Purpose: the document represents the discovery metadata of a lab IdP. Prerequisites: a local IdP and a text editor. Dependencies: none.

```python
import json
import os

expected = "https://idp.lab.example/realms/cyberlab"
with open(os.environ["LAB_DISCOVERY_JSON"], encoding="utf-8") as handle:
    document = json.load(handle)

actual = document.get("issuer")
if actual != expected:
    raise SystemExit("discovery issuer mismatch")
if not document.get("jwks_uri"):
    raise SystemExit("missing jwks_uri")
print("discovery consistent")
```

The script compares the issuer and confirms that a key set address exists. Expected output is `discovery consistent`. A mismatch causes an immediate exit. Security considerations: the script does not fetch the key set or verify signatures. Limitations: it assumes the file came from a trusted source.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Using a generic issuer value shared by all tenants.
- Rotating keys without an overlap window.
- Allowing applications to fetch keys from any address.
- Storing signing keys on a web server.
- Treating the IdP as trusted by default because it is internal.
- Forgetting to review client registrations after an application is retired.

## Detailed authentication flow at the IdP

To understand where controls belong, follow a request through the IdP in detail.

1. An application redirects the browser to the IdP authorization endpoint. The request includes the client identifier, a redirect address, a response type, a scope, and a state value.
2. The front channel parses the request. It rejects unknown client identifiers and redirect addresses that do not match the registered value exactly.
3. The front channel checks for an IdP session cookie. If one exists and is valid, the user is already authenticated. If not, the login page is shown.
4. The user submits a credential. The authentication engine looks up the account in the directory and reads the verifier from the credential repository.
5. The engine checks account state. Disabled, locked, or expired accounts are rejected.
6. The policy engine decides whether MFA is required. It may consider the application, the user's group, the source address, and the requested scope.
7. If MFA is required, the user completes a second factor. The engine validates it with a maintained library.
8. On success the session service creates an IdP session record and sets a cookie.
9. The token service produces signed proof. It includes the issuer, subject, audience, issue time, expiry, and authentication context.
10. The front channel redirects the browser back to the application with the proof or with a code that leads to it.
11. The audit service records the event with subject, client, method, result, and time.

A failure at any step should be explicit. A request with a wrong redirect address must be rejected before any login page appears. A disabled account must be rejected even if the password is correct. A missing MFA factor must not produce a token.

## Client registration

Applications must register with the IdP before they can authenticate users. Registration records the client identifier, the allowed redirect addresses, the allowed grant types, the allowed scopes, and the client authentication method.

Exact redirect address matching is required by current OAuth security guidance. A registered address such as `https://app.lab.example/callback` must match exactly. A request for `https://app.lab.example/callback/attacker` must be rejected. A normalisation step that strips a path or ignores a query can open a token theft route. See [[27-Redirect-Misconfiguration]].

Confidential clients authenticate at the token endpoint with a secret or a private key. Public clients such as single-page applications cannot hold a secret. They must use Proof Key for Code Exchange (PKCE). Current guidance says public clients must use PKCE and authorization servers must support it and mitigate downgrade. See [[13-OIDC-for-SSO]].

Registration should be reviewed. An old registration with a wildcard redirect address is a live vulnerability. A retired application should be removed, not left active.

## Policy enforcement points

Policy in a centralized IdP applies at several points, not only at login.

- At the authorization endpoint, policy decides which factors are required.
- At the token endpoint, policy decides whether a refresh should be allowed.
- At the UserInfo endpoint, policy decides which attributes are released.
- At logout, policy decides which applications are notified.
- At administration time, policy decides who may change configuration.

A design that enforces policy only at login leaves gaps. A long-lived session may outlive the condition that allowed it. A sensitive attribute may be released to a client that should not see it. A configuration change may be made by an under-privileged administrator.

Authentication context helps here. The IdP records how authentication happened and includes that in proof. An application can require step-up for a sensitive action. The IdP must sign the context so it cannot be altered.

## Directory and provisioning integration

The IdP usually relies on an external directory for user data. The directory may be LDAP, Active Directory, or a cloud directory. A connector reads account state and attributes.

Provisioning may be separate. A joiner-mover-leaver process creates and removes accounts in the directory. The IdP then sees the current state. A mismatch between directory and IdP causes ghost access. An account removed from the directory but still cached in the IdP can authenticate until the cache expires.

A good design defines a maximum cache age for directory reads. Short caches improve correctness and increase load. Long caches reduce load and extend the window of stale access. The right value depends on the organisation.

Group membership is a common source of authorization data. The IdP may place groups into tokens. An application then uses them for local authorization. If group membership changes, the token still holds the old value until it expires. Short token lifetimes or a policy re-check reduce this problem.

## Multi-tenancy

A centralized IdP may serve several tenants. A tenant is an isolated organisation or customer within the same service. Each tenant has its own users, policies, and issuer identity.

Tenant isolation is a security boundary. A user in one tenant must never receive proof for another tenant. A token issued for tenant A must be rejected by an application in tenant B.

Controls include a distinct issuer value per tenant, tenant identifiers inside tokens, strict application registration per tenant, and queries that always include a tenant filter. A missing tenant filter is a classic bug. See [[31-Cross-Tenant-Identity-Errors]].

A shared administrator role across tenants is dangerous. An administrator who can change one tenant's configuration should not automatically change another's. Role assignments should be tenant scoped.

## Audit design

An IdP audit record should be complete enough to reconstruct an authentication. Useful fields include a timestamp, an event type, an issuer, a subject identifier, a client identifier, a session identifier that is not the cookie, an authentication method, a result, a source address, and a reason code.

The record must not contain a password, an MFA code, a recovery code, a token, or a private key. A log that contains these values is a credential store with weak protection.

Administrative actions need separate records. A change to a client redirect address, a signing key, a MFA policy, or a federation link is significant. Each should record the actor, the old value, the new value, and a reason.

Logs should be shipped to a separate system. An attacker who controls the IdP should not be able to erase evidence easily. Retention should follow policy and legal requirements.

## Incident response at the IdP

An IdP incident follows a clear sequence.

1. Contain the IdP. Isolate affected instances and preserve logs.
2. Determine whether signing keys were exposed. If so, rotate them.
3. End all IdP sessions. This forces re-authentication.
4. Propagate logout to relying applications.
5. Review audit records for unusual authentication and configuration changes.
6. Rebuild from a known clean state.
7. Restore service with new keys and monitoring.

Applications should be prepared for key rotation. A team that has never tested rotation will discover problems during an incident. Schedule a practice rotation in the lab. See [[25-IdP-Compromise]].

## Real-world scenario: a university IdP

A university runs one IdP for students, staff, and partner researchers. Each group has different MFA requirements. Students use a password and a push factor. Staff with administrative access use a security key. Partners authenticate at their own IdP and federate in.

The IdP publishes discovery metadata. The library portal uses SAML. The learning system uses OpenID Connect. The desktop fleet uses Kerberos through a connector. All three paths consult the same directory.

When a student graduates, a lifecycle process changes their account state. New logins stop. Existing sessions end at their timeout. A session revocation job ends any remaining sessions. This scenario shows how a centralized IdP supports different assurance levels and protocols from one policy point.

## Detailed STRIDE review

Spoofing threats target credentials, MFA, and sessions. Use phishing-resistant methods for privileged users and rotate session identifiers after login.

Tampering threats target tokens and configuration. Use signatures on tokens and review access to the administration plane.

Repudiation threats arise when administrative changes are not logged. Log old and new values for every change.

Information disclosure threats include attribute release and verbose errors. Release only required attributes and use generic error messages.

Denial of service threats target the login and token endpoints. Use rate limiting, bounded concurrency, and a health check that does not expose internals.

Elevation of privilege threats include a compromised administrator or a mis-scoped tenant filter. Use separate admin roles and always filter by tenant.

Residual risk remains because the IdP concentrates authority. The only answer is defence in depth around it.

## Common mistakes revisited

- Publishing a discovery document whose issuer differs from token issuers.
- Rotating keys without notifying relying parties.
- Allowing wildcard redirect addresses in client registrations.
- Storing the client secret in the application source code.
- Skipping account state checks during authentication.
- Using one signing key for every tenant.

## Operational metrics

A healthy IdP produces metrics that reveal problems early and guide response. Authentication success rate and failure rate show whether users can log in. MFA challenge rate shows whether policy is active. Lockout count shows guessing activity. Token issue count shows load. Latency at the token endpoint shows performance.

A sudden drop in success rate may mean a key rotation error. A sudden rise in failures may mean a credential stuffing campaign. A rise in token errors may mean an application changed its configuration. Alerts should be tuned to a baseline so they are actionable.

Metrics must not contain sensitive values. Count events; do not log tokens or passwords.

## Relationships to other components

The IdP does not work alone. It depends on the directory for identity data and on the MFA service for factors. It feeds tokens to applications. It publishes metadata to relying parties. It sends logout signals to applications. It writes events to the audit system.

An identity broker may sit in front of the IdP and translate protocols. A federation gateway may sit beside it and manage partner trust. These components are covered in later notes. The IdP remains the authentication authority in each case.

## Key takeaways

Four rules are worth keeping. They guide both design review and incident response. The IdP is one logical service even when it runs on many servers. Its signing keys are the root of trust. Its session is separate from every application session. Its compromise affects the whole estate. Each of these rules appears again in later notes on security and logout. A lab that practices rotation and logout is worth more than a diagram that assumes they work. The next notes examine the browser and enterprise forms of this architecture.

## Closing perspective

A centralized IdP is the clearest example of the SSO trade-off. It simplifies life for users and administrators. It also creates one place where everything can fail. Good design accepts both facts and engineers accordingly. That means redundant instances, protected keys, complete logs, and tested recovery steps. It also means applications that validate proof rather than trusting location or network. Every later section of this category builds on that principle in a different way.

## Additional depth

The theme of centralized identity provider operations benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

A centralized IdP owns authentication, sessions, signing keys, and policy. It gives consistent SSO across an estate. Its concentration of power makes it the primary security priority.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [JSON Web Key (JWK), RFC 7517](https://www.rfc-editor.org/rfc/rfc7517) - IETF. May 2015. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) - IETF. June 2018. Accessed 2026-11-27.
- [Microsoft Learn: Identity provider best practices](https://learn.microsoft.com/azure/active-directory/develop/identity-platform-integration-checklist) - Microsoft. Accessed 2026-11-27.
