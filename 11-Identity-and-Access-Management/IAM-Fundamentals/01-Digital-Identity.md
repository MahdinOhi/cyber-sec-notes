---
title: Digital Identity
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Beginner
tags:
  - identity-and-access-management
  - identity-fundamentals
  - digital-identity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://pages.nist.gov/800-63-4/
  - https://csrc.nist.gov/publications/detail/sp/800-63-4/final
---

# Digital Identity

> [!info]+ Key idea
>
> A digital identity is the set of attributes and identifiers that represent a person, system, or thing in a digital system. It answers the question "who or what is this entity" so that systems can make access decisions about it.

## Introduction

Every access decision begins with identity. Before a system can decide what you may do, it must know who you are. A digital identity is the collection of information that a computer system uses to recognize a specific entity. The entity can be a person, a program, a device, or an organization.

Think of a digital identity like a passport. A passport contains a name, a photograph, a date of birth, and a unique number. A border officer uses those details to decide whether you are the person who appears on the document. A digital identity serves the same purpose inside a computer system. It holds the details that let a system recognize an entity and distinguish it from every other entity.

The term identity appears in many contexts. In this note you will learn the precise meaning used in identity and access management (IAM). You will also learn why identity is different from an account, why attributes matter, and how identities are created, stored, and used. Related notes explain the distinction between an [[07-Identity-vs-Account-vs-Principal-vs-Credential|identity, account, principal, and credential]], the [[05-Identity-Attributes|attributes that describe an identity]], and the [[06-Identity-Proofing-and-Assurance|proofing process that establishes trust in an identity]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems when you practice these concepts. Never place real personal data, credentials, or tokens in notes or scripts.

## What Is a Digital Identity

A digital identity is a representation of an entity in a digital system. The representation consists of one or more identifiers and a set of attributes. An identifier is a value that uniquely names the entity within a context. An attribute is a piece of information about the entity.

For example, a student identity in a university system might contain these elements:

- A unique identifier such as `student-104729`.
- Attributes such as full name, enrollment status, and student email address.
- A credential that the student uses to prove control of the identity, such as a password or a passkey.
- A set of group memberships, such as `students` and `engineering-students`.

The identity itself is the abstract representation. The record in the database is how the system stores that representation. The credential is how the entity proves it owns the identity. These are related but different things, a point explored fully in [[07-Identity-vs-Account-vs-Principal-vs-Credential]].

The National Institute of Standards and Technology (NIST) defines digital identity in Special Publication 800-63-4 as "the set of attributes and identifiers that uniquely describe a person or entity in a digital context." This definition is important because it tells us that an identity is more than a username. It is a collection of data that, taken together, identifies the entity.

## Why Digital Identities Exist

Digital identities solve a practical problem. Computer systems need to treat different users differently. A payroll system must let an employee view their own salary but not a colleague's salary. A cloud console must let an administrator create virtual machines but not let a regular user do so. To make these decisions, the system needs a stable way to refer to each entity.

Without identities, a system would have no memory of who interacted with it previously. Every request would be anonymous. Identities let a system:

- Recognize a returning entity across multiple sessions.
- Apply different permissions to different entities.
- Record which entity performed an action, which supports auditing and accountability.
- Personalize services, such as showing a user their own files.

The concept of identity therefore underpins authentication (proving the identity), authorization (deciding what the identity may do), and accountability (recording what the identity did). Authentication and authorization services are described in [[12-Authentication-and-Authorization-Services]].

## A Short History of Digital Identity

Digital identities evolved alongside computer systems. In the 1960s, early time-sharing systems introduced the concept of a user account. A user logged in with a name and a password. The operating system used the account to track files and resources. This model introduced the identifier and the credential, the two oldest parts of a digital identity.

In the 1990s, directory services such as the Lightweight Directory Access Protocol (LDAP) allowed organizations to store identities centrally. An identity could now be shared across many applications. This reduced duplication and made administration easier. Directory services are covered in [[11-Directory-Services-and-Identity-Stores]].

In the 2000s, federation standards such as Security Assertion Markup Language (SAML) let one organization vouch for an identity to another organization. This gave rise to the identity provider (IdP) and service provider (SP) model, described in [[10-Identity-Providers-and-Service-Providers]]. OpenID Connect later brought a similar model to web and mobile applications using JSON-based tokens.

Today, identity also includes non-human entities. Workloads, containers, application programming interface (API) clients, and devices all need identities. These are called machine identities and are described in [[02-Human-and-Machine-Identity]]. The modern view of identity is broad: anything that accesses a resource needs an identity.

## Core Terminology

Precise language matters in IAM. The following terms appear throughout this note and the rest of the vault.

### Entity

An entity is a person, system, or thing that exists in some context. Not every entity has a digital identity. A person who has never used a computer system has no digital identity in that system. An entity becomes digitally identifiable when a system creates a representation for it.

### Identifier

An identifier is a value that distinguishes one identity from another within a specific context. Examples include a username, an employee number, an email address, and a globally unique identifier (GUID). An identifier is only meaningful within its namespace. The username `alice` may refer to different people in two different systems.

### Attribute

An attribute is a named piece of information about an identity. Common attributes include display name, department, job title, location, and group membership. Attributes support both access decisions and personalization. A full treatment of attributes is in [[05-Identity-Attributes]].

### Credential

A credential is a secret or artifact that an entity presents to prove it controls an identity. Passwords, certificates, and private keys used for authentication are credentials. A credential is bound to an identity but is not the identity itself.

### Authentication

Authentication is the process of establishing that an entity is who it claims to be. The entity presents an identifier and a credential, and the system verifies the credential. Successful authentication produces an authenticated session.

### Authorization

Authorization is the process of deciding what an authenticated entity may do. Authorization uses the identity and its attributes, together with policy, to grant or deny access. This distinction is examined in [[12-Authentication-and-Authorization-Services]].

### Principal

A principal is the entity to which a system grants permissions. In many systems the principal is the account associated with an identity. The subtle differences between identity, account, principal, and credential are the subject of [[07-Identity-vs-Account-vs-Principal-vs-Credential]].

## The Anatomy of a Digital Identity

A digital identity is not a single object. It is a bundle of related data. The following table shows the typical components.

| Component | Purpose | Example |
|---|---|---|
| Identifier | Names the identity uniquely within a namespace | `user-10042` |
| Attributes | Describe the identity | Department equals `finance` |
| Credential | Proves control of the identity | A passkey public key registered with the system |
| Group memberships | Collect identities for shared permissions | Member of `payroll-readers` |
| Lifecycle state | Records where the identity is in its lifetime | Active, suspended, or deprovisioned |
| Audit history | Records changes and actions | Last password change timestamp |

The lifecycle state is important because identities change over time. A new employee joins, changes role, and eventually leaves. These stages are called the joiner, mover, and leaver stages, described in [[17-Joiner-Mover-Leaver]]. The state must be managed carefully to avoid orphaned accounts, which are covered in [[22-Reconciliation-and-Orphaned-Accounts]].

## Identity Namespaces and Uniqueness

An identity is unique only within a namespace. A namespace is a defined context in which identifiers are managed. Examples of namespaces include a Windows domain, a directory tree, a cloud tenant, and a social identity provider.

Consider two systems. System A uses email addresses as identifiers. System B uses employee numbers. The same person has the identity `alice@example.com` in system A and `E-7781` in system B. These are two different identifiers for the same person. When the systems need to share information, they must map the identifiers. This mapping is a core function of federation services, discussed in [[14-Provisioning-and-Federation-Services]].

Federated systems often use a subject identifier, abbreviated `sub`. The subject is a locally unique and never reassigned identifier for the user, issued by the identity provider. Combining the issuer with the subject gives a globally unique reference. This pattern appears in OpenID Connect and SAML.

> [!note]+ Immutability matters
>
> Identifiers should be stable and should not be reassigned. If an organization reuses an employee number for a new person, the new person may inherit the old person's access. This is a common cause of access errors.

## How Identities Are Created

A digital identity is created through a process called identity proofing or enrollment. The process usually follows these steps.

1. A person or administrator requests a new identity.
2. The organization collects information about the entity. For a person this may include a name and an email address.
3. The organization verifies the information to a required level of assurance. For low-assurance systems an email check may be enough. For high-assurance systems a government document check may be required. Assurance levels are described in [[06-Identity-Proofing-and-Assurance]].
4. The system creates an identifier and an empty attribute record.
5. The system assigns an initial credential through a secure channel.
6. The system grants an initial set of permissions based on role or policy.

For machine identities the process differs. A workload may receive an identity automatically when it is deployed. The identity is created by an orchestration platform and bound to a service account or a signed token. Workload identities are explained in [[03-Workload-and-Service-Identity]].

## A Mermaid Diagram of an Identity Record

The following diagram shows how the components of a digital identity relate to one another.

```mermaid
flowchart TD
    E["Entity person system or device"] --> ID["Digital identity"]
    ID --> I["Identifier user-10042"]
    ID --> A["Attributes name department location"]
    ID --> G["Group memberships"]
    ID --> C["Credential bound to identity"]
    ID --> S["Lifecycle state active suspended deprovisioned"]
    I --> AUTH["Authentication verifies credential"]
    C --> AUTH
    AUTH --> AUTHZ["Authorization uses attributes and groups"]
    A --> AUTHZ
    G --> AUTHZ
    AUTHZ --> RES["Access to resource"]
```

The diagram shows that the identifier and credential feed authentication, while attributes and group memberships feed authorization. The lifecycle state controls whether the identity can be used at all. A suspended identity may fail authentication even if the credential is correct. This separation is important for design: changing a person's department affects authorization, while revoking a credential affects authentication, and suspending the account affects both.

## Identity Repositories

Organizations store identities in repositories. A repository is any system that holds identity records. Common types include directories, databases, identity provider stores, and cloud identity services. The choice of repository affects how identities are searched, synchronized, and governed. A full comparison is in [[08-Identity-Repositories]].

A single organization often has many repositories. A directory may hold employee records, a cloud identity provider may hold customer records, and an application database may hold local user records. Keeping these repositories consistent is a major challenge. Provisioning systems synchronize changes between them, as explained in [[19-Provisioning-and-Role-Assignment]].

## Identity in the Enterprise Architecture

In an enterprise, identity is one part of a larger architecture. The enterprise IAM architecture describes the services that create, store, authenticate, authorize, and audit identities. These services are introduced in [[09-Enterprise-IAM-Architecture]] and include directories, identity providers, policy engines, token services, and audit systems.

The identity is the data that flows through this architecture. A user signs in at an identity provider. The identity provider authenticates the credential and issues a token. The token carries the identifier and selected attributes. A service provider consumes the token and uses its contents to make an access decision. The identity provider and service provider roles are explained in [[10-Identity-Providers-and-Service-Providers]].

## Security Analysis

### Assets

The assets related to digital identity include the identity records, the identifiers, and the bound credentials. Identity records are valuable because they describe people and their access. Credentials are valuable because they grant access.

### Threats

Common threats to digital identities include the following.

- Identity theft. An attacker steals a credential and impersonates the identity.
- Identity fraud. An attacker creates a false identity using invented or stolen attributes.
- Attribute tampering. An attacker changes attributes to gain access. For example, adding themselves to an administrators group.
- Identifier reuse. An organization reassigns an identifier and the new owner inherits old access.
- Repository mismatch. Two repositories disagree about an identity, and one grants stale access.

### Trust Boundaries

A trust boundary exists wherever identity data crosses from one system to another. When an identity provider sends an assertion to a service provider, the data crosses a trust boundary. The receiving system must validate the assertion before trusting it. SAML validation requirements are summarized in the style guide and expanded in [[13-PDP-PEP-PIP-PAP]] policy contexts and federation notes.

### Mitigations

Effective mitigations include the following.

- Use strong proofing appropriate to the risk of the system.
- Bind credentials to identities with secure enrollment.
- Protect repositories with access control and encryption.
- Log all changes to identity records in an audit trail, as described in [[29-Identity-Audit-Trails]].
- Review access regularly, as described in [[25-Access-Review-and-Certification]].
- Use short-lived credentials for machine identities, described in [[32-Short-Lived-Credentials-and-Workload-Federation]].

### Residual Risk

Even with strong controls, identity systems carry residual risk. A user with legitimate access can misuse it. A compromised identity provider can issue false assertions. Attribute data can become stale if sources change faster than synchronization. Zero Trust architectures address some of this risk by continuously evaluating access, as described in [[35-Zero-Trust-Identity-Principles]].

## Practical Example: Modeling an Identity in Python

The following example models a minimal digital identity using standard Python. It uses only synthetic data. It does not store a credential value, only a reference to one.

### Purpose

The example shows how a program can represent an identity as a data structure with an identifier, attributes, a lifecycle state, and a credential reference. This is the foundation of an identity inventory tool, which is built fully in [[Identity-Inventory-Lab]].

### Prerequisites and Dependencies

- Python 3.10 or later.
- No external packages are required because the example uses the standard library dataclasses and enum modules.

Installation is not needed beyond a Python installation.

### Code

```python
from dataclasses import dataclass, field
from enum import Enum

class LifecycleState(Enum):
    ACTIVE = "active"
    SUSPENDED = "suspended"
    DEPROVISIONED = "deprovisioned"

@dataclass
class DigitalIdentity:
    identifier: str
    attributes: dict = field(default_factory=dict)
    groups: list = field(default_factory=list)
    state: LifecycleState = LifecycleState.ACTIVE
    credential_ref: str | None = None

    def can_authenticate(self) -> bool:
        # Only active identities with a bound credential may authenticate.
        return self.state == LifecycleState.ACTIVE and self.credential_ref is not None

# Synthetic identity for demonstration. No real credential is stored.
identity = DigitalIdentity(
    identifier="user-10042",
    attributes={"display_name": "Ada Example", "department": "engineering"},
    groups=["employees", "engineering-readers"],
    credential_ref="vault-ref-0001",
)

print(identity.identifier)
print(identity.can_authenticate())
```

### Explanation

The `LifecycleState` enum models the three common states. The `DigitalIdentity` dataclass holds the identifier, attributes, groups, state, and a reference to a credential. The `credential_ref` field holds a pointer to a secret store, not the secret itself. This follows the rule that notes and scripts must never contain real credentials. The `can_authenticate` method returns true only for active identities with a credential reference.

### Execution and Expected Output Format

Run the script with `python identity_model.py`. The expected output format is shown below. This output is illustrative and was not produced by executing the code in this environment.

```text
user-10042
True
```

### Error Handling

In production code, validate that the identifier is non-empty and that attributes contain no sensitive values. Reject suspended identities at the authentication boundary.

### Security Considerations

Never place a password, token, or private key in the `attributes` dictionary. Store secrets in a dedicated vault and keep only a reference. Secret management is covered in [[34-Secret-Management]].

### Limitations

This model is intentionally small. Real identity records include many more fields and links to external sources. The model does not implement proofing, synchronization, or policy evaluation.

### Testing

A simple test asserts the authentication rule:

```python
assert identity.can_authenticate() is True
identity.state = LifecycleState.SUSPENDED
assert identity.can_authenticate() is False
```

Code validation status: `NOT_TESTED`. The code has been reviewed for syntax and logic but was not executed in this environment.

## Common Mistakes and Misconceptions

- Treating an identity as a single username. An identity is a bundle of identifiers and attributes.
- Confusing identity with account. An account is a record that implements an identity in a specific system.
- Reusing identifiers. Reuse causes new users to inherit old access.
- Assuming Base64 encoding of an identifier provides secrecy. Encoding is not encryption.
- Treating a decoded token as a validated identity. Tokens must be validated against signature, issuer, audience, and time before use.

## The Practical Importance of Identity

Identity is the anchor of access control. Every modern security architecture, including Zero Trust, starts by answering "who is requesting access." A well-managed identity program reduces the attack surface by ensuring that only valid entities exist, that their attributes are accurate, and that their access is appropriate. A poorly managed program leaves orphaned accounts, stale attributes, and excessive permissions. The governance processes that keep identity data healthy are described in [[24-Identity-Governance-and-Administration]].

## Identity in Modern Architectures

The concept of identity has expanded beyond the enterprise boundary. Three trends are worth understanding because they change how identities are designed and governed.

The first trend is the move toward federated identity. A person often has one home organization that owns their identity and many service providers that consume it. The home organization performs proofing and authentication. The service providers rely on signed statements. This reduces password proliferation but concentrates trust in the identity provider. A compromise of that provider affects every relying application. Federation is examined in [[10-Identity-Providers-and-Service-Providers]].

The second trend is the growth of machine identities. A modern cloud environment may contain far more workload identities than human identities. These identities are created and destroyed by automation, often within minutes. They cannot be handled with processes designed for people, such as annual password rotation or manual access requests. Short-lived credentials, platform attestation, and automated inventory are the appropriate controls. These topics are covered in [[02-Human-and-Machine-Identity]] and [[31-Kubernetes-and-Cloud-Workload-Identity]].

The third trend is continuous evaluation. A login is no longer treated as a permanent statement of trust. Systems revisit the decision as context changes, using device state, location, and behavior. This approach is described in [[36-Continuous-and-Context-Aware-Access]] and is a foundation of Zero Trust, covered in [[35-Zero-Trust-Identity-Principles]].

Together these trends make identity the primary control plane for access. Network location is no longer a reliable signal. The question is always which identity is making the request, what attributes it carries, and whether those attributes still justify access.

### Practical Implications for Designers

When you design a system that uses identity, make the following decisions explicitly.

1. Decide what namespace the identifier belongs to and whether it must be globally unique.
2. Decide which attributes are authoritative and which are derived.
3. Decide how a credential is bound to the identity and how it is replaced.
4. Decide what happens to the identity at each lifecycle stage.
5. Decide which events must be recorded for later investigation.

Leaving any of these decisions implicit creates ambiguity. Ambiguity becomes a security gap when a system must make an access decision quickly.

## Summary

A digital identity is a set of identifiers and attributes that represent an entity in a digital system. It is created through proofing, stored in a repository, and used by authentication and authorization services. Identity is distinct from account, principal, and credential. Identifiers are unique only within a namespace, and they should never be reassigned. Identity data must be protected, audited, and reviewed. Understanding identity precisely is the first step toward designing secure access control.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-63-4 final publication](https://csrc.nist.gov/publications/detail/sp/800-63-4/final) — NIST. July 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. July 2025. Accessed 2026-11-27.
- [Internet Security Glossary RFC 4949](https://www.rfc-editor.org/rfc/rfc4949) — IETF. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [ISO/IEC 24760-1: Identity management terminology](https://www.iso.org/standard/58152.html) — ISO. Accessed 2026-11-27.
