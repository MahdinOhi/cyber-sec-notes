---
title: Identity Attributes
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Beginner
tags:
  - identity-and-access-management
  - identity-fundamentals
  - attributes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf
  - https://openid.net/specs/openid-connect-core-1_0.html
---

# Identity Attributes

> [!info]+ Key idea
>
> Identity attributes are named pieces of information about an identity. They describe who or what an entity is and they directly drive access decisions, because policies often allow or deny access based on attribute values.

## Introduction

An identity is more than a name. To make useful decisions, a system needs facts about the identity. Those facts are attributes. A human identity may carry a department, a job title, a location, and an employment status. A device identity may carry a compliance state. An application identity may carry a client type and granted scopes.

Attributes are central to modern access control. In attribute-based access control (ABAC), a policy compares attributes of the subject, the object, and the environment to decide whether an action is allowed. ABAC is covered in the RBAC and ABAC module. This note explains what attributes are, where they come from, how they are stored and synchronized, and how they must be protected. Related notes include [[01-Digital-Identity]], [[06-Identity-Proofing-and-Assurance]], and [[08-Identity-Repositories]].

> [!warning]+ Authorized practice
>
> Use synthetic attributes and isolated lab systems. Never place real personal data in notes or scripts.

## What Is an Attribute

An attribute is a name and a value that describe an identity. The name is sometimes called a claim type or a key. The value is the data. For example, the attribute `department` may have the value `finance`.

Attributes can be grouped into categories.

- Identity attributes describe the entity, such as name and date of birth.
- Authorization attributes describe access, such as role, group membership, and clearance.
- Contextual attributes describe the situation, such as location, device compliance, and time.
- Lifecycle attributes describe the state, such as active, suspended, or deprovisioned.

A collection of attributes forms an attribute statement. Security Assertion Markup Language (SAML) uses attribute statements to carry attributes from an identity provider to a service provider. OpenID Connect carries attributes as claims in an ID token or a UserInfo response.

## Where Attributes Come From

Attributes have sources, and the source determines how much the attribute can be trusted.

### Authoritative Sources

An authoritative source is the system of record for an attribute. The human resources (HR) system is usually authoritative for employment status and job title. The directory may be authoritative for group membership. A device management system is authoritative for device compliance.

### Derived Attributes

Some attributes are calculated from other data. For example, an organization may derive a `contractor` attribute from the employment type in HR. Derived attributes must be recomputed when the source changes.

### User-Supplied Attributes

A user may provide some attributes, such as a display name or a preferred language. These should be treated as lower trust because the user can change them. Sensitive access decisions should not rely on user-supplied attributes without verification.

### Federation and Attribute Release

When an identity crosses organizational boundaries, attributes are passed in assertions or tokens. The identity provider decides which attributes to release. Releasing too few attributes prevents access decisions. Releasing too many exposes personal data. This balance is a core federation design problem, discussed in [[10-Identity-Providers-and-Service-Providers]] and [[14-Provisioning-and-Federation-Services]].

## Attribute Storage and Synchronization

Attributes live in repositories such as directories, databases, and identity provider stores. Because organizations have many repositories, attributes must be synchronized. Provisioning tools move attribute values from authoritative sources to downstream systems. This is covered in [[19-Provisioning-and-Role-Assignment]].

Synchronization introduces risks.

- Stale attributes grant access that should have been removed.
- Conflicting values cause different systems to make different decisions.
- Missing attributes may cause a deny, which is safe, or an unintended allow, which is not.

Reconciliation detects and corrects these problems, as described in [[22-Reconciliation-and-Orphaned-Accounts]].

## A Mermaid Diagram of Attribute Flow

The diagram shows how attributes move from a source to an access decision.

