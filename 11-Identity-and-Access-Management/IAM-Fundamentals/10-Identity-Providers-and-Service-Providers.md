---
title: Identity Providers and Service Providers
module: Identity and Access Management
category: IAM Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - iam-architecture
  - federation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf
  - https://openid.net/specs/openid-connect-core-1_0.html
---

# Identity Providers and Service Providers

> [!info]+ Key idea
>
> An identity provider authenticates entities and issues signed statements about them. A service provider consumes those statements to grant access. This split lets one organization vouch for an identity to another organization without sharing passwords.

## Introduction

Federation solves a recurring problem. A user has an account in one organization but needs access to an application in another. Sharing passwords across organizations is unsafe. Instead, the organization that owns the identity authenticates the user and sends a signed statement to the application. The statement is called an assertion or a token.

The organization that authenticates is the identity provider, abbreviated IdP. The application that consumes the statement is the service provider, abbreviated SP. In OpenID Connect terminology, the identity provider is called the OpenID Provider and the service provider is called the Relying Party. This note explains both roles and the trust between them. Related notes include [[09-Enterprise-IAM-Architecture]], [[14-Provisioning-and-Federation-Services]], and [[15-Token-and-Session-Services]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and local test providers. Never place real credentials, tokens, or personal data in notes or scripts.

## Identity Provider

An identity provider is a service that authenticates entities and issues signed statements about them. Its main duties are:

- Maintain user accounts and credentials.
- Authenticate users through passwords, passkeys, certificates, or multi-factor authentication.
- Determine attributes and assurance levels for the authenticated user.
- Issue assertions or tokens for a specific relying party.
- Support single sign-on, so a user authenticates once and accesses many applications.
- Support single logout where the protocol allows it.

Common standards used by identity providers are SAML 2.0, OpenID Connect, and OAuth 2.0. Kerberos is used in some enterprise environments. Each standard defines its own message formats and endpoints.

### Trust in the Identity Provider

The identity provider is a high-value target. If an attacker compromises it, they can issue valid statements for any user. Identity providers should therefore use strong administrative controls, hardware-backed signing keys, careful key rotation, and extensive monitoring.

## Service Provider

A service provider is an application that relies on statements from an identity provider. Its main duties are:

- Register with the identity provider and exchange metadata or keys.
- Redirect unauthenticated users to the identity provider.
- Receive and validate the assertion or token.
- Create a local session for the user.
- Map asserted attributes to local permissions.
- Enforce access control for the application's resources.

The service provider must never trust a statement without validation. Validation differs by protocol. For SAML, the service provider validates the signature, issuer, audience, destination, time conditions, and InResponseTo where applicable. For OpenID Connect, it validates the ID token signature, issuer, audience, expiration, and nonce, and it retrieves signing keys from a trusted discovery document.

> [!important]+ Never decode and trust
>
> Decoding a JSON Web Token reveals its contents but does not prove they are true. A token must be validated cryptographically and checked against issuer, audience, and time before any claim is used.

## The Federation Relationship

Federation is an agreement between an identity provider and a service provider. The agreement covers technical details and trust.

- Metadata exchange shares endpoints, identifiers, and public keys.
- Signature keys let the service provider verify statements.
- Attribute release policy decides which attributes the identity provider sends.
- Assurance requirements state how strongly the user must be authenticated.
- Session and logout rules define how sessions end.

The identity provider should release only the attributes the service provider needs. Over-release exposes personal data, while under-release prevents the service provider from making decisions.

## A Mermaid Diagram of the Federation Flow

The diagram shows a typical web single sign-on flow.

```mermaid
flowchart TD
    U["User opens application"] --> SP["Service provider"]
    SP --> R["Redirect to identity provider"]
    R --> IDP["Identity provider authenticates user"]
    IDP --> A["Issue signed assertion or token"]
    A --> SP2["Service provider validates statement"]
    SP2 --> S["Create local session"]
    S --> APP["Grant access to application"]
```

The service provider never sees the user's password. It receives a signed statement and validates it. This is the core security benefit of federation. The identity provider remains the only system that handles credentials.

## SAML and OpenID Connect Roles

| Aspect | SAML 2.0 | OpenID Connect |
|---|---|---|
| Identity provider statement | SAML assertion | ID token |
| Service provider name | Service provider | Relying party |
| Access token | Not part of SAML core | OAuth 2.0 access token |
| Metadata | SAML metadata | Discovery document |
| Common use | Enterprise web single sign-on | Web and mobile applications |

SAML is an OASIS standard. OpenID Connect is built on OAuth 2.0, which is defined in RFC 6749. OpenID Connect Core 1.0 defines the ID token and the authentication flow.

## Security Analysis

### Assets

Assets include signing keys, assertions, tokens, metadata, and user attributes.

### Threats

- Assertion replay, where an attacker reuses a captured statement.
- Signature wrapping, where an attacker manipulates the XML structure of a SAML assertion.
- Audience confusion, where a statement intended for one service is used at another.
- Identity provider compromise.
- Malicious service provider that collects attributes.

### Trust Boundaries

The boundary between identity provider and service provider is a formal trust boundary. Every statement crossing it must be validated. Metadata and keys must be obtained from trusted sources and protected from tampering.

### Mitigations

- Validate all required fields before accepting a statement.
- Check InResponseTo and enforce short time windows to prevent replay.
- Use exact audience and destination matching.
- Protect signing keys in hardware or a managed key store.
- Review service provider registrations and attribute release policies.
- Monitor authentication events, described in [[16-Audit-and-Monitoring-Systems]].

### Residual Risk

A trusted identity provider with an compromised administrator can still issue false statements. Elevated monitoring and separation of duties reduce this risk.

## Practical Example: Checking an Audience in Python

This example shows a small validation check for a synthetic token payload. It does not implement cryptography.

### Purpose

To illustrate that a claim must be checked against the expected audience.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
# Synthetic claims only. Signature validation is performed by a maintained library in production.
claims = {
    "iss": "https://idp.example.invalid",
    "aud": "app-checkout",
    "exp": 2000000000,
}

def audience_ok(claims: dict, expected_audience: str) -> bool:
    audience = claims.get("aud")
    if isinstance(audience, str):
        return audience == expected_audience
    return expected_audience in audience if isinstance(audience, list) else False

print(audience_ok(claims, "app-checkout"))
print(audience_ok(claims, "app-other"))
```

### Explanation

The function checks that the audience claim matches the expected value. It handles both string and list forms. Real validation also checks signature, issuer, expiration, and nonce using a maintained library.

### Execution and Expected Output Format

Run with `python audience.py`. Illustrative output:

```text
True
False
```

### Error Handling

Reject a token with a missing or unexpected audience. Never treat a missing claim as a match.

### Security Considerations

Do not implement signature verification from scratch. Use a maintained library that supports the algorithm you expect and rejects unsigned tokens.

### Limitations

This example covers one check only. It is not a token validator.

### Testing

Assert that an empty audience list returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Treating a decoded token as validated.
- Accepting any audience value.
- Skipping time condition checks.
- Allowing arbitrary redirect uniform resource identifiers.
- Releasing all attributes by default.

## Summary

Identity providers authenticate and issue signed statements. Service providers validate those statements and create local sessions. Federation lets organizations share identity without sharing credentials. Both roles carry security duties, and the service provider must validate every statement before trust. Understanding these roles is essential for designing single sign-on and cross-organization access.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
