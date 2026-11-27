---
title: Identity vs Account vs Principal vs Credential
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Beginner
tags:
  - identity-and-access-management
  - identity-fundamentals
  - terminology
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://pages.nist.gov/800-63-4/
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
---

# Identity vs Account vs Principal vs Credential

> [!info]+ Key idea
>
> An identity is who an entity is, an account is the record that represents that identity in a system, a principal is the account to which permissions are granted, and a credential is the proof used to authenticate. These four terms are related but not interchangeable.

## Introduction

IAM discussions often become confused because four similar words are used loosely. Identity, account, principal, and credential describe different layers of the same concept. Understanding the difference helps you design systems, read documentation, and investigate incidents.

Consider a person named Ada who works in finance. Her identity is the set of facts that make her Ada. Her account is the record `ada@example.com` in the company directory. Her principal is the security object that receives permissions on a file server. Her credential is the passkey she uses to sign in. All four are connected, but each has a distinct role.

This note defines each term, shows how they relate, and explains why the distinction matters. Related notes include [[01-Digital-Identity]], [[05-Identity-Attributes]], and [[08-Identity-Repositories]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials in notes or scripts.

## Identity

An identity is the abstract representation of an entity as a set of identifiers and attributes. It answers the question "who is this." The identity can exist conceptually even before a system has a record for it. When a person applies for an account, the real person is the entity and the system creates an identity to represent them.

An identity is not tied to one system. The same person may have one identity that is represented by accounts in many systems. Federation exists to connect those representations, as described in [[10-Identity-Providers-and-Service-Providers]].

## Account

An account is a record in a specific system that represents an identity. It answers "where is this identity stored in this system." A directory account, a database user row, and a cloud user object are all accounts.

An account holds a local identifier and local attributes. It may also hold a reference to a credential. A person usually has many accounts, one per system. Provisioning creates and updates these accounts from an authoritative identity source, as described in [[19-Provisioning-and-Role-Assignment]].

Accounts can become orphaned when the identity they represent no longer exists. Orphaned accounts are a common security problem, described in [[22-Reconciliation-and-Orphaned-Accounts]].

## Principal

A principal is the entity to which a system grants permissions. It answers "what receives access." In many systems the principal is the account. On a file system, an access control list (ACL) contains entries for principals. A group can also be a principal, because permissions are granted to groups.

The distinction between account and principal is subtle. The account is the record. The principal is the security identity that appears in an access control decision. A service principal is a principal that represents a service rather than a person. In Microsoft Entra ID, for example, a service principal is the local representation of an application in a tenant.

## Credential

A credential is a proof that an entity presents to authenticate. It answers "how does the entity prove itself." Passwords, passkeys, certificates, and tokens used for authentication are credentials. A credential is bound to an identity through enrollment, as described in [[06-Identity-Proofing-and-Assurance]].

Credentials are secrets or private artifacts. They must be protected, rotated, and never stored in notes. Secret management is covered in [[34-Secret-Management]].

## How the Four Relate

The four concepts form a chain. An identity is represented by an account. The account acts as a principal when permissions are granted. The identity uses a credential to authenticate as the principal.

```mermaid
flowchart TD
    E["Real world entity Ada"] --> I["Identity set of attributes"]
    I --> A["Account ada@example.com in directory"]
    A --> P["Principal granted read on finance folder"]
    I --> C["Credential passkey bound at enrollment"]
    C --> AU["Authentication proves control"]
    AU --> P
    P --> AC["Access decision"]
```

The diagram shows that authentication and permission are separate paths. The credential proves control. The principal holds permission. Both must be present for access. A person with a valid credential but no permission is authenticated but not authorized. A permission granted to a principal whose credential is revoked cannot be used.

## Comparison Table

| Term | Question it answers | Nature | Example |
|---|---|---|---|
| Identity | Who is this | Abstract representation | Attributes describing Ada |
| Account | Where is it stored here | Local record | `ada@example.com` in a directory |
| Principal | What receives permission | Security subject in a decision | User or group in an access control list |
| Credential | How is control proven | Secret or private artifact | Passkey private key |

## Why the Distinction Matters

Confusing these terms causes real errors.

- If you treat an account as an identity, you may delete the wrong record when a person leaves one system but remains in others.
- If you treat a credential as an identity, you may grant access based on a token without validating the identity behind it.
- If you treat a principal as an account, you may grant permissions to a group expecting them to apply only to one person.
- If you treat an identity as a single identifier, you may reuse that identifier and transfer old access to a new person.

Security analysis also depends on the distinction. Credential theft attacks the credential. Privilege creep attacks the principal. Orphaned accounts are an account governance problem. Identity fraud attacks the identity at proofing.

## Security Analysis

### Assets

The assets include identity records, account records, principal definitions, and credentials.

### Threats

- Credential theft and replay.
- Permission assignment to the wrong principal.
- Orphaned accounts that outlive the identity.
- Identifier reuse that transfers permissions to a new person.
- Confusion between a service principal and a user principal that grants human access to a service.

### Trust Boundaries

The binding between identity and credential is a trust boundary established at enrollment. The mapping from identity to account is a trust boundary when data is synchronized between systems.

### Mitigations

- Maintain a clear identity source of record.
- Map identities to accounts through controlled provisioning.
- Assign permissions to groups rather than individuals where possible.
- Protect and rotate credentials.
- Reconcile accounts regularly against the authoritative identity source.
- Review service principals as carefully as user accounts.

### Residual Risk

A mapping can be correct at creation and drift later. Continuous reconciliation and access review reduce this risk.

## Practical Example: Mapping the Four Concepts in Python

This example models the four concepts as separate objects.

### Purpose

To show in code that identity, account, principal, and credential are distinct and linked.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Identity:
    identifier: str
    display_name: str

@dataclass
class Account:
    identifier: str
    identity_id: str
    system: str

@dataclass
class Principal:
    name: str
    account_id: str

@dataclass
class CredentialRef:
    reference: str
    identity_id: str

identity = Identity("person-1001", "Ada Example")
account = Account("ada@example.com", identity.identifier, "directory")
principal = Principal("finance-readers", account.identifier)
cred = CredentialRef("vault-ref-0099", identity.identifier)

print(principal.name)
print(cred.reference)
```

### Explanation

Each concept is a separate dataclass. The account links to the identity by `identity_id`. The principal links to the account by `account_id`. The credential reference links to the identity, and it holds no secret value.

### Execution and Expected Output Format

Run with `python concepts.py`. Illustrative output:

```text
finance-readers
vault-ref-0099
```

### Error Handling

Validate that linked identifiers exist before granting access.

### Security Considerations

Never place a password or key in the `CredentialRef` object. Store only a reference to a vault entry.

### Limitations

This model is conceptual. Real systems use directory objects, security identifiers, and tokens.

### Testing

Assert that the credential reference does not contain a secret and that links resolve to the correct objects.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Using identity and account as synonyms.
- Granting permissions directly to a person's account instead of a group.
- Treating a service principal as harmless because it is not a person.
- Assuming a valid credential grants access without checking permissions.
- Reusing an account identifier for a new person.

## Summary

Identity, account, principal, and credential are four layers of one model. The identity represents the entity. The account stores the identity in a system. The principal receives permissions. The credential proves control during authentication. Keeping these concepts separate improves design, governance, and incident response.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Entra ID service principals](https://learn.microsoft.com/en-us/azure/active-directory/develop/app-objects-and-service-principals) — Microsoft. Accessed 2026-11-27.
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [RFC 4949: Internet Security Glossary](https://www.rfc-editor.org/rfc/rfc4949) — IETF. Accessed 2026-11-27.
- [ISO/IEC 24760-1: Identity management terminology](https://www.iso.org/standard/58152.html) — ISO. Accessed 2026-11-27.