```mermaid
flowchart TD
    HR["Authoritative source HR system"] --> SYNC["Provisioning synchronization"]
    SYNC --> STORE["Identity store attributes"]
    STORE --> IDP["Identity provider issues token"]
    IDP --> SP["Service provider receives attributes"]
    SP --> POL["Policy engine evaluates attributes"]
    POL --> DEC["Allow or deny"]
```

Attributes begin at an authoritative source, move through synchronization into a store, are carried in a token, and are finally evaluated by a policy engine. Each hop is a chance for data to become stale or altered. The service provider must trust the issuer of the token and validate it before using its attributes.

## Attributes in Access Decisions

Attributes support several access control models.

- In role-based access control, the role is an attribute and membership in a role grants permissions.
- In attribute-based access control, the policy compares many attributes.
- In group-based access control, group membership is the attribute that drives access.

A policy might state that access is allowed when the subject's department equals `finance` and the environment's device compliance equals `compliant`. If either attribute is wrong or missing, the decision changes. This is why attribute accuracy is a security concern, not merely a data quality concern.

## Security Analysis

### Assets

Attribute values are assets. Some are sensitive personal data. Others, such as clearance level or administrative role, directly grant power.

### Threats

- Attribute tampering, where an attacker changes a value to gain access.
- Attribute injection, where an untrusted source supplies a powerful attribute.
- Stale attributes that grant access after a role change.
- Excessive attribute release that leaks personal data across a federation boundary.
- Claim confusion, where a service provider treats an untrusted claim as authoritative.

### Trust Boundaries

Whenever attributes cross from one system to another, the receiving system must validate the source. A token carrying attributes must be validated for signature, issuer, audience, and time before its attributes are used. Decoding a token is not validation.

### Mitigations

- Mark each attribute with its authoritative source.
- Validate tokens and assertions before consuming attributes.
- Restrict who can change high-impact attributes.
- Log all attribute changes in an audit trail, described in [[29-Identity-Audit-Trails]].
- Review attributes during access reviews, described in [[25-Access-Review-and-Certification]].
- Release only the attributes a relying party needs.

### Residual Risk

An authoritative source can itself be wrong. If HR records the wrong department, downstream systems faithfully copy the error. Periodic certification helps detect this kind of problem.

## Practical Example: Attribute-Based Decision in Python

This example evaluates a small policy from synthetic attributes.

### Purpose

To show how attributes combine into an access decision.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Subject:
    identifier: str
    department: str
    employment_status: str

@dataclass
class Environment:
    device_compliant: bool

def allow_upload(s: Subject, env: Environment) -> bool:
    # Only active finance staff on compliant devices may upload reports.
    return (
        s.department == "finance"
        and s.employment_status == "active"
        and env.device_compliant
    )

user = Subject("user-2201", "finance", "active")
device = Environment(True)
print(allow_upload(user, device))
```

### Explanation

The two dataclasses model subject and environment attributes. The function enforces a simple policy. The synthetic user passes all conditions, so the result is true.

### Execution and Expected Output Format

Run with `python attrs.py`. Illustrative output:

```text
True
```

### Error Handling

Treat a missing or unknown attribute as a deny. Never default a missing attribute to a permissive value.

### Security Considerations

The attributes must come from a trusted, validated token. Do not accept attributes directly from a request body.

### Limitations

This example uses one policy. Real engines support combining algorithms and many attributes, as covered in the RBAC and ABAC module.

### Testing

Assert that changing any one attribute to a failing value returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Trusting user-supplied attributes for sensitive decisions.
- Using attributes from an unvalidated token.
- Allowing too many attributes to cross a federation boundary.
- Failing to update derived attributes when sources change.
- Treating an attribute name as globally unique without a namespace.

## Summary

Identity attributes are named facts that describe an identity and drive access decisions. They come from authoritative sources, derived calculations, and user input. They move through synchronization and tokens before reaching a policy engine. Because attributes directly affect access, their accuracy, source, and validation are security concerns. Protecting and reviewing attributes is as important as protecting credentials.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [XACML 3.0 Core](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
