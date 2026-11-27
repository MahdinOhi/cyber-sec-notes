---
title: Account Creation and Verification
module: Identity and Access Management
category: Identity Lifecycle
difficulty: Beginner
tags:
  - identity-and-access-management
  - identity-lifecycle
  - enrollment
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://pages.nist.gov/800-63-4/
  - https://pages.nist.gov/800-63-4/sp800-63a.html
---

# Account Creation and Verification

> [!info]+ Key idea
>
> Account creation turns an approved identity into a working account in a target system. Verification confirms that the account belongs to the right entity and that the credential is bound securely before access is granted.

## Introduction

The joiner stage begins with an account. Creating that account correctly matters because early mistakes persist. An account created with excessive access or a weak credential becomes a long-lived security problem.

This note explains how accounts are created, how the entity is verified, and how credentials are bound during enrollment. It also describes common errors and the controls that prevent them. Related notes include [[17-Joiner-Mover-Leaver]], [[06-Identity-Proofing-and-Assurance]], and [[19-Provisioning-and-Role-Assignment]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, tokens, or personal data in notes or scripts.

## The Account Creation Process

Account creation usually follows these steps.

1. An authoritative event triggers the process. For a person this is a new hire record in HR. For a workload it is a deployment event.
2. The system creates an identifier that is unique within the target namespace.
3. The system populates attributes from the authoritative source.
4. The system assigns an initial lifecycle state, usually active or pending activation.
5. The system grants an initial set of entitlements based on role or policy.
6. The system binds a credential through a secure enrollment flow.
7. The system verifies that the account can authenticate.
8. The system records the creation event in the audit trail.

The order matters. Credential binding and verification should happen before broad access is granted. An account in a pending state limits exposure while enrollment completes.

## Identifier Selection

The identifier must be unique and stable. Many organizations use an employee number or a generated value rather than a name, because names change and can collide. Email addresses are common but can change when a person's name changes.

A key rule is that identifiers must never be reused. Reusing an identifier can transfer old access to a new person. This is described in [[01-Digital-Identity]].

## Verification During Creation

Verification confirms that the entity behind the account is the one the source described. For people, identity proofing may be required at the chosen assurance level, as described in [[06-Identity-Proofing-and-Assurance]]. Verification steps can include:

- Confirming control of an email address or phone number.
- Checking an identity document against the supplied attributes.
- Confirming the account with a manager or administrator.
- Verifying a device or workload attestation for machine accounts.

For a workload, verification means confirming that the deployment is legitimate. A container that can prove its identity through a platform-issued token is more trustworthy than one that simply supplies a secret.

## Credential Binding

Credential binding proves that the entity controls the credential being registered. For a passkey, the WebAuthn registration ceremony uses `navigator.credentials.create()` and produces a public key and an attestation. The server validates the origin, challenge, and authenticator data before storing the public key. WebAuthn Level 3 is a W3C Recommendation dated 25 August 2026.

For a certificate, the enrollment ceremony proves possession of the private key. A certificate signing request is generated locally and the private key never leaves the device. The certificate authority issues a certificate after validating the request.

> [!important]+ Never store the private key
>
> During enrollment the server should store only a public key or a reference to a secret in a vault. Private keys, passwords, and recovery codes must never appear in notes or scripts.

## Initial Entitlements

Accounts should start with the least access needed. Role-based assignment grants a baseline set of entitlements. High-impact access requires approval through a workflow, described in [[28-Access-Request-and-Approval-Workflows]]. Starting with broad access and removing it later often fails because no one revisits the account.

## A Mermaid Diagram of Account Creation

The diagram shows the creation and verification flow.

```mermaid
flowchart TD
    E["Authoritative event new hire"] --> C["Create identifier and attributes"]
    C --> P["Set pending state"]
    P --> B["Bind credential through enrollment"]
    B --> V["Verify proofing and credential control"]
    V --> OK{"Verification passes"}
    OK -->|No| H["Hold account and alert"]
    OK -->|Yes| A["Activate account"]
    A --> G["Grant least-privilege entitlements"]
    G --> L["Log creation event"]
```

The account starts in a pending state. Only after verification passes does it become active and receive entitlements. A failed verification holds the account for investigation.

## Security Analysis

### Assets

Assets include the new account, its attributes, its credential, and the creation audit record.

### Threats

- Account creation from a falsified source event.
- Excessive default entitlements.
- Credential interception during enrollment.
- Identifier collisions or reuse.
- Creation of accounts outside the governed process, known as shadow accounts.

### Trust Boundaries

The enrollment channel is a trust boundary. The system must validate origin, challenge, and proof during the ceremony. The connection to the authoritative source is another boundary and must be authenticated.

### Mitigations

- Require authoritative events for creation.
- Validate all enrollment data.
- Bind credentials with phishing-resistant methods where possible.
- Start with pending state and least privilege.
- Detect shadow accounts through reconciliation, described in [[22-Reconciliation-and-Orphaned-Accounts]].
- Log every creation event, described in [[29-Identity-Audit-Trails]].

### Residual Risk

A compromised authoritative source can trigger false account creation. Protecting the HR system and reviewing unusual creations reduces this risk.

## Practical Example: A Synthetic Account Creation Check in Python

This example checks that a new account has safe defaults.

### Purpose

To show how code can enforce least privilege and pending state at creation.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass, field

@dataclass
class NewAccount:
    identifier: str
    state: str
    groups: list = field(default_factory=list)

def safe_creation(account: NewAccount) -> bool:
    # New accounts must start pending with no privileged groups.
    return account.state == "pending" and "admins" not in account.groups

account = NewAccount("user-8001", "pending", ["employees"])
print(safe_creation(account))
```

### Explanation

The function enforces two safe defaults. The synthetic account passes. A real workflow would also check that the identifier is unique and that attributes came from an authoritative source.

### Execution and Expected Output Format

Run with `python create.py`. Illustrative output:

```text
True
```

### Error Handling

Reject an account that fails the check instead of activating it.

### Security Considerations

Do not place a credential in the dataclass. Bind it through a separate enrollment step.

### Limitations

This example checks only two conditions. Real creation applies a full policy.

### Testing

Assert that an account in active state with the admin group returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Activating accounts before verification.
- Granting broad default entitlements.
- Reusing identifiers.
- Allowing local administrators to create ungoverned accounts.
- Sending credentials over unencrypted channels.

## Summary

Account creation turns an approved identity into an account in a target system. The process must create a stable identifier, bind a credential securely, verify the entity, and grant least privilege. Accounts should start pending and become active only after verification. Logging and reconciliation complete the control set.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-63A: Enrollment and Identity Proofing](https://pages.nist.gov/800-63-4/sp800-63a.html) — NIST. July 2025. Accessed 2026-11-27.
- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [RFC 7644: SCIM Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
