---
title: Device and Application Identity
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Beginner
tags:
  - identity-and-access-management
  - identity-fundamentals
  - device-identity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.w3.org/TR/webauthn-3/
  - https://pages.nist.gov/800-63-4/
---

# Device and Application Identity

> [!info]+ Key idea
>
> A device identity identifies a physical or virtual machine, while an application identity identifies a software program. Both let a system decide whether to trust a request based on what sent it, not only on who the user is.

## Introduction

Access decisions often consider more than the human user. A request may come from a managed laptop or from an unknown device. It may come from an approved application or from a script that mimics it. Identity systems therefore track two more kinds of identity: device identity and application identity.

A device identity represents a machine such as a laptop, phone, server, or Internet of Things (IoT) sensor. An application identity represents a program such as a mobile app, a web client, or a command-line tool. These identities help answer the question "what is making this request" in addition to "who is making it." This note explains how device and application identities work and how they support security decisions. Related notes include [[01-Digital-Identity]], [[03-Workload-and-Service-Identity]], and [[02-Human-and-Machine-Identity]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or private keys in notes or scripts.

## Device Identity

A device identity is a representation of a machine in an identity system. It usually contains a unique device identifier, a set of attributes describing the device, and a credential or certificate that proves the device's identity.

### Attributes of a Device Identity

Common device attributes include:

- A unique device identifier, such as a serial number or a randomly generated identifier.
- The device type, such as laptop, phone, or server.
- The operating system and version.
- The management state, such as enrolled in mobile device management (MDM).
- The compliance state, such as whether disk encryption and patches are present.
- The owner or assigned user.

These attributes feed access decisions. For example, a policy may allow access only from managed, compliant devices. This is a key part of context-aware access, described in [[36-Continuous-and-Context-Aware-Access]].

### How Device Identity Is Established

A device identity is created through enrollment. The organization registers the device and installs a credential. The credential is often a certificate issued by the organization's public key infrastructure (PKI). During enrollment, the device proves it possesses a secret or a manufacturer attestation, and the certificate authority issues a certificate.

The enrollment flow usually follows these steps.

1. The device contacts the enrollment service.
2. The device presents evidence, such as a manufacturer certificate or a one-time enrollment code.
3. The enrollment service verifies the evidence.
4. The certificate authority issues a device certificate.
5. The device stores the certificate and its private key in a protected store, such as a trusted platform module (TPM).

### Device Credentials

Device credentials include:

- X.509 certificates used with mutual transport layer security (mTLS).
- Hardware-backed keys stored in a TPM or secure element.
- Device identifiers combined with attestation statements.

Hardware-backed keys are stronger because the private key cannot be exported. Certificate validation is the subject of Authentication module notes on X.509 and certificate chains.

## Application Identity

An application identity represents a software program. It lets a system recognize a specific client application. In OAuth 2.0, for example, a client application registers with an authorization server and receives a client identifier. The client authenticates to the authorization server using its credentials. The OAuth 2.0 grant defined in RFC 6749 relies on this concept.

### Attributes of an Application Identity

Common application attributes include:

- A client identifier issued during registration.
- A client type, such as public or confidential.
- Allowed redirect uniform resource identifiers (URIs).
- Granted scopes.
- An owner or developer team.

Public clients, such as single-page applications, cannot keep a secret. Confidential clients, such as server-side applications, can. This distinction drives important OAuth security rules. RFC 9700 states that public clients must use Proof Key for Code Exchange (PKCE) and that redirect URI matching must use exact string comparison.

### How Application Identity Is Established

An application identity is created through client registration. The developer registers the application with the authorization server. The server issues a client identifier and, for confidential clients, a secret or a key. The application then uses these credentials when it requests tokens.

Registration should be controlled. Anyone who can register a client can create a convincing application, so organizations review client registrations and restrict who may create them.

## A Mermaid Diagram of Device and Application Identity

The diagram shows how device and application identities feed an access decision alongside the user identity.

```mermaid
flowchart TD
    U["User identity"] --> REQ["Access request"]
    D["Device identity compliance state"] --> REQ
    A["Application identity client id"] --> REQ
    REQ --> P["Policy engine evaluates all identities"]
    P --> DEC["Allow or deny"]
```

A request carries the user identity, the device identity, and the application identity. The policy engine evaluates all three. A valid user on an unmanaged device using an unapproved application may be denied. This is the basis of context-aware access and Zero Trust, described in [[35-Zero-Trust-Identity-Principles]].

## Security Analysis

### Assets

Assets include device certificates, hardware keys, client secrets, and client registration records.

### Threats

- Device spoofing, where an attacker claims a trusted device identity.
- Stolen device certificates or keys.
- Client impersonation, where a malicious application uses another application's client identifier.
- Redirect URI abuse, where a client tricks an authorization server into sending a code to the attacker.
- Unregistered applications that bypass controls.

### Trust Boundaries

The boundary between a device and the network is a trust boundary. Mutual TLS and attestation help establish trust across it. The boundary between an application and an authorization server is another. Client authentication and exact redirect URI matching protect that boundary.

### Mitigations

- Store device keys in hardware-backed modules.
- Validate certificate chains and revocation status.
- Use PKCE for public clients, as required by RFC 9700.
- Use exact string matching for redirect URIs, as required by RFC 9700.
- Review and approve client registrations.
- Check device compliance at each sign-in.

### Residual Risk

A compromised device with a valid certificate may still pass device checks. Continuous monitoring and behavioral signals help detect this. See [[36-Continuous-and-Context-Aware-Access]].

## Practical Example: Evaluating Device Compliance in Python

This example checks a synthetic device record against a simple compliance policy.

### Purpose

To show how device attributes become an access decision input.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class DeviceRecord:
    identifier: str
    managed: bool
    encrypted: bool
    patched: bool

def compliant(device: DeviceRecord) -> bool:
    # Access requires a managed, encrypted, patched device.
    return device.managed and device.encrypted and device.patched

laptop = DeviceRecord("dev-9001", True, True, True)
tablet = DeviceRecord("dev-9002", False, True, False)

print(compliant(laptop))
print(compliant(tablet))
```

### Explanation

The dataclass holds the device attributes. The `compliant` function returns true only when all three security conditions hold. The two synthetic records produce different results. No real device data is used.

### Execution and Expected Output Format

Run with `python device.py`. Illustrative output, not produced here:

```text
True
False
```

### Error Handling

In production, treat missing attributes as non-compliant rather than assuming the best value.

### Security Considerations

The compliance signal must come from a trusted source. A device that reports its own compliance without attestation cannot be trusted.

### Limitations

This example uses a fixed rule. Real policy engines support richer conditions and combine many signals.

### Testing

Assert that a device missing any one control is non-compliant.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Trusting a device identifier without attestation.
- Allowing unregistered client applications.
- Using pattern matching instead of exact matching for redirect URIs.
- Treating a decoded token as proof of application identity.
- Ignoring device compliance in access decisions.

## Summary

Device identities represent machines and application identities represent programs. Both carry attributes that feed access decisions. Device identity is established through enrollment and is often backed by hardware keys and certificates. Application identity is established through client registration and is central to OAuth 2.0. Using these identities alongside the user identity allows policies to consider the full context of a request.

## References

- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual TLS Client Authentication](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
