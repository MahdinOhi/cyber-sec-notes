---
title: Directory Services and Identity Stores
module: Identity and Access Management
category: IAM Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - iam-architecture
  - directory
  - ldap
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc4512
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
---

# Directory Services and Identity Stores

> [!info]+ Key idea
>
> A directory service stores identity information in a hierarchical tree and makes it available through a standard query protocol. Directory services let many applications share one identity store instead of keeping separate user lists.

## Introduction

Applications need to look up users and groups. Without a shared store, each application keeps its own list, and changes must be repeated everywhere. A directory service solves this by holding identity data in one place and offering a standard way to query it.

The Lightweight Directory Access Protocol (LDAP) is the common protocol for directory access. Its data model is defined in Request for Comments (RFC) 4512 and related documents. Microsoft Active Directory is a widely deployed directory service. Open-source LDAP servers are also common. This note explains the directory data model, how queries work, and how directories fit into the enterprise architecture. Related notes include [[08-Identity-Repositories]], [[10-Identity-Providers-and-Service-Providers]], and [[12-Authentication-and-Authorization-Services]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab directories. Never place real credentials or personal data in notes or scripts.

## The Directory Data Model

A directory organizes entries in a tree called the directory information tree. Each entry has a distinguished name, abbreviated DN, which uniquely identifies it and describes its position in the tree. A distinguished name is built from relative distinguished names. For example, an entry might have the distinguished name `uid=ada,ou=people,dc=example,dc=invalid`.

Each entry holds attributes. An attribute has a type and one or more values. Common object classes define which attributes an entry may contain, such as `person`, `organizationalUnit`, or `groupOfNames`.

The tree structure supports delegation. An organization can place users, groups, and computers in separate organizational units and assign different administrators to each. Active Directory uses domains, trees, and forests to structure the directory, as described in the Active Directory module.

## LDAP Operations

LDAP defines operations for working with directory entries.

- Bind authenticates a client to the directory.
- Search queries entries using a filter and a base distinguished name.
- Add creates a new entry.
- Modify changes attributes.
- Delete removes an entry.

A search filter uses a compact syntax. For example, `(uid=ada)` finds an entry whose `uid` attribute equals `ada`. Filters can combine conditions with AND and OR operators.

 LDAP connections should use encryption. LDAP over Transport Layer Security (TLS) on port 636 or StartTLS protects credentials and data in transit. Simple bind without encryption sends a password in cleartext and must not be used.

## Authentication and Directories

A directory can be used to authenticate users. The application binds to the directory with the user's credentials. If the bind succeeds, the credentials are valid. This is called an LDAP bind authentication.

A more secure pattern uses the directory as an attribute source while an identity provider performs authentication. The identity provider binds with a service account, queries the user, and then validates a password or a passkey through its own mechanism. This keeps credential handling in one place. See [[10-Identity-Providers-and-Service-Providers]].

> [!note]+ Service account protection
>
> The account an application uses to query the directory is itself a powerful identity. It must have only the read access it needs, and its credential must be stored in a vault, as described in [[34-Secret-Management]].

## Directory Synchronization

Directories often synchronize with other directories and identity providers. Replication copies changes between domain controllers. Provisioning tools copy identity data between a directory and cloud services. Synchronization is described in [[14-Provisioning-and-Federation-Services]].

Synchronization can create conflicts when the same attribute is changed in two places at once. Organizations avoid this by naming one authoritative source per attribute and making all other copies read-only.

## A Mermaid Diagram of an LDAP Query

The diagram shows the steps in a directory query.

```mermaid
flowchart TD
    APP["Application"] --> BIND["Bind with service account over TLS"]
    BIND --> DIR["Directory server"]
    DIR --> SEARCH["Search filter uid equals ada"]
    SEARCH --> RESULT["Return attributes"]
    RESULT --> POL["Application uses attributes in policy"]
```

The application first authenticates to the directory with a service account over an encrypted connection. It then issues a search and receives attributes. Those attributes feed an access decision. An attacker who can issue searches with a powerful service account can enumerate the directory, so service account scope matters.

## Security Analysis

### Assets

Assets include directory entries, group memberships, service account credentials, and replication traffic.

### Threats

- Unauthorized directory reads that reveal users and groups.
- LDAP injection through unsanitized search filters.
- Cleartext binds that expose passwords.
- Excessive service account privileges.
- Tampering with group membership to gain access.

### Trust Boundaries

The connection between an application and the directory is a trust boundary. Encryption and authenticated binds protect it. The directory also trusts its authoritative sources for attribute values.

### Mitigations

- Require TLS or StartTLS for all binds.
- Use least privilege for service accounts.
- Sanitize user input used in search filters.
- Monitor changes to privileged groups.
- Log directory queries where appropriate, as described in [[29-Identity-Audit-Trails]].
- Review machine identities in the directory, described in [[30-Service-Accounts-and-Workload-Identity]].

### Residual Risk

A compromised service account can still read large amounts of data. Limiting the attributes and subtrees it can access reduces exposure.

## Practical Example: A Safe LDAP Filter in Python

This example builds a search filter from synthetic user input using an allow-list of characters.

### Purpose

To show how to avoid LDAP injection by validating input rather than concatenating it blindly.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages. Production applications should use a maintained LDAP library and parameter-safe query builders.

### Code

```python
import re

def safe_uid_filter(value: str) -> str | None:
    # Allow only characters that are safe in a simple equality filter.
    if not re.fullmatch(r"[A-Za-z0-9._-]{1,64}", value):
        return None
    return f"(uid={value})"

print(safe_uid_filter("ada.example"))
print(safe_uid_filter("ada)(objectClass=*"))
```

### Explanation

The regular expression allows only letters, digits, dot, underscore, and hyphen, up to 64 characters. A value containing filter metacharacters is rejected. The function returns a filter string or `None`.

### Execution and Expected Output Format

Run with `python ldap_filter.py`. Illustrative output:

```text
(uid=ada.example)
None
```

### Error Handling

Treat a rejected value as a failed lookup. Never fall back to a permissive filter.

### Security Considerations

An allow-list is safer than trying to block every dangerous character. Use a maintained LDAP library for real queries.

### Limitations

This function handles only a simple equality filter. Complex searches need a proper filter builder.

### Testing

Assert that a value containing `(` or `)` returns `None`.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Using simple bind without encryption.
- Giving applications broad search permissions.
- Concatenating untrusted input into LDAP filters.
- Treating a directory as an authoritative source for attributes owned by HR.
- Ignoring replication health.

## Summary

Directory services store identities in a hierarchical tree and expose them through LDAP. Entries have distinguished names and attributes, and applications query them with filters and authenticated binds. Directories support shared identity data and delegated administration, but they require encryption, least privilege, and careful input handling. They remain a core component of enterprise IAM.

## References

- [RFC 4512: LDAP Directory Information Models](https://www.rfc-editor.org/rfc/rfc4512) — IETF. Accessed 2026-11-27.
- [RFC 4511: Lightweight Directory Access Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. Accessed 2026-11-27.
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 7643: SCIM Core Schema](https://www.rfc-editor.org/rfc/rfc7643) — IETF. Accessed 2026-11-27.
