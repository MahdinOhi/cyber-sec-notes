---
title: SAML SSO Integration
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - saml
  - integration
  - assertion
  - metadata
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - OASIS SAML Bindings
  - OWASP SAML Security Cheat Sheet
  - NIST SP 800-63-4
---

# SAML SSO Integration

> [!info]+ Key idea
>
> SAML SSO integration requires an exact metadata exchange and validation of signature, issuer, audience, destination, time conditions, and InResponseTo before a session is created.

## Why this note exists

This note collects the practical steps for SAML SSO. Protocol depth is in [[12-SAML-for-SSO]] and the SAML category.

## Prerequisites

- A local SAML identity provider.
- An application that can act as a service provider.
- Exchanged metadata with synthetic entities.
- A maintained SAML library.

## Integration steps

1. Generate a signing certificate for the lab IdP.
2. Publish IdP metadata with the entity identifier, endpoints, and certificate.
3. Register the application at the IdP with an exact assertion consumer service address.
4. Import IdP metadata into the application. Check the issuer before import.
5. Configure the application entity identifier and attribute mapping.
6. Start an SP-initiated login.
7. The IdP authenticates the user and returns a signed response.
8. Validate signature, issuer, audience, destination, time conditions, and InResponseTo.
9. Map the subject to a local account.
10. Create a session and log the event.

## Validation checklist

Validation must include the following.

- The response or assertion is signed with the expected certificate.
- The issuer matches the pinned value.
- The audience restriction names this application.
- The destination matches the assertion consumer address.
- The time window contains the current time.
- InResponseTo matches a request this application made.
- Required attributes are present.

## Metadata handling

A metadata document is a trust anchor. Read it before import. Pin the expected issuer. A certificate change needs review.

A planned rotation uses an overlap window. Both old and new certificates are accepted for a period. A compromise requires immediate removal of the old certificate.

## Common errors

- Signature wrapping from a permissive parser.
- A missing audience check.
- Clock skew causing time failures.
- A replayed assertion accepted because InResponseTo was ignored.
- An assertion logged in full.

## Practical example: condition check

```python
from datetime import datetime, timezone

def parse(v: str) -> datetime:
    return datetime.fromisoformat(v.replace("Z", "+00:00"))

def ok(issuer: str, audience: str, window: dict) -> bool:
    if issuer != "https://idp.lab.example":
        return False
    if audience != "https://app.lab.example":
        return False
    now = datetime.now(timezone.utc)
    return parse(window["not_before"]) <= now < parse(window["not_on_or_after"])

print(ok("https://idp.lab.example", "https://app.lab.example",
         {"not_before": "2030-01-01T00:00:00Z", "not_on_or_after": "2030-01-02T00:00:00Z"}))
```

Expected output is `True` for a future window. Security considerations: signature validation remains mandatory.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Extended integration guidance

### Metadata exchange in detail

A SAML metadata document declares an entity identifier, endpoints, name identifier formats, and signing certificates. Each side imports the other's document.

The entity identifier is the issuer anchor. A document with an unexpected identifier must be rejected. A certificate in the document becomes the trust anchor for signatures.

A planned rotation uses an overlap window. Both old and new certificates are accepted for a period. A compromise requires immediate removal of the old certificate.

### SP initiated versus IdP initiated

An SP initiated flow begins at the application. The application creates an AuthnRequest with an identifier. The response carries InResponseTo. This is the recommended flow.

An IdP initiated flow begins at the IdP. There is no request identifier. The application cannot check InResponseTo. It must rely on time windows and replay detection. This is weaker.

### XML signature safety

XML signatures are subtle. Canonicalisation converts XML into a standard form before hashing. A mismatch between signer and verifier causes failures.

Signature wrapping attacks add extra elements so the verified part differs from the consumed part. Use a maintained library that validates the exact element and rejects unexpected structure.

### Validation order

A service provider should check the following in order.

1. Signature with the expected certificate.
2. Issuer against the pinned identifier.
3. Audience restriction naming this service provider.
4. Destination matching the assertion consumer service.
5. Time conditions with bounded leeway.
6. InResponseTo matching an outstanding request.
7. Required attributes and their values.

A failure at any step rejects the response. No partial acceptance.

### Attribute mapping

An assertion carries attributes. The application should map only the attributes it needs. An unknown value should be rejected or ignored rather than trusted.

A pairwise persistent identifier is best for privacy. It differs between service providers and prevents correlation.

### Common problems

A missing audience check enables cross-application replay. A permissive parser enables wrapping. Clock skew causes false expiry failures. A long validity window increases replay risk. Logging full assertions leaks attributes.

### Testing checklist

- Valid assertion accepted.
- Bad signature rejected.
- Wrong issuer rejected.
- Wrong audience rejected.
- Expired assertion rejected.
- Replayed assertion rejected.
- Logout works.

## Extended discussion

This section covers metadata, flow choice, XML safety, validation order, and testing.

### Metadata in detail

Metadata declares entity identifier, endpoints, name formats, and certificates. Read it before import. Pin the issuer. A rotation uses an overlap window. A compromise requires immediate removal.

### Flow choice

SP initiated flows begin at the application and carry InResponseTo. They are recommended. IdP initiated flows lack a request identifier and rely on time windows and replay detection.

### XML safety

Canonicalisation converts XML to a standard form before hashing. A mismatch causes failures. Signature wrapping attacks add elements so the verified part differs from the consumed part. Use a maintained library.

### Validation order

Check signature, issuer, audience, destination, time conditions, InResponseTo, and required attributes. A failure at any step rejects the response.

### Attribute mapping

Map only needed attributes. An unknown value should be rejected or ignored. A pairwise persistent identifier protects privacy.

### Testing

Test valid assertion, bad signature, wrong issuer, wrong audience, expired assertion, replay, and logout.

## Additional depth

The theme of SAML SSO integration benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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


### Final integration reminder

A SAML integration is complete only when both the happy path and the negative cases pass. Confirm that an assertion with a wrong audience is rejected, that a replayed response is rejected, and that a forged signature is rejected. Confirm that logout ends the local session. Keep the metadata current and review certificate changes. Never log a full assertion, because it carries attributes that may be sensitive.


## Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

SAML SSO integration depends on careful metadata exchange and full validation of every condition before a session is created.

## References

- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [SAML Bindings for HTTP](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) - OASIS. March 2005. Accessed 2026-11-27.
- [SAML Web Browser SSO Profile](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) - OASIS. March 2005. Accessed 2026-11-27.
- [OWASP SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [XML Signature Syntax and Processing](https://www.w3.org/TR/xmldsig-core1/) - W3C. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Learn: SAML integration](https://learn.microsoft.com/azure/active-directory/develop/authentication-vs-authorization) - Microsoft. Accessed 2026-11-27.
