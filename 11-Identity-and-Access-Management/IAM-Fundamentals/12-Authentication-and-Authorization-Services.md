---
title: Authentication and Authorization Services
module: Identity and Access Management
category: IAM Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - iam-architecture
  - authentication
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://pages.nist.gov/800-63-4/
  - https://www.rfc-editor.org/rfc/rfc6749
---

# Authentication and Authorization Services

> [!info]+ Key idea
>
> Authentication services establish who an entity is. Authorization services decide what that entity may do. They are separate functions, and a secure system keeps them separate even though they are often provided by the same platform.

## Introduction

The phrase authentication and authorization appears so often that people sometimes treat it as one idea. It is not. Authentication verifies an identity. Authorization grants or denies access to a resource. Confusing the two leads to systems that grant access based on a valid login alone.

This note explains both services, the artifacts they produce, and how they interact in an enterprise architecture. Related notes include [[07-Identity-vs-Account-vs-Principal-vs-Credential]], [[13-PDP-PEP-PIP-PAP]], and [[15-Token-and-Session-Services]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or tokens in notes or scripts.

## Authentication Services

An authentication service verifies that an entity controls the credential bound to an identity. Its inputs are an identifier and a credential, plus any additional factors. Its output is an authenticated session or a token that proves authentication happened.

### Authentication Steps

1. The entity claims an identifier.
2. The service retrieves the identity record and its credential data.
3. The entity presents proof, such as a password, a passkey assertion, or a certificate.
4. The service verifies the proof using a maintained library.
5. The service applies policy, such as multi-factor authentication or risk checks.
6. On success, the service creates a session and issues any tokens.
7. The service records the event in the audit trail.

NIST SP 800-63-4 defines authenticator assurance levels that describe how strongly authentication must be performed. WebAuthn Level 3, a W3C Recommendation dated 25 August 2026, defines a phishing-resistant method using public key cryptography. Registration uses `navigator.credentials.create()` and authentication uses `navigator.credentials.get()`.

### Authentication Artifacts

- A session identifier stored in a cookie or server-side store.
- An ID token in OpenID Connect that proves authentication.
- An access token in OAuth 2.0 that authorizes API access.
- A SAML assertion carrying authentication status.

An ID token proves authentication. An access token authorizes API access. Treating an access token as proof of authentication is a common mistake.

## Authorization Services

An authorization service decides whether an authenticated entity may perform an action on a resource. Its inputs are the subject, the action, the object, and the context. Its output is allow or deny.

### Authorization Inputs

- Subject attributes, such as role, department, and clearance.
- Action, such as read, write, or delete.
- Object attributes, such as owner, classification, and tenant.
- Context, such as time, device compliance, and network location.
- Policy rules that combine these inputs.

### Authorization Architecture

Authorization is commonly implemented with a policy decision point and a policy enforcement point. The decision point evaluates policy. The enforcement point applies the decision at the resource. These components are described in [[13-PDP-PEP-PIP-PAP]].

## A Mermaid Diagram of the Two Services

The diagram shows the sequence from credential to access.

```mermaid
flowchart TD
    U["User or workload"] --> C["Present identifier and credential"]
    C --> AS["Authentication service verifies credential"]
    AS --> T["Session or token issued"]
    T --> AZ["Authorization service evaluates policy"]
    AZ --> P["Policy decision allow or deny"]
    P --> R["Enforcement point at resource"]
```

Authentication comes first and produces a token or session. Authorization then evaluates policy using that token and the resource context. The enforcement point applies the verdict. Notice that a valid token does not guarantee access. The policy decision can still deny.

## How the Services Interact

The two services exchange information through tokens and attributes.

- Authentication produces an identity identifier and attributes.
- Authorization consumes those attributes to make a decision.
- Both services write audit events.

In a federated design, the identity provider performs authentication and issues a token. The service provider validates the token and performs authorization locally. In a centralized design, a policy engine performs authorization for many applications. Both patterns are valid, but the boundary between the services must remain clear.

> [!important]+ Token validation is required
>
> A service provider must validate a token against signature, issuer, audience, and time before using its attributes. Decoding a token without validation is not authentication.

## Security Analysis

### Assets

Assets include credentials, sessions, tokens, policy rules, and audit events.

### Threats

- Session hijacking through stolen cookies.
- Token theft and replay.
- Broken access control where authorization is skipped.
- Privilege escalation through manipulated attributes.
- Authentication bypass through logic errors.

### Trust Boundaries

The boundary between authentication and authorization is a trust boundary. Authorization must trust only validated authentication artifacts. The boundary between an application and a policy engine is another. The enforcement point must apply the decision faithfully.

### Mitigations

- Use short-lived, sender-constrained tokens where practical.
- Validate every token before use.
- Enforce authorization at every resource boundary, not only at login.
- Apply deny by default.
- Log both authentication and authorization events.
- Use phishing-resistant authentication for privileged access.

### Residual Risk

A compromised session can still be used until it expires or is revoked. Continuous evaluation helps, as described in [[36-Continuous-and-Context-Aware-Access]].

## Practical Example: Separating Authentication and Authorization in Python

This example shows two distinct functions with different responsibilities.

### Purpose

To demonstrate that a valid identity does not automatically grant access.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages. Production authentication must use maintained libraries.

### Code

```python
from dataclasses import dataclass

@dataclass
class Identity:
    identifier: str
    role: str

def authenticate(claimed_id: str, credential_valid: bool) -> Identity | None:
    # Placeholder: a real service verifies a credential with a maintained library.
    if credential_valid:
        return Identity(claimed_id, "viewer")
    return None

def authorize(identity: Identity, required_role: str) -> bool:
    return identity.role == required_role

user = authenticate("user-3001", True)
print(user is not None)
print(authorize(user, "admin") if user else False)
```

### Explanation

The `authenticate` function returns an identity when the credential is valid. The `authorize` function checks the role. The synthetic user authenticates but is not authorized as an administrator. This shows the separation clearly.

### Execution and Expected Output Format

Run with `python services.py`. Illustrative output:

```text
True
False
```

### Error Handling

Reject authentication when the credential check fails. Deny authorization when the identity is missing.

### Security Considerations

Never implement credential verification from scratch. The boolean parameter here is illustrative only.

### Limitations

This example omits session handling, token validation, and context. Real services are far more complex.

### Testing

Assert that authenticate returns `None` for an invalid credential.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Treating a successful login as authorization.
- Using an access token as proof of authentication.
- Skipping authorization checks on internal application programming interfaces.
- Implementing password hashing or token validation from scratch.
- Logging credentials or tokens.

## Summary

Authentication services verify credentials and produce sessions or tokens. Authorization services evaluate policy and decide access. They are distinct functions with distinct outputs. Keeping the boundary clear prevents the common error of granting access based only on a valid login. Both services must validate inputs, apply least privilege, and record audit events.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
