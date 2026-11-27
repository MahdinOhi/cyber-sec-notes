---
title: PDP PEP PIP PAP
module: Identity and Access Management
category: IAM Architecture
difficulty: Advanced
tags:
  - identity-and-access-management
  - iam-architecture
  - policy
  - xacml
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
---

# PDP PEP PIP PAP

> [!info]+ Key idea
>
> PDP, PEP, PIP, and PAP are the four components of a policy-based authorization architecture. The PDP decides, the PEP enforces, the PIP supplies data, and the PAP manages rules. Separating them lets one policy engine serve many applications.

## Introduction

Authorization can be embedded in application code. That works for a small application but becomes inconsistent at scale. A policy architecture separates the decision from the enforcement so that rules are written once and applied everywhere. The XACML specification from OASIS defines a reference architecture with four roles.

- PDP is the Policy Decision Point. It evaluates policy and returns a decision.
- PEP is the Policy Enforcement Point. It intercepts a request and applies the decision.
- PIP is the Policy Information Point. It supplies attributes needed for the decision.
- PAP is the Policy Administration Point. It creates, stores, and manages policy rules.

This note explains each role, how they interact, and the security issues that arise. Related notes include [[12-Authentication-and-Authorization-Services]], [[09-Enterprise-IAM-Architecture]], and [[27-Entitlement-Management]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or tokens in notes or scripts.

## The Four Components

### Policy Decision Point

The PDP is the brain of the architecture. It receives a request describing the subject, action, object, and context. It retrieves policy rules from the PAP and attributes from the PIP. It evaluates the rules and returns a decision such as Permit or Deny.

The PDP should be stateless where possible. It makes decisions from the request and the data it fetches. This allows it to scale horizontally.

### Policy Enforcement Point

The PEP is the guard at the resource. It intercepts each access request, builds a decision request, asks the PDP, and enforces the answer. If the PDP returns Permit, the PEP allows the action. If the PDP returns Deny or an error, the PEP blocks it.

The PEP must fail closed. If the PDP is unreachable, the safe behavior is to deny. A fail-open enforcement point bypasses the entire policy architecture.

### Policy Information Point

The PIP is the data source. It provides attributes that the PDP needs, such as user department, group membership, resource owner, and device compliance. The PIP may query a directory, a database, or a device management system. Attribute quality determines decision quality, as described in [[05-Identity-Attributes]].

### Policy Administration Point

The PAP is the management interface. Authoring tools and administrators use it to create, update, and publish policy rules. The PAP stores rules in a policy repository and makes them available to the PDP. Strong access control on the PAP is essential because changing a rule changes access across the whole system.

## A Mermaid Diagram of the Architecture

The diagram shows the flow between the four components.

```mermaid
flowchart TD
    U["User request"] --> PEP["Policy enforcement point"]
    PEP --> PDP["Policy decision point"]
    PDP --> PIP["Policy information point"]
    PIP --> ATTR["Attributes from stores"]
    ATTR --> PDP
    PAP["Policy administration point"] --> RULES["Policy rules"]
    RULES --> PDP
    PDP --> DEC["Permit or deny"]
    DEC --> PEP
    PEP --> RES["Protected resource"]
```

The request reaches the PEP, which asks the PDP. The PDP consults both the PIP for attributes and the PAP for rules. It returns a decision to the PEP, which allows or blocks the action. The PEP is the only component that touches the resource.

## Decision Requests and Responses

A decision request typically contains:

- Subject attributes, such as user identifier and role.
- Action, such as read or write.
- Resource attributes, such as owner and classification.
- Environment attributes, such as time and device compliance.

A decision response contains Permit, Deny, or an error such as Indeterminate. Some systems return obligations, which are actions the PEP must perform, such as logging or requiring step-up authentication.

Combining algorithms decide what happens when multiple rules apply. Common algorithms include deny-overrides, permit-overrides, and first-applicable. These are covered in the RBAC and ABAC module.

## Security Analysis

### Assets

Assets include policy rules, decision logs, attribute sources, and the enforcement points.

### Threats

- Policy misconfiguration that grants excessive access.
- Tampering with policy rules through the PAP.
- A fail-open PEP that allows access when the PDP is unavailable.
- Stale attributes from the PIP.
- Decision logging gaps that hide access.

### Trust Boundaries

The boundary between the PEP and PDP is a trust boundary. The PEP must authenticate to the PDP and trust its response. The boundary between the PDP and PIP is another. The PDP must trust only authorized attribute sources.

### Mitigations

- Restrict access to the PAP and log all rule changes.
- Make the PEP fail closed.
- Authenticate communications between components.
- Validate attribute sources and freshness.
- Log every decision with request context, as described in [[29-Identity-Audit-Trails]].
- Test policy changes before publishing, as covered in the RBAC and ABAC module.

### Residual Risk

A policy that is correct but too broad still grants excess access. Policy quality remains a human responsibility.

## Practical Example: A Minimal Decision Flow in Python

This example models a PEP calling a PDP with attributes from a PIP.

### Purpose

To show the separation of roles in code using synthetic data.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Request:
    subject_role: str
    action: str
    resource_owner: str

# PIP supplies attributes from a trusted store.
def pip_attributes(user_id: str) -> dict:
    return {"department": "finance", "employment_status": "active"}

# PDP evaluates rules.
def pdp_decide(request: Request, attrs: dict) -> str:
    if request.action == "read" and attrs["employment_status"] == "active":
        return "Permit"
    return "Deny"

# PEP enforces the decision.
def pep_enforce(request: Request) -> bool:
    attrs = pip_attributes("user-4001")
    return pdp_decide(request, attrs) == "Permit"

request = Request("analyst", "read", "team-finance")
print(pep_enforce(request))
```

### Explanation

The PEP gathers attributes through the PIP, asks the PDP, and enforces the result. The synthetic request is permitted for a read action by an active user. A real system uses a maintained policy engine and a rich request format.

### Execution and Expected Output Format

Run with `python policy.py`. Illustrative output:

```text
True
```

### Error Handling

The PEP must deny when the PDP raises an error or returns an unexpected value. Implement fail-closed behavior.

### Security Considerations

Do not hardcode policy in the PEP. Store rules in the PAP and have the PDP fetch them.

### Limitations

This example omits authentication between components, obligations, and combining algorithms.

### Testing

Assert that a write action returns false under this rule.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Embedding decisions in the PEP instead of the PDP.
- Allowing the PEP to fail open.
- Giving application teams write access to the PAP.
- Trusting attributes from an unvalidated request.
- Failing to log decisions.

## Summary

PDP, PEP, PIP, and PAP separate authorization into decision, enforcement, data, and management roles. This separation provides consistent policy across applications and clear auditability. The PEP must fail closed, the PAP must be tightly controlled, and the PIP must supply trustworthy attributes. The architecture is a foundation of scalable authorization.

## References

- [XACML 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
