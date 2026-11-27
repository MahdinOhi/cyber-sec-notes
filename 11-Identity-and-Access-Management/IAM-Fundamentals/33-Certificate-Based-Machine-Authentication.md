---
title: Certificate-Based Machine Authentication
module: Identity and Access Management
category: Machine Identity and Zero Trust
difficulty: Advanced
tags:
  - identity-and-access-management
  - machine-identity
  - certificates
  - mtls
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc5280
  - https://www.rfc-editor.org/rfc/rfc8705
---

# Certificate-Based Machine Authentication

> [!info]+ Key idea
>
> Certificate-based machine authentication proves a machine's identity with a private key and an X.509 certificate. In mutual Transport Layer Security, both client and server present certificates, so each authenticates the other.

## Introduction

Passwords are poor fits for machines. A certificate is stronger. The machine holds a private key that never leaves it, and a certificate authority signs a certificate binding the public key to the machine's identity. When the machine connects to a service, it proves possession of the private key.

This note explains how certificate-based authentication works, how mutual Transport Layer Security (mTLS) uses it, and how to manage the certificate lifecycle. Related notes include [[30-Service-Accounts-and-Workload-Identity]], [[32-Short-Lived-Credentials-and-Workload-Federation]], and [[34-Secret-Management]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real private keys, certificates, or secrets in notes or scripts.

## X.509 Certificates

An X.509 certificate binds a public key to an identity. The certificate contains fields such as the subject, issuer, serial number, validity period, and public key. A certificate authority signs the certificate. RFC 5280 defines the format and path validation rules.

A relying party validates a certificate by:

- Checking the signature chain to a trusted root.
- Checking the validity period.
- Checking revocation status through a certificate revocation list or Online Certificate Status Protocol.
- Checking that the certificate is valid for the intended use and identity.

Do not invent certificate fields. Use standard libraries for generation and validation.

## Mutual TLS

In ordinary Transport Layer Security, the server presents a certificate and the client verifies it. In mutual Transport Layer Security, the client also presents a certificate. The server verifies the client certificate before accepting the connection.

mTLS is widely used for service-to-service communication. In a service mesh, each workload receives a certificate and the mesh enforces mTLS between services. The identity in the certificate drives authorization policy.

### OAuth 2.0 and mTLS

RFC 8705 defines OAuth 2.0 mutual TLS client authentication and certificate-bound access tokens. A client authenticates at the token endpoint with its certificate. The issued token is bound to the client certificate, so a stolen token cannot be used without the private key. This is a form of sender-constrained token, described in [[15-Token-and-Session-Services]].

## The Certificate Lifecycle

- Enrollment. The machine generates a key pair and requests a certificate.
- Issuance. The certificate authority validates the request and issues a certificate.
- Distribution. The certificate and key are delivered securely to the machine.
- Renewal. The certificate is renewed before expiry.
- Revocation. The certificate is revoked if the key is compromised.
- Expiry. The certificate is no longer valid after its validity period.

Short-lived certificates reduce the value of a stolen key. Automated enrollment and renewal are essential at scale.

## A Mermaid Diagram of mTLS Authentication

The diagram shows both sides presenting certificates.

```mermaid
flowchart TD
    C["Client workload with private key and certificate"] --> H["TLS handshake"]
    S["Server with certificate"] --> H
    H --> V1["Client verifies server certificate"]
    H --> V2["Server verifies client certificate"]
    V1 --> OK["Mutual trust established"]
    V2 --> OK
    OK --> API["Authorized API call"]
```

Both sides verify each other's certificate. The client proves possession of its private key during the handshake. The server then uses the client identity for authorization.

## Security Analysis

### Assets

Assets include private keys, certificates, certificate authority signing keys, and revocation data.

### Threats

- Private key theft.
- Missing revocation checks that accept a revoked certificate.
- Weak key generation or storage.
- Expired certificates causing outages.
- Overly broad identity mapping from certificate to permissions.

### Trust Boundaries

The certificate authority is a high-value trust anchor. The handshake is a trust boundary where each side validates the other. Key storage is a boundary that should use hardware or protected key stores where possible.

### Mitigations

- Protect private keys with hardware-backed storage where possible.
- Use short certificate lifetimes and automate renewal.
- Check revocation status.
- Validate the full chain and intended usage.
- Use certificate-bound tokens where appropriate, as described in [[32-Short-Lived-Credentials-and-Workload-Federation]].
- Monitor certificate issuance and use, described in [[16-Audit-and-Monitoring-Systems]].

### Residual Risk

A compromised private key is valid until revocation is detected. Short lifetimes and fast revocation limit exposure.

## Practical Example: Checking Certificate Validity in Python

This example models synthetic certificate metadata and checks validity and revocation.

### Purpose

To show the checks a relying party must perform.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages. Production validation must use a maintained cryptography library.

### Code

```python
from dataclasses import dataclass

@dataclass
class CertificateMeta:
    identifier: str
    not_after: int
    revoked: bool

def acceptable(cert: CertificateMeta, now: int) -> bool:
    return cert.not_after > now and not cert.revoked

cert = CertificateMeta("cert-19001", 2000000000, False)
print(acceptable(cert, now=1999999999))
print(acceptable(cert, now=2000000001))
```

### Explanation

The function checks that the certificate is not expired and not revoked. This is only part of validation. A real verifier also checks the chain and signature.

### Execution and Expected Output Format

Run with `python cert.py`. Illustrative output:

```text
True
False
```

### Error Handling

Treat an unreadable certificate as invalid. Fail closed.

### Security Considerations

Do not store private keys in notes or scripts. Use a key store or vault, described in [[34-Secret-Management]].

### Limitations

This example does not validate signatures or chains. Never implement cryptographic validation from scratch in production.

### Testing

Assert that a revoked certificate is never acceptable.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Storing private keys in source code or images.
- Skipping revocation checks.
- Using long-lived certificates without renewal automation.
- Treating a certificate as authorization without policy.
- Implementing certificate parsing from scratch.

## Summary

Certificate-based machine authentication uses an X.509 certificate and private key to prove identity. Mutual TLS authenticates both sides of a connection. RFC 8705 binds OAuth tokens to client certificates for stronger security. Strong key protection, short lifetimes, revocation checks, and automated renewal keep this model safe.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual TLS Client Authentication and Certificate Bound Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 5246: The Transport Layer Security Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [RFC 6960: Online Certificate Status Protocol](https://www.rfc-editor.org/rfc/rfc6960) — IETF. Accessed 2026-11-27.
