---
title: Identity Repositories
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-fundamentals
  - repositories
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
  - https://www.rfc-editor.org/rfc/rfc4512
---

# Identity Repositories

> [!info]+ Key idea
>
> An identity repository is any system that stores identity records. Organizations usually have several repositories, and keeping them consistent is the central operational challenge of identity management.

## Introduction

Identity data must live somewhere. A directory, a database, an identity provider store, and a cloud tenant are all identity repositories. Each repository has a purpose, a data model, and an owner. Large organizations accumulate many of them over time.

The practical problem is not storing identity. It is keeping many repositories consistent. When a person changes department, several repositories must update. If one fails, that system makes decisions from stale data. This note describes the main repository types, how they compare, and how synchronization and reconciliation keep them aligned. Related notes include [[11-Directory-Services-and-Identity-Stores]], [[19-Provisioning-and-Role-Assignment]], and [[22-Reconciliation-and-Orphaned-Accounts]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real personal data or credentials in notes or scripts.

## Types of Identity Repositories

### Directories

A directory is a hierarchical, read-optimized store for identity information. Directories use the Lightweight Directory Access Protocol (LDAP), defined in a series of Request for Comments (RFCs) including RFC 4512. A directory organizes entries in a tree and supports efficient searching. Microsoft Active Directory and open-source LDAP servers are common examples. Directories are covered in [[11-Directory-Services-and-Identity-Stores]].

### Relational Databases

Application databases often hold local user tables. These records are convenient for the application but create identity silos. Each application has its own rules, its own password policy, and its own account lifecycle. Federating these applications through an identity provider reduces duplication.

### Identity Provider Stores

An identity provider holds user records and authentication state. Cloud identity providers serve both employees and customers. They support standards such as Security Assertion Markup Language (SAML), OpenID Connect, and OAuth 2.0. The provider is authoritative for authentication and often for core attributes. See [[10-Identity-Providers-and-Service-Providers]].

### Cloud Directory and Tenant Stores

Cloud platforms maintain their own identity stores with users, groups, service principals, and roles. These stores are authoritative for access to cloud resources. Workload identities and managed identities are defined here, as described in [[31-Kubernetes-and-Cloud-Workload-Identity]].

### Secret Stores and Vaults

A vault stores credentials and secrets rather than identity attributes. It is not an identity repository in the strict sense, but it is tightly coupled to identity because it holds the credentials bound to identities. Secret management is covered in [[34-Secret-Management]].

## Comparison of Repository Types

| Type | Strength | Weakness | Typical owner |
|---|---|---|---|
| Directory | Fast search, standard protocol, hierarchical | Complex schema and replication | Identity team |
| Application database | Simple, local control | Creates identity silos | Application team |
| Identity provider store | Standards-based authentication, federation | May duplicate directory data | Identity team |
| Cloud tenant store | Native resource access control | Separate from on-premises systems | Cloud platform team |
| Vault | Secure secret storage and rotation | Not an attribute source | Security team |

## Repository Topology

Organizations choose a topology that decides which repository is authoritative.

- The directory is authoritative and other systems receive copies through provisioning.
- The identity provider is authoritative and the directory is a downstream consumer.
- Multiple sources are authoritative for different attributes, and a synchronization engine merges them.

Each topology creates different governance duties. The key rule is that every attribute should have exactly one authoritative source. When two systems claim authority for the same attribute, conflicts are inevitable.

## A Mermaid Diagram of Repository Synchronization

The diagram shows an authoritative source feeding several downstream repositories.

```mermaid
flowchart TD
    SRC["Authoritative source HR system"] --> IG["Identity governance provisioning engine"]
    IG --> DIR["Directory"]
    IG --> IDP["Identity provider store"]
    IG --> CLOUD["Cloud tenant store"]
    IG --> APP["Application database"]
    DIR --> RECON["Reconciliation checks"]
    IDP --> RECON
    CLOUD --> RECON
    APP --> RECON
    RECON --> REPORT["Drift report"]
```

Provisioning pushes changes from the source to each repository. Reconciliation reads back from each repository and compares it to the source. The resulting drift report identifies accounts or attributes that are out of sync. This is the foundation of the identity inventory lab in [[Identity-Inventory-Lab]].

## Synchronization and Reconciliation

Synchronization moves data from a source to a target. It can be event-driven or scheduled. Event-driven synchronization reacts quickly to changes but is harder to implement reliably. Scheduled synchronization is simpler but leaves a window of stale data.

Reconciliation compares a repository against the authoritative source. It detects:

- Accounts that exist in a target but not in the source, which may be orphaned.
- Accounts that exist in the source but not in a target, which may be missing access.
- Attribute values that differ between source and target.
- Accounts with no owner or no lifecycle state.

Reconciliation is described fully in [[22-Reconciliation-and-Orphaned-Accounts]].

## Security Analysis

### Assets

Assets include directory entries, user records, group memberships, and the credentials stored in associated vaults.

### Threats

- Unauthorized modification of identity records.
- Replication of a compromise from one repository to others.
- Stale data causing over-access.
- Silos that hide accounts from governance.
- Leakage of personal data from a poorly protected repository.

### Trust Boundaries

Synchronization crosses a trust boundary. The target should accept data only from an authorized source and should verify the integrity of the connection. Directory replication uses authentication and encryption to protect data in transit.

### Mitigations

- Define one authoritative source per attribute.
- Protect repositories with least privilege and encryption.
- Log all changes, as described in [[29-Identity-Audit-Trails]].
- Run regular reconciliation.
- Inventory all repositories to avoid unknown silos.
- Review machine identities stored in cloud repositories, as described in [[30-Service-Accounts-and-Workload-Identity]].

### Residual Risk

Some drift is normal during synchronization windows. The goal is to keep the window short and to detect drift that persists.

## Practical Example: Comparing Repositories in Python

This example compares two synthetic repositories and reports differences.

### Purpose

To demonstrate the core logic of reconciliation.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
# Synthetic data only. No real identity data appears here.
authoritative = {
    "user-1001": "active",
    "user-1002": "active",
    "user-1003": "suspended",
}

directory = {
    "user-1001": "active",
    "user-1002": "active",
    "user-1004": "active",
}

def drift(source: dict, target: dict) -> dict:
    orphaned = sorted(set(target) - set(source))
    missing = sorted(set(source) - set(target))
    changed = sorted(
        k for k in set(source) & set(target) if source[k] != target[k]
    )
    return {"orphaned": orphaned, "missing": missing, "changed": changed}

print(drift(authoritative, directory))
```

### Explanation

The two dictionaries represent synthetic repositories. The `drift` function computes orphaned accounts, missing accounts, and changed states. The result is a small report that a governance tool could act on.

### Execution and Expected Output Format

Run with `python repos.py`. Illustrative output:

```text
{'orphaned': ['user-1004'], 'missing': ['user-1003'], 'changed': []}
```

### Error Handling

Handle empty repositories without error. Treat unreadable data as a reconciliation failure rather than an empty result.

### Security Considerations

Do not print full attribute sets containing personal data. Report identifiers and state only.

### Limitations

This example compares state strings only. Real reconciliation compares many attributes and uses a full inventory, as built in [[Identity-Inventory-Lab]].

### Testing

Assert that the example detects the orphaned and missing identifiers.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Allowing applications to create local identity silos without governance.
- Declaring two systems authoritative for the same attribute.
- Ignoring reconciliation reports.
- Storing credentials in a directory when a vault is appropriate.
- Forgetting to include machine identities in the inventory.

## Summary

Identity repositories store identity records in directories, databases, identity provider stores, cloud tenants, and vaults. Most organizations have several, so synchronization and reconciliation are essential. Each attribute should have one authoritative source. Protecting, monitoring, and reconciling repositories keeps identity data accurate and prevents orphaned accounts and stale access.

## References

- [RFC 4512: Lightweight Directory Access Protocol Directory Information Models](https://www.rfc-editor.org/rfc/rfc4512) — IETF. Accessed 2026-11-27.
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/azure/active-directory/) — Microsoft. Accessed 2026-11-27.
- [RFC 7643: System for Cross-domain Identity Management Core Schema](https://www.rfc-editor.org/rfc/rfc7643) — IETF. Accessed 2026-11-27.
