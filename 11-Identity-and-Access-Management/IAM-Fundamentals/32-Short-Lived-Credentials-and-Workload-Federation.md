---
title: Short-Lived Credentials and Workload Federation
module: Identity and Access Management
category: Machine Identity and Zero Trust
difficulty: Advanced
tags:
  - identity-and-access-management
  - machine-identity
  - federation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc8693
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
---

# Short-Lived Credentials and Workload Federation

> [!info]+ Key idea
>
> Short-lived credentials expire quickly, which limits the value of a stolen secret. Workload federation exchanges one platform-issued identity for a credential in another system, so no long-lived secret crosses the boundary.

## Introduction

A static secret in source code is a permanent key. If it leaks, an attacker can use it until someone notices and rotates it. Short-lived credentials change this. They expire in minutes or hours, and they are issued automatically when needed.

Workload federation goes further. A workload in one platform needs access to another platform or cloud. Instead of storing a secret for the second system, the workload presents its home-platform identity and receives a short-lived credential for the target. This note explains the patterns and standards. Related notes include [[31-Kubernetes-and-Cloud-Workload-Identity]], [[30-Service-Accounts-and-Workload-Identity]], and [[34-Secret-Management]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, private keys, or tokens in notes or scripts.

## Short-Lived Credentials

A short-lived credential has a limited lifetime. Examples include:

- A service account token that expires in minutes.
- A cloud token that expires in an hour.
- A dynamically issued database credential that expires after a session.
- A certificate with a short validity period.

Benefits include reduced replay window, automatic rotation, and smaller impact of a leak. Costs include dependence on the issuing service and the need for renewal logic in clients.

### Design Rules

- Choose a lifetime short enough to limit abuse but long enough for normal operations.
- Renew credentials before expiry.
- Revoke credentials when a workload is retired.
- Avoid writing credentials to disk where possible.
- Use audience binding so a token works only at the intended service.

## Workload Federation

Federation lets a workload authenticate to an external system using an identity from its home platform.

The typical flow is:

1. The home platform issues a signed token to the workload.
2. The workload presents that token to the target system's token service.
3. The target system validates the token against a trusted issuer and audience.
4. The target system issues its own short-lived credential.
5. The workload uses the new credential to access the target.

No static secret for the target system is stored in the workload. The trust relationship is configured in the target system, which records which issuer and subject it trusts.

### Token Exchange

RFC 8693 defines an OAuth 2.0 Token Exchange grant. It allows a client to exchange one token for another, with parameters describing the subject token, the desired audience, and the requested token type. This is a common building block for federation.

Security considerations include validating the subject token, restricting which audiences may be requested, and authenticating the client that performs the exchange.

## A Mermaid Diagram of Workload Federation

The diagram shows a token exchange between platforms.

```mermaid
flowchart TD
    W["Workload in home platform"] --> H["Home platform issues signed token"]
    H --> X["Workload requests exchange at target"]
    X --> V["Target validates issuer audience and subject"]
    V --> T["Target issues short-lived credential"]
    T --> A["Workload accesses target resource"]
```

The target validates the home token before issuing its own credential. Trust is established by configuration, not by a shared secret stored in the workload.

## Security Analysis

### Assets

Assets include issuing keys, trust configuration, tokens, and the workloads themselves.

### Threats

- Token theft and replay during the validity window.
- A malicious issuer configuration that accepts false tokens.
- Audience confusion where a token is used at the wrong service.
- Excessive permissions granted to a federated identity.
- A compromised workload that requests credentials for many targets.

### Trust Boundaries

The exchange endpoint is a trust boundary. The target must validate the subject token cryptographically and check issuer, audience, subject, and time. The home platform is another boundary and must attest the workload correctly before issuing a token.

### Mitigations

- Use short lifetimes and audience binding.
- Validate all required claims before exchange.
- Restrict which subjects may exchange tokens.
- Grant narrow permissions in the target.
- Monitor exchange requests and usage, described in [[16-Audit-and-Monitoring-Systems]].
- Prefer standards such as RFC 8693 over custom protocols.

### Residual Risk

A stolen token is usable until expiry. Short lifetimes and sender constraining reduce the window, as described in [[15-Token-and-Session-Services]].

## Practical Example: Checking Token Lifetime in Python

This example checks that a synthetic credential has an acceptably short lifetime.

### Purpose

To verify a short-lived credential policy.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

MAX_LIFETIME = 3600

@dataclass
class Credential:
    identifier: str
    lifetime_seconds: int

def policy_ok(credential: Credential) -> bool:
    return 0 < credential.lifetime_seconds <= MAX_LIFETIME

print(policy_ok(Credential("token-18001", 300)))
print(policy_ok(Credential("token-18002", 86400)))
```

### Explanation

The function accepts only credentials with a lifetime between zero and one hour. The second synthetic credential fails. Real systems also check audience and issuer.

### Execution and Expected Output Format

Run with `python federation.py`. Illustrative output:

```text
True
False
```

### Error Handling

Treat a missing or invalid lifetime as a policy failure.

### Security Considerations

Do not print token values. Use identifiers only.

### Limitations

This example checks lifetime only. Full validation is more complex.

### Testing

Assert that a lifetime of zero returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Hardcoding target-system secrets in workloads.
- Accepting a token without validating issuer and audience.
- Setting lifetimes so long that a leak is damaging.
- Granting broad permissions to federated identities.
- Building custom exchange protocols instead of using standards.

## Summary

Short-lived credentials expire quickly and limit the impact of a leak. Workload federation exchanges a home-platform token for a target credential without storing a static secret. Standards such as RFC 8693 support this pattern. Validation, narrow scope, and short lifetimes are essential.

## References

- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — IETF. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [Kubernetes: Service Account Token Volume Projection](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#service-account-token-volume-projection) — Kubernetes. Accessed 2026-11-27.
