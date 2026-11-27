---
title: Cross-Tenant Identity Errors
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - multi-tenant
  - tenant-isolation
  - issuer
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 Security Best Current Practice RFC 9700
  - OWASP Tenant Isolation Cheat Sheet
  - NIST SP 800-63-4
---

# Cross-Tenant Identity Errors

> [!info]+ Key idea
>
> A cross-tenant identity error lets a user from one tenant act as a user in another. A missing tenant filter or a shared issuer breaks the boundary. Tenant isolation must be enforced on every lookup.

## Why this note exists

A multi-tenant IdP serves many organisations. A tenant is an isolated organisation with its own users and applications. Isolation is a security boundary. SSO proof must name the correct tenant and applications must check it.

## What can go wrong

- A shared issuer value used for every tenant.
- A token that omits a tenant identifier.
- A user lookup query without a tenant filter.
- An application registered in the wrong tenant.
- A cache key that ignores tenant.
- A session that stores a subject without a tenant.

Each error can merge two tenants. The result is a cross-tenant data leak.

## Diagram of the error

```mermaid
flowchart TD
  A["User in tenant A"] -->|"token with shared issuer"| APP["Application"]
  APP -->|"lookup without tenant filter"| DB["User database"]
  DB -->|"returns account from tenant B"| APP
  APP -->|"access to tenant B data"| A
```

The missing filter is the root cause. The signature and expiry may be valid.

## Tenant-aware validation

A relying party should validate the following.

1. The issuer identifies the correct tenant.
2. The audience names an application in that tenant.
3. The subject is resolved only within the tenant namespace.
4. Every query includes a tenant filter.
5. Every cache key includes the tenant identifier.
6. Every session record includes the tenant.

A test suite should include a negative case with a token from another tenant.

## Identifier namespacing

A subject value may be the same in two tenants. A raw subject identifier is therefore ambiguous. A safe design combines tenant and subject into a namespaced identifier.

A broker may issue an opaque identifier per tenant. It stores the mapping in a protected table. See [[11-Identity-Broker]].

## Real-world scenario

A cloud application uses one database table for all customers. A developer writes a query that looks up a user by subject only. An attacker from tenant A crafts a token with a subject value that matches an administrator in tenant B. The query returns the tenant B administrator. Access is granted.

The fix is a composite query key of tenant and subject. A test should confirm that a token from tenant B is rejected by tenant A.

## Security analysis

Spoofing: an attacker uses proof from another tenant. Validate issuer and tenant.

Tampering: an attacker changes a tenant claim. A signature detects it.

Repudiation: a cross-tenant access is not logged. Log tenant on every decision.

Information disclosure: a query without a filter returns another tenant's data. Always filter.

Denial of service: not the main risk here.

Elevation of privilege: a tenant A user gains tenant B rights. Composite keys and validation prevent it.

Residual risk includes a shared database with weak access controls at the data layer.

## Practical example: tenant-scoped lookup

```python
USERS = {
    ("tenant-a", "synthetic-user-07"): "member",
    ("tenant-b", "synthetic-user-07"): "admin",
}

def role_for(tenant: str, subject: str) -> str | None:
    return USERS.get((tenant, subject))

print(role_for("tenant-a", "synthetic-user-07"))
print(role_for("tenant-b", "synthetic-user-07"))
```

Expected output is `member` then `admin`. The same subject has different roles per tenant. A lookup without the tenant would be ambiguous. Security considerations: the real store must enforce the filter at the data layer.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Using one issuer for all tenants.
- Omitting tenant from a cache key.
- Reusing a raw subject across tenants.
- Testing only the happy path.
- Trusting a tenant claim without signature validation.

## Tenant isolation architecture

A multi-tenant system should isolate identity data at every layer.

The IdP should use a distinct issuer per tenant. Each tenant should have its own signing keys where possible.

The application should store tenant with every subject. Queries should filter by tenant at the database layer, not only in application code.

Caches should include tenant in their keys. A cache key without tenant can return another tenant's data.

Logs should record tenant on every decision. An investigation needs to know which tenant was involved.

## Namespacing strategy

A subject value may repeat across tenants. A safe design uses a composite key.

A broker may map from an upstream issuer and subject to a local opaque identifier. The mapping table includes tenant. See [[11-Identity-Broker]].

An application should never derive tenant from an unvalidated query parameter. Tenant comes from validated proof.

## Testing strategy

A test suite should include negative cases.

1. A token from tenant B presented to tenant A is rejected.
2. A subject that exists in both tenants resolves to the correct account.
3. A cache entry from one tenant is not returned to another.
4. A session from one tenant cannot access another tenant's resource.
5. A logout in one tenant does not end sessions in another.

A green happy path is not enough. The negative cases define the boundary.

## Real-world scenario

A SaaS application uses a shared cache keyed by subject only. A user in tenant A and a user in tenant B share the same subject value. A cache entry created by tenant B is returned to tenant A. The application shows the wrong account data.

The fix is to include tenant in the cache key. A test with duplicate subjects catches the bug.

## Extended discussion

This section covers isolation architecture, namespacing, testing strategy, and worked scenario.

### Isolation architecture

A multi-tenant system should isolate identity data at every layer. The IdP should use a distinct issuer per tenant. The application should store tenant with every subject. Queries should filter by tenant at the database layer. Caches should include tenant in keys. Logs should record tenant.

### Namespacing

A subject value may repeat across tenants. A raw subject is ambiguous. A safe design uses a composite key. A broker may map from issuer and subject to a local opaque identifier.

### Testing strategy

Negative cases define the boundary. Test a token from tenant B at tenant A. Test a subject that exists in both tenants. Test a cache entry from one tenant reaching another. Test a session crossing tenants. Test logout isolation.

### Worked scenario

A SaaS application uses a shared cache keyed by subject only. Two tenants share a subject value. A cache entry from tenant B is returned to tenant A. The fix is to include tenant in the key.

### Residual risk

A shared database with weak data-layer access control can still leak. Application filters are necessary but not sufficient. The data layer should enforce isolation where possible.

## Additional depth

The theme of cross-tenant identity isolation benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Cross-tenant errors merge separate organisations. Use a distinct issuer per tenant, tenant-scoped identifiers, filters on every query, and negative tests.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [OWASP Tenant Isolation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Tenant_Isolation_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [Microsoft Learn: Multi-tenant applications](https://learn.microsoft.com/azure/active-directory/develop/single-and-multi-tenant-apps) - Microsoft. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
