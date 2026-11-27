---
title: Service Accounts and Workload Identity
module: Identity and Access Management
category: Machine Identity and Zero Trust
difficulty: Intermediate
tags:
  - identity-and-access-management
  - machine-identity
  - service-accounts
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
  - https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
---

# Service Accounts and Workload Identity

> [!info]+ Key idea
>
> A service account is an account that represents a service rather than a person. A workload identity is the identity given to running software. Both let applications authenticate, and both need an owner, narrow scope, and short-lived credentials.

## Introduction

Applications need accounts. A database service needs to read its files, a backup job needs to write to storage, and a deployment pipeline needs to publish code. These are service accounts. When the account is tied to a specific running workload rather than a long-lived service, it is a workload identity.

This note explains service accounts and workload identities, their risks, and how to govern them. Related notes include [[03-Workload-and-Service-Identity]], [[31-Kubernetes-and-Cloud-Workload-Identity]], [[34-Secret-Management]], and [[02-Human-and-Machine-Identity]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, private keys, or tokens in notes or scripts.

## Service Accounts

A service account is an account whose primary purpose is to run an application or call an API. It differs from a user account in several ways.

- There is no interactive human at sign-in.
- It often holds broad, long-lived permissions.
- It is shared by all instances of a service.
- It is easy to forget during access reviews.

Common problems include over-permissioning, no clear owner, static credentials that never rotate, and reuse across many services. These problems make service accounts a frequent target in attacks.

### Governing Service Accounts

- Assign an owner and a purpose to every service account.
- Scope permissions to the specific resources the service uses.
- Prefer short-lived credentials over static secrets.
- Rotate and revoke credentials automatically.
- Include service accounts in JML and reconciliation, as described in [[17-Joiner-Mover-Leaver]] and [[22-Reconciliation-and-Orphaned-Accounts]].
- Include them in access reviews, as described in [[25-Access-Review-and-Certification]].

## Workload Identities

A workload identity is an identity assigned to a running unit of software. The platform creates it when the workload starts and supplies a credential automatically. The credential is usually short-lived.

Key properties of workload identities include:

- Automatic creation at deployment.
- Credential delivered by the platform, often through a local endpoint or mounted file.
- Short lifetime and automatic rotation.
- Narrow scope bound to the workload.

Kubernetes service accounts and cloud managed identities are common implementations. They are covered in [[31-Kubernetes-and-Cloud-Workload-Identity]].

## A Mermaid Diagram of Service Account Risks

The diagram shows how a shared service account spreads risk.

```mermaid
flowchart TD
    S["Shared static service credential"] --> I1["Service instance one"]
    S --> I2["Service instance two"]
    S --> I3["Service instance three"]
    I1 --> L["Credential leaks from one instance"]
    L --> A["Attacker uses credential"]
    A --> ALL["Access to all instances resources"]
```

Because all instances share one credential, a leak from one instance compromises every instance. Unique short-lived workload identities break this chain.

## Security Analysis

### Assets

Assets include service account records, credentials, tokens, and permissions.

### Threats

- Secret leakage in source code, images, or logs.
- Over-permissioned service accounts.
- Workload impersonation.
- Credential reuse across environments.
- Orphaned service accounts with no owner.

### Trust Boundaries

The boundary between a workload and the platform that issues its credential is critical. The platform must attest to the workload before issuing a credential. The boundary between the workload and the service it calls requires token validation.

### Mitigations

- Use unique workload identities instead of shared accounts.
- Prefer short-lived credentials and automatic rotation.
- Store unavoidable secrets in a vault, described in [[34-Secret-Management]].
- Scope permissions tightly, applying least privilege from [[26-Separation-of-Duties-and-Least-Privilege]].
- Separate identities between development and production.
- Monitor credential use for anomalies, described in [[16-Audit-and-Monitoring-Systems]].

### Residual Risk

A compromised workload can use its own short-lived credential until expiry. Narrow scope and fast detection limit the damage. See [[36-Continuous-and-Context-Aware-Access]].

## Practical Example: Auditing Service Accounts in Python

This example checks synthetic service accounts for governance gaps.

### Purpose

To find service accounts with no owner or long-lived static credentials.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class ServiceAccount:
    identifier: str
    owner: str | None
    credential: str
    lifetime_days: int

accounts = [
    ServiceAccount("svc-17001", "team-data", "managed_token", 1),
    ServiceAccount("svc-17002", None, "static_secret", 365),
]

def needs_review(account: ServiceAccount) -> bool:
    return account.owner is None or (account.credential == "static_secret" and account.lifetime_days > 90)

for account in accounts:
    if needs_review(account):
        print(account.identifier)
```

### Explanation

The function flags accounts with no owner or long-lived static credentials. The synthetic account `svc-17002` is flagged. No secret values appear in the records.

### Execution and Expected Output Format

Run with `python svc.py`. Illustrative output:

```text
svc-17002
```

### Error Handling

Treat a missing owner as a critical finding.

### Security Considerations

Store only metadata. Keep real credentials in a vault.

### Limitations

This example checks two rules. Real audits evaluate scope and usage too.

### Testing

Assert that a managed token account with an owner is not flagged.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Sharing one service account across many services.
- Using static secrets when platform identities are available.
- Leaving service accounts out of reviews.
- Granting production permissions to development accounts.
- Forgetting to rotate credentials.

## Summary

Service accounts and workload identities let applications authenticate without a human. Shared static service accounts concentrate risk, while unique short-lived workload identities limit it. Both need owners, narrow scopes, automatic rotation, and inclusion in lifecycle and review processes.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [Kubernetes: Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/) — Kubernetes. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
