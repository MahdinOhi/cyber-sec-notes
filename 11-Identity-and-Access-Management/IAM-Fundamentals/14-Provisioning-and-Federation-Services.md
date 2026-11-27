---
title: Provisioning and Federation Services
module: Identity and Access Management
category: IAM Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - iam-architecture
  - provisioning
  - federation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7643
  - https://www.rfc-editor.org/rfc/rfc7644
---

# Provisioning and Federation Services

> [!info]+ Key idea
>
> Provisioning services create, update, and remove accounts in target systems. Federation services let identity information and authentication move across organizational boundaries. Together they connect the identity lifecycle to the systems that consume identity.

## Introduction

An identity is useful only when the systems that need it have an account for it. When a person joins, accounts must be created across email, directories, cloud platforms, and applications. When a person changes role, those accounts must be updated. When a person leaves, the accounts must be disabled. Provisioning automates these changes.

Federation handles the case where authentication must cross an organizational boundary. A partner organization may host an application, but the employee's home organization owns the identity. Federation lets the home organization authenticate the user and tell the partner who it authenticated. This note explains both service types. Related notes include [[19-Provisioning-and-Role-Assignment]], [[10-Identity-Providers-and-Service-Providers]], and [[17-Joiner-Mover-Leaver]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, tokens, or personal data in notes or scripts.

## Provisioning Services

A provisioning service moves identity data from an authoritative source to target systems. It is sometimes called an identity governance and administration tool or a user provisioning tool.

### Provisioning Operations

- Create an account when a new identity appears in the source.
- Update attributes when the source changes.
- Add or remove group memberships and entitlements.
- Disable an account when the identity is suspended.
- Delete or deprovision an account when the identity leaves.

### Provisioning Triggers

Provisioning can be event-driven or scheduled.

- Event-driven provisioning reacts to a change in the HR system, such as a new hire record.
- Scheduled provisioning runs at a fixed interval and reconciles all records.
- Request-driven provisioning runs when a workflow approves an access change, as described in [[28-Access-Request-and-Approval-Workflows]].

A robust design uses both event-driven changes for speed and scheduled reconciliation for correctness. Reconciliation is covered in [[22-Reconciliation-and-Orphaned-Accounts]].

### Connectors

A provisioning service uses connectors to talk to targets. A connector for a directory uses LDAP. A connector for a cloud service uses a vendor application programming interface. The System for Cross-domain Identity Management (SCIM), defined in RFC 7643 and RFC 7644, provides a standard schema and protocol for user provisioning, reducing the need for custom connectors.

## Federation Services

Federation services let two organizations trust each other's identity decisions.

### What Federation Provides

- Single sign-on across organizational boundaries.
- Attribute exchange with a controlled release policy.
- A trust agreement that defines which party authenticates the user.
- Single logout where the protocol supports it.

### Federation Standards

- SAML 2.0, an OASIS standard, is common for enterprise web single sign-on.
- OpenID Connect, built on OAuth 2.0, is common for consumer and mobile applications.
- Security Token Service implementations exchange one token type for another.

Federation is described in [[10-Identity-Providers-and-Service-Providers]]. Workload identity federation is described in [[32-Short-Lived-Credentials-and-Workload-Federation]].

## A Mermaid Diagram of Provisioning and Federation

The diagram shows both flows side by side.

```mermaid
flowchart TD
    HR["Authoritative HR source"] --> PV["Provisioning service"]
    PV --> DIR["Directory account"]
    PV --> CLOUD["Cloud account"]
    PV --> APP["Application account"]
    IDP["Home identity provider"] --> FED["Federation trust"]
    FED --> SP["Partner service provider"]
    USER["User"] --> IDP
    SP --> RES["Partner resource"]
```

Provisioning pushes account records to targets. Federation carries authentication statements to a partner. The two flows are complementary. Provisioning answers "does an account exist and what are its attributes." Federation answers "did the home organization authenticate this user."

## Security Analysis

### Assets

Assets include connectors, service credentials, provisioned accounts, federation metadata, and signing keys.

### Threats

- Provisioning a new account with excessive default access.
- Failing to deprovision a leaver, which creates an orphaned account.
- A compromised connector credential that can change many accounts.
- Federation metadata tampering that redirects users to a malicious identity provider.
- Over-release of attributes across a federation boundary.

### Trust Boundaries

The connection between a provisioning service and a target is a trust boundary. Connector credentials must be protected and scoped. The federation relationship is a formal trust boundary requiring metadata validation and key protection.

### Mitigations

- Use least privilege for connector accounts.
- Store connector credentials in a vault, described in [[34-Secret-Management]].
- Require approval for high-impact entitlements, described in [[28-Access-Request-and-Approval-Workflows]].
- Verify federation metadata and signing keys from trusted sources.
- Release only required attributes.
- Reconcile target systems on a schedule.
- Log every provisioning action, described in [[29-Identity-Audit-Trails]].

### Residual Risk

A target system may not support automated provisioning. Such systems need manual processes and compensating review controls.

## Practical Example: A Provisioning Change Record in Python

This example models a synthetic provisioning event and checks for a risky default.

### Purpose

To show how a provisioning service can flag an account created with excessive access.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class ProvisionEvent:
    identifier: str
    action: str
    groups: list

def risky_create(event: ProvisionEvent) -> bool:
    return event.action == "create" and "admins" in event.groups

event = ProvisionEvent("user-5001", "create", ["employees", "admins"])
print(risky_create(event))
```

### Explanation

The dataclass records a synthetic provisioning event. The function flags a creation event that includes an administrative group. Such an event should require approval before it is applied.

### Execution and Expected Output Format

Run with `python provision.py`. Illustrative output:

```text
True
```

### Error Handling

Reject events with unknown actions rather than applying them by default.

### Security Considerations

Do not include credential values in provisioning events. Use a vault reference where needed.

### Limitations

This example checks one group. Real provisioning applies a full policy and approval workflow.

### Testing

Assert that a create event without the admin group returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Granting broad default access to newly provisioned accounts.
- Ignoring deprovisioning failures.
- Hardcoding connector credentials in scripts.
- Trusting federation metadata without verification.
- Using custom connectors when a standard such as SCIM exists.

## Summary

Provisioning services automate account creation, update, and removal across target systems. Federation services carry authentication and attributes across organizational boundaries. Provisioning maintains accounts, while federation transports trust. Both require protected credentials, least privilege, validation, and thorough logging.

## References

- [RFC 7643: SCIM Core Schema](https://www.rfc-editor.org/rfc/rfc7643) — IETF. Accessed 2026-11-27.
- [RFC 7644: SCIM Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
