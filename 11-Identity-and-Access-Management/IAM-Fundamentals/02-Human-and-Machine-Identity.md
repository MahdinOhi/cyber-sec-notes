---
title: Human and Machine Identity
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Beginner
tags:
  - identity-and-access-management
  - identity-fundamentals
  - machine-identity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://pages.nist.gov/800-63-4/
  - https://csrc.nist.gov/publications/detail/sp/800-63-4/final
---

# Human and Machine Identity

> [!info]+ Key idea
>
> Identities belong to both people and non-human entities. Human identities represent people and rely on proofing and credentials a person can present. Machine identities represent software, services, and devices and rely on keys, certificates, and tokens that systems present automatically.

## Introduction

Early computer systems served people. Every identity in those systems represented a human user who typed a username and password. Modern systems are different. Applications call other applications, containers start and stop, and automated jobs move data between clouds. Each of these non-human actors needs an identity so that the system can decide what it may access. This note compares human identities and machine identities. It explains how each is created, what credentials each uses, and why they require different controls. Related notes examine [[03-Workload-and-Service-Identity]], [[04-Device-and-Application-Identity]], and the foundational [[01-Digital-Identity]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, private keys, or tokens in notes or scripts.

## Human Identities

A human identity represents a person. The person interacts with a system through a browser, a client application, or a command line. The identity record holds attributes about the person, such as name, email address, and department.

### How Human Identities Are Established

Human identities are created through enrollment. An administrator or a self-service process collects information and verifies it. The level of verification depends on the assurance required. NIST Special Publication 800-63-4 defines identity proofing as the process of collecting and verifying information about a person to a required level of assurance. Assurance levels are described in [[06-Identity-Proofing-and-Assurance]].

The enrollment steps are usually these.

1. The person provides claimed attributes, such as a name and an email address.
2. The system verifies the attributes. A low-assurance system may send a confirmation link to the email address. A high-assurance system may check a government document and compare a photograph.
3. The system creates an identifier and stores the verified attributes.
4. The person registers a credential, such as a password or a passkey.
5. The system grants initial access based on role or group membership.

### Credentials Used by Humans

Human credentials are things a person can present. Common examples include:

- Passwords and passphrases.
- One-time codes from an authenticator application.
- Passkeys and hardware security keys based on the WebAuthn standard.
- Certificates stored on smart cards.

Human credentials are often subject to multi-factor authentication (MFA). MFA combines two or more factors, such as something the user knows and something the user has. Strong phishing-resistant methods such as passkeys are preferred. The Authentication and MFA modules cover these in depth.

### Characteristics of Human Identities

Human identities have several recognizable traits.

- They are relatively few in number. A company may have thousands of employees.
- They change slowly. A person joins, changes role, and leaves.
- They are interactive. A person is present when the credential is used.
- They are subject to human behavior. People forget passwords, click phishing links, and reuse credentials.
- They carry personal data, which brings privacy obligations.

## Machine Identities

A machine identity represents a non-human entity. The entity may be a service, an application, a container, a virtual machine, a device, or an automated script. Machine identities are sometimes called non-human identities or workload identities.

### How Machine Identities Are Established

Machine identities are usually created automatically. When a workload is deployed, the orchestration platform creates an identity and attaches a credential. There is no person to answer email confirmation. Instead, trust comes from the platform and from cryptographic material.

Common creation patterns include:

- A cloud platform assigns a managed identity to a virtual machine or function.
- A container platform mounts a service account token into a pod at runtime.
- A deployment pipeline registers a client and stores the resulting secret in a vault.
- A device receives a certificate during manufacturing or enrollment.

These patterns are examined in [[31-Kubernetes-and-Cloud-Workload-Identity]] and [[30-Service-Accounts-and-Workload-Identity]].

### Credentials Used by Machines

Machine credentials are artifacts that software can present without human interaction. Common examples include:

- API keys and client secrets.
- Private keys paired with certificates for mutual Transport Layer Security (mTLS).
- Short-lived tokens issued by a cloud metadata service or a token broker.
- JSON Web Tokens (JWTs) signed by an issuer and presented as bearer credentials.

Machine credentials should be short-lived and automatically rotated. Long-lived static secrets are a major risk because they can leak into source code, logs, or container images. Rotation and federation are described in [[32-Short-Lived-Credentials-and-Workload-Federation]]. Secret storage is described in [[34-Secret-Management]].

### Characteristics of Machine Identities

Machine identities differ sharply from human identities.

- They are numerous. A single application may create thousands of workload identities.
- They change quickly. Containers may live for minutes.
- They are non-interactive. No person is present when the credential is used.
- They are highly privileged. A service account often holds broad permissions across many systems.
- They are often over-permissioned and under-reviewed, because no one owns them.

## Comparison of Human and Machine Identities

The following table highlights the key differences.

| Aspect | Human identity | Machine identity |
|---|---|---|
| Represents | A person | A service, device, workload, or process |
| Created by | Enrollment or provisioning | Automation or orchestration platform |
| Proofing | Verify person's attributes and documents | Verify platform attestation and configuration |
| Typical credential | Password, passkey, one-time code, smart card | API key, certificate, signed token |
| Lifetime | Months to years, changing slowly | Seconds to months, often short-lived |
| Volume | Thousands | Tens of thousands or more |
| Authentication style | Interactive | Non-interactive and automatic |
| Main risk | Phishing and credential theft | Secret leakage and excessive privilege |
| Governance owner | Manager or identity team | Service owner or platform team |

## A Mermaid Diagram Comparing the Two Paths

The diagram below shows how human and machine identities reach an access decision through different credential paths.

```mermaid
flowchart TD
    P["Person"] --> HP["Human identity enrollment"]
    HP --> HC["Human credential passkey or password"]
    HC --> AUTH["Authentication service"]
    W["Workload deployment"] --> MI["Machine identity assignment"]
    MI --> MC["Machine credential token or certificate"]
    MC --> AUTH
    AUTH --> DEC["Access decision"]
```

Both paths converge at the authentication service and the access decision. The difference lies in how the identity is created and what credential it presents. A human proves control through an interactive ceremony. A machine proves control through cryptographic material that the platform supplies. Because both end at the same decision point, both must be governed by the same policy framework, described in [[13-PDP-PEP-PIP-PAP]].

## Why the Distinction Matters for Security

Treating machine identities like human identities creates security gaps. A password policy with a ninety-day rotation rule makes sense for a person but is impractical for a container that lives for five minutes. Conversely, letting a service account hold a static key forever is dangerous because a leaked key grants access indefinitely.

Effective programs apply different controls to each type.

For human identities:

- Require phishing-resistant MFA for privileged access.
- Apply risk-based or adaptive authentication.
- Enforce strong proofing at enrollment.
- Train users to recognize phishing.

For machine identities:

- Prefer short-lived, automatically rotated credentials.
- Bind credentials to workload identity through platform attestation.
- Scope permissions tightly to the specific workload.
- Inventory every machine identity and assign an owner.
- Monitor usage for anomalies, such as a key used from an unexpected location.

## Security Analysis

### Assets

Human identity assets include personal attributes and human credentials. Machine identity assets include keys, certificates, tokens, and service account records.

### Threats

Human identities face phishing, credential stuffing, social engineering, and password reuse. Machine identities face secret leakage in code repositories and logs, token theft, workload impersonation, and privilege escalation through over-permissioned service accounts.

### Trust Boundaries

When a machine presents a token to a service, the token crosses a trust boundary. The service must validate the token's signature, issuer, audience, and expiration. Decoding a token without validating it is never acceptable. Token handling is described in [[15-Token-and-Session-Services]].

### Mitigations

For human identities, use MFA, strong proofing, and user education. For machine identities, use short-lived credentials, workload federation, and vaulting. Federation is covered in [[32-Short-Lived-Credentials-and-Workload-Federation]]. Certificate-based machine authentication is covered in [[33-Certificate-Based-Machine-Authentication]].

### Residual Risk

A machine identity with broad permissions remains dangerous even with a short-lived credential, because the credential still grants those permissions during its lifetime. Least privilege is therefore essential. Separation of duties and least privilege are discussed in [[26-Separation-of-Duties-and-Least-Privilege]].

## Practical Example: Classifying Identities in Python

This example classifies a mixed set of synthetic identities as human or machine and reports the credential type.

### Purpose

To show how a program can distinguish identity types and flag risky long-lived machine credentials for review.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class IdentityRecord:
    identifier: str
    kind: str            # "human" or "machine"
    credential_type: str
    lifetime_days: int
    owner: str

def risky(record: IdentityRecord) -> bool:
    # A machine identity with a long-lived static secret needs review.
    return (
        record.kind == "machine"
        and record.credential_type == "static_secret"
        and record.lifetime_days > 90
    )

records = [
    IdentityRecord("user-1001", "human", "passkey", 365, "manager-a"),
    IdentityRecord("svc-payment", "machine", "static_secret", 365, "team-payments"),
    IdentityRecord("job-report", "machine", "short_token", 1, "team-analytics"),
]

for record in records:
    status = "REVIEW" if risky(record) else "OK"
    print(f"{record.identifier}: {status}")
```

### Explanation

The `IdentityRecord` dataclass stores the fields needed for classification. The `risky` function returns true for a machine identity that uses a static secret with a lifetime over ninety days. The loop prints a status for each synthetic record. The data uses only invented identifiers.

### Execution and Expected Output Format

Run with `python classify.py`. Expected output format, illustrative and not produced here:

```text
user-1001: OK
svc-payment: REVIEW
job-report: OK
```

### Error Handling

Validate that `kind` is one of the two allowed values and that `lifetime_days` is positive before processing real data.

### Security Considerations

Do not include credential values in these records. Store only metadata such as credential type and lifetime.

### Limitations

This simple rule does not capture context such as scope or usage. A real review uses a full inventory, as built in [[Identity-Inventory-Lab]].

### Testing

Add an assertion that `risky(records[1]) is True` and `risky(records[0]) is False`.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Applying human password policies to machine identities.
- Allowing machine identities without an assigned owner.
- Storing long-lived static secrets in source code or images.
- Assuming a human MFA control protects a non-interactive service.
- Ignoring the large and fast-changing population of machine identities during access reviews.

## Summary

Human identities represent people and use interactive credentials such as passwords, passkeys, and one-time codes. Machine identities represent software and devices and use keys, certificates, and short-lived tokens. Both converge on the same authentication and authorization services, but they require different proofing, credential, and governance controls. Recognizing the difference is essential for managing modern environments where machine identities often outnumber human ones.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual TLS Client Authentication](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
