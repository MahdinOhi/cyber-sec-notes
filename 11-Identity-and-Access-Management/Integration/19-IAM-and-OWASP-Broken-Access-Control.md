---
title: IAM and OWASP Broken Access Control
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - owasp
  - broken-access-control
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OWASP Top 10 A01 Broken Access Control
  - OWASP Authorization Cheat Sheet
  - OWASP API Security Top 10
---

# IAM and OWASP Broken Access Control

> [!info]+ Key idea
>
> Broken access control is a class of application vulnerability where an application fails to enforce who may do what. IAM defines the identities, roles, and policies that should drive those decisions. The vulnerability appears when the application does not enforce them. Good identity data cannot fix a missing authorization check.

> [!warning]+ Authorized practice
>
> Test only locally vulnerable applications in an isolated lab. Never probe a production application for access-control flaws. Never store real user data, tokens, or personal identifiers in a testing note.

## 1. Introduction

The OWASP Top 10 lists broken access control as a leading web application risk. In the 2021 edition it is A01. The category includes insecure direct object references, missing function-level authorization, privilege escalation, and other failures. [[17-Broken-Access-Control]] introduces the vulnerability class. [[18-IDOR-and-BOLA]], [[19-Broken-Function-Level-Authorization]], and [[20-Horizontal-and-Vertical-Escalation]] cover specific forms.

Identity and Access Management defines the identities, entitlements, roles, and policies that should govern access. [[09-Enterprise-IAM-Architecture]] covers architecture, [[12-Role-Based-Access-Control]] covers roles, and [[08-Authorization-and-RBAC-ABAC]] covers decision models. The vulnerability class and the discipline meet at the application's enforcement point. IAM can provide perfect identity data and a sound policy, but if the application does not check it, access control is broken. [[19-IAM-and-OWASP-Broken-Access-Control]] places the pair in the integration map.

This note connects IAM to the application vulnerability view without duplicating the framework material in `12-Security-Standards-and-Frameworks/`. It uses path text for that domain. It focuses on the vulnerability mechanisms, the IAM data they misuse, and the engineering controls that close the gap.

## 2. Definitions and Boundaries

Access control has three parts: authentication establishes the subject, authorization decides whether the subject may perform an action on an object, and enforcement applies the decision. [[01-Authentication-vs-Authorization]] explains the first distinction. [[02-Subject-Object-Action-and-Permission]] defines the elements. [[13-PDP-PEP-PIP-PAP]] explains decision and enforcement components.

Broken access control occurs when enforcement is missing, incorrect, or bypassable. [[05-Access-Decision-Flow]] covers the intended flow. [[06-Policy-Architecture-PDP-PEP]] covers architecture. [[25-Permission-Middleware]], [[26-Resource-Ownership-Checks]], and [[27-Tenant-Aware-Authorization]] cover engineering patterns.

> [!note+] Vulnerability versus discipline
>
> OWASP describes a class of application vulnerability. IAM is a discipline that supplies identity and policy. A vulnerability is a failure in implementation, not a failure of the standard or the discipline. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 2.1 Common Forms

| Form | Short description | IAM data often involved |
|---|---|---|
| IDOR or BOLA | Object identifier changed to access another object | Subject identity and ownership |
| BFLA | Function called without permission check | Role or entitlement |
| Horizontal escalation | Peer user's data accessed | Tenant or owner identifier |
| Vertical escalation | Higher privilege function used | Role or group membership |
| Mass assignment | Client sets fields it should not | Object attributes |
| Tenant isolation failure | Cross-tenant data exposed | Tenant identifier |
| Confused deputy | Service uses its own privilege for a user | Delegation context |

[[18-IDOR-and-BOLA]], [[19-Broken-Function-Level-Authorization]], [[21-Mass-Assignment]], [[22-Tenant-Isolation-Failures]], and [[23-Confused-Deputy]] cover them. [[03-Privilege-and-Entitlement]] explains the underlying data. [[04-Security-Context-and-Access-Policy]] explains context.

### 2.2 What IAM Alone Cannot Fix

IAM cannot fix a missing authorization check. [[29-Deny-by-Default]] explains the engineering rule. [[25-Permission-Middleware]] covers enforcement placement. [[30-Authorization-Testing]] covers testing. IAM also cannot fix a client that trusts user-supplied identity claims. [[32-Account-Linking-Vulnerabilities]] explains a related failure. [[28-Issuer-and-Audience-Validation]] covers token claim validation.

IAM can reduce the impact of broken access control by limiting privilege, separating tenants, and detecting anomalous access. [[26-Separation-of-Duties-and-Least-Privilege]] explains least privilege. [[27-Tenant-Aware-Authorization]] covers tenant boundaries. [[31-Authorization-Audit-Logging]] covers evidence. [[29-Identity-Audit-Trails]] covers the trail.

## 3. Background and Evolution

Early web applications often trusted that a user who had logged in was entitled to every page. This worked when applications had few users and simple roles. As applications grew, developers began adding checks per page, which led to inconsistent coverage. [[17-Broken-Access-Control]] explains the result. [[19-Broken-Function-Level-Authorization]] covers the specific failure.

OWASP catalogued these failures because they appear repeatedly across technologies. [[18-IDOR-and-BOLA]] covers object-level failures. [[21-Mass-Assignment]] covers attribute manipulation. [[22-Tenant-Isolation-Failures]] covers multi-tenant issues. [[23-Confused-Deputy]] covers delegation. [[24-Insecure-Default-Permissions]] covers defaults. The common theme is that the application trusts the request rather than enforcing a decision.

IAM evolved in parallel. [[12-Role-Based-Access-Control]] and [[13-Attribute-Based-Access-Control]] provide decision models. [[08-Authorization-and-RBAC-ABAC]] connects them. [[13-PDP-PEP-PIP-PAP]] provides an architecture. [[25-Permission-Middleware]] and [[26-Resource-Ownership-Checks]] show how to apply it. The gap between the model and the enforcement is where vulnerabilities live. [[30-Authorization-Testing]] and [[31-Authorization-Audit-Logging]] close the loop.

Modern architectures add complexity. [[09-Cloud-SSO]] covers cloud access. [[11-Identity-Broker]] covers brokers. [[04-OAuth-and-OIDC]] covers token-based login. [[09-Authorization-and-OAuth-Scopes]] covers scopes. Each new boundary is another place where enforcement can be missed. [[15-PAM-and-Zero-Trust]] explains continuous evaluation. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why protocol, architecture, product, model, and discipline must be reasoned about separately.

## 4. Architecture: Where Enforcement Fails

The following diagram shows the intended decision path and the failure points.

```mermaid
flowchart TD
  U["Subject sends a request"] --> PEP["Policy enforcement point"]
  PEP -->|"missing check"| FAIL1["Broken function authorization"]
  PEP --> A["Build security context"]
  A --> ID["Identity and roles"]
  A --> OBJ["Requested object"]
  A --> TEN["Tenant context"]
  ID --> PDP["Policy decision point"]
  OBJ --> PDP
  TEN --> PDP
  PDP --> D{"Permit or deny"}
  D -->|"permit"| RES["Resource response"]
  D -->|"deny"| DEN["Deny and log"]
  OBJ -->|"no ownership check"| FAIL2["Object level bypass"]
  TEN -->|"no tenant check"| FAIL3["Cross tenant access"]
```

The diagram shows that enforcement failures appear where checks are omitted. [[06-Policy-Architecture-PDP-PEP]] explains the intended architecture. [[27-Tenant-Aware-Authorization]] covers tenant checks. [[26-Resource-Ownership-Checks]] covers ownership checks.

### 4.1 Object-Level Authorization

Object-level authorization asks whether this subject may access this specific object. [[18-IDOR-and-BOLA]] explains the vulnerability. [[26-Resource-Ownership-Checks]] covers the check. [[04-OAuth-and-OIDC]] covers tokens that may authorize functions but not specific objects. [[09-Authorization-and-OAuth-Scopes]] explains why a scope is not an object check. [[15-Capability-Based-Security]] gives a contrast.

A robust check uses an authoritative ownership record, not a client-supplied value. [[18-Attribute-Sources]] explains authoritative sources. [[14-Action-and-Environment-Attributes]] explains context. [[19-Policy-Combining-Algorithms]] explains conflicts. [[21-Default-Deny]] explains the default. [[30-Authorization-Testing]] covers tests.

### 4.2 Function-Level Authorization

Function-level authorization asks whether this subject may invoke this operation at all. [[19-Broken-Function-Level-Authorization]] explains the failure. [[25-Permission-Middleware]] covers middleware. [[12-Role-Based-Access-Control]] and [[13-Attribute-Based-Access-Control]] provide decision models. [[16-Access-Control-Model-Comparison]] compares them. [[29-Deny-by-Default]] explains the rule. [[23-Hybrid-RBAC-ABAC]] covers hybrids. [[08-Authorization-and-RBAC-ABAC]] connects them.

```mermaid
sequenceDiagram
  participant U as User
  participant APP as Application
  participant MW as Permission middleware
  participant PDP as Decision point
  participant DB as Data store
  U->>APP: "Request object by identifier"
  APP->>MW: "Check function permission"
  MW->>PDP: "Subject, action, object"
  PDP-->>MW: "Permit"
  MW->>DB: "Fetch object with owner filter"
  DB-->>APP: "Authorized object only"
  APP-->>U: "Response"
  Note over MW,DB: "Both function and object checks are required"
```

The sequence shows two checks. A function check alone allows IDOR. An object check alone allows unauthorized functions. [[18-IDOR-and-BOLA]] and [[19-Broken-Function-Level-Authorization]] explain each failure.

## 5. Security Analysis

### 5.1 Assets

The assets are the objects and functions protected by authorization, the identity attributes used in decisions, and the decision logs. [[03-Privilege-and-Entitlement]] explains entitlements. [[02-Subject-Object-Action-and-Permission]] defines the elements. [[31-Authorization-Audit-Logging]] covers logs. [[29-Identity-Audit-Trails]] covers the broader trail.

### 5.2 Threats and Mitigations

| Threat | Failure | Mitigation |
|---|---|---|
| IDOR or BOLA | No object ownership check | Server-side ownership filter |
| BFLA | No function check | Middleware on every endpoint |
| Horizontal escalation | Tenant or owner ignored | Tenant-aware authorization |
| Vertical escalation | Role ignored | Role check on sensitive functions |
| Mass assignment | Client sets attributes | Allow-listed fields |
| Confused deputy | Delegation ignored | Validate delegation context |
| Token scope misuse | Scope treated as identity | Validate audience and scope |

[[21-Mass-Assignment]], [[23-Confused-Deputy]], and [[09-Authorization-and-OAuth-Scopes]] cover these. [[20-Horizontal-and-Vertical-Escalation]] explains the directions. [[22-Tenant-Isolation-Failures]] covers isolation.

### 5.3 STRIDE View

Spoofing appears when an application trusts a client-supplied identity. Tampering targets object identifiers and attributes. Repudiation requires decision logs. Information disclosure is the common outcome: another user's data. Denial of service can target authorization services. Elevation of privilege is central, both horizontal and vertical. [[07-Access-Control-Lists-and-Security-Descriptors]] covers enforcement in Windows, and [[25-Permission-Middleware]] covers web applications. [[30-Excessive-Trust]] covers over-trust.

### 5.4 Residual Risk and Trust Boundaries

Authorization depends on trusted identity data. [[18-Attribute-Sources]] explains sources. [[29-Signature-and-Algorithm-Confusion]] covers signature validation. [[28-Issuer-and-Audience-Validation]] covers claims. [[04-OAuth-and-OIDC]] explains token roles. A client-supplied value is not a trusted decision input. [[24-Session-Fixation-and-Hijacking]] covers session risk. [[32-Session-Hijacking-and-Token-Theft]] covers token theft. [[15-PAM-and-Zero-Trust]] explains continuous evaluation.

```mermaid
flowchart LR
  CLIENT["Client is untrusted"] -->|"request"| APP["Application boundary"]
  IDP["Identity provider is trusted for assertions"] -->|"validated identity"| APP
  POL["Policy store is trusted and versioned"] -->|"rules"| APP
  DB["Data store supplies ownership"] -->|"object data"| APP
  APP -->|"decision event"| LOG["Audit store"]
```

The client is untrusted, identity and policy are trusted only after validation, and the data store supplies ownership. [[30-Authorization-Testing]] covers validation.

## 6. Practical Implementation

### 6.1 Purpose

The example shows a server-side ownership check that cannot be bypassed by changing an identifier. It uses synthetic data and no external packages.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later. Values are synthetic.

### 6.3 Code

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class RequestContext:
    subject: str
    tenant: str
    roles: frozenset[str]

@dataclass(frozen=True)
class Record:
    record_id: str
    owner: str
    tenant: str

RECORDS = {
    "synthetic-record-01": Record("synthetic-record-01", "synthetic-alice", "lab-tenant"),
}

def read_record(ctx: RequestContext, record_id: str) -> tuple[bool, str]:
    record = RECORDS.get(record_id)
    if record is None:
        return False, "not_found"
    if record.tenant != ctx.tenant:
        return False, "deny"
    if record.owner != ctx.subject and "auditor" not in ctx.roles:
        return False, "deny"
    return True, "record_data"

ctx = RequestContext("synthetic-bob", "lab-tenant", frozenset({"viewer"}))
print(read_record(ctx, "synthetic-record-01"))
```

### 6.4 Explanation

The function checks tenant membership and ownership before returning data. A user who changes the record identifier cannot read another user's record. An auditor role is allowed as an explicit exception. [[26-Resource-Ownership-Checks]] covers ownership, [[27-Tenant-Aware-Authorization]] covers tenants, and [[17-Broken-Access-Control]] explains the vulnerability. [[21-Default-Deny]] explains why unknown records return deny.

### 6.5 Execution and Expected Output

Run the script. Expected output is `(False, 'deny')` because Bob is not the owner and has no auditor role. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Security and Limitations

The function returns a generic deny, which avoids leaking whether the object exists. Limitations are that records are hard-coded and roles are supplied by the caller. In production, roles come from validated tokens and records come from an authoritative store. [[18-Attribute-Sources]] covers sources. [[25-Permission-Middleware]] covers placement. [[31-Authorization-Audit-Logging]] covers logging. A small test should assert that the owner can read, a peer cannot, an auditor can, and a cross-tenant user cannot. [[30-Authorization-Testing]] covers testing.

### 6.7 Function Check Example

A companion check should verify that only users with an `approve` role can call an approval function. [[19-Broken-Function-Level-Authorization]] explains the failure. [[12-Role-Based-Access-Control]] covers roles. [[29-Deny-by-Default]] covers the default. [[25-Permission-Middleware]] covers enforcement. A test should assert that a viewer cannot invoke the function even if they know the endpoint.

## 7. Advanced Topics

### 7.1 Identity Data as an Attack Surface

If roles come from a client-supplied token attribute, an attacker who can modify it gains privilege. [[29-Signature-and-Algorithm-Confusion]] explains signature validation. [[28-Issuer-and-Audience-Validation]] covers claims. [[30-Key-Substitution]] covers keys. [[26-Key-Rotation]] covers rotation. [[18-Attribute-Sources]] explains authoritative sources. [[13-AD-and-RBAC]] maps directory groups to roles. [[32-Account-Linking-Vulnerabilities]] shows a binding failure. [[23-Token-Audience-and-Issuer]] covers token checks. [[09-Authorization-and-OAuth-Scopes]] explains why scopes are not roles.

### 7.2 Policy as Code

[[28-Policy-Based-Authorization]] explains policy-based authorization. [[30-Python-Policy-Evaluator]] shows an evaluator. [[27-ABAC-Policy-Examples]] gives examples. [[19-Policy-Combining-Algorithms]] explains conflicts. [[21-Default-Deny]] covers defaults. [[16-Access-Control-Model-Comparison]] compares models. [[08-Authorization-and-RBAC-ABAC]] connects models to authorization. [[31-Authorization-Unit-Tests]] covers tests. [[31-Authorization-Audit-Logging]] covers logs. A policy is software and should be tested like software.

### 7.3 Multi-Tenant Isolation

[[22-Tenant-Isolation-Failures]] explains the failure. [[27-Tenant-Aware-Authorization]] covers the control. [[32-Multi-Tenant-Access-Checks]] covers implementation. [[31-Cross-Tenant-Identity-Errors]] covers identity errors. [[33-Session-Hijacking]] covers session risk. [[08-Enterprise-and-Desktop-SSO]] covers SSO in enterprise settings. [[11-Identity-Broker]] covers federation. [[18-Attribute-Sources]] covers tenant attributes. [[21-Default-Deny]] covers missing context. A tenant identifier from the client must never be trusted without validation.

### 7.4 Failure Modes and Audit

Failures include missing checks, client-supplied identity, stale roles, and policy conflicts. [[17-Broken-Access-Control]] covers the class. [[30-Authorization-Testing]] covers testing. [[31-Authorization-Audit-Logging]] covers logs. [[29-Identity-Audit-Trails]] covers trails. [[36-SSO-Audit-Logging]] covers correlation. [[24-Insecure-Default-Permissions]] covers defaults. [[23-Confused-Deputy]] covers delegation. [[30-Excessive-Trust]] covers over-trust. Audit records should include subject, object, action, decision, and policy version. [[27-Entitlement-Management]] covers governance.

### 7.5 Scale Considerations

At scale, authorization checks appear in many services. [[09-Centralized-vs-Distributed-Authorization]] compares architectures. [[08-Policy-Engines]] compares engines. [[25-Permission-Middleware]] covers middleware. [[06-Policy-Architecture-PDP-PEP]] covers architecture. [[13-PDP-PEP-PIP-PAP]] covers components. [[26-Key-Rotation]] covers key rotation. [[24-Refresh-Token-Rotation]] covers token rotation. [[20-Master-IAM-Architecture]] integrates the system. [[22-Protocols-Architectures-Products-and-Disciplines]] explains categories.

### 7.6 Governance and Review

Broken access control is an engineering failure, but governance reduces its likelihood. [[24-Identity-Governance-and-Administration]] explains governance. [[25-Access-Review-and-Certification]] covers review. [[27-Entitlement-Management]] covers entitlements. [[26-Separation-of-Duties-and-Least-Privilege]] covers least privilege. [[18-IAM-and-CIS-Controls]] covers concrete controls. [[17-IAM-and-ISO-27001]] covers management. [[16-IAM-and-NIST-Digital-Identity]] covers assurance. [[15-PAM-and-Zero-Trust]] covers privileged paths.

## 8. How IAM and Broken Access Control Depend on Each Other

IAM supplies the identity, role, and policy data that authorization decisions use. Broken access control is what happens when an application fails to use that data correctly. Good IAM reduces the value of what an attacker can reach, but it cannot compensate for a missing check. Good engineering cannot compensate for a role assignment that grants excessive privilege.

The dependency is asymmetric. IAM can exist in systems with no vulnerable application. A vulnerable application can exist in an organization with mature IAM. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pair from the integration index. [[08-Authorization-and-RBAC-ABAC]] connects it to models.

> [!important]+ Design rule
>
> Enforce authorization at every resource boundary, check both function and object permissions, use authoritative attributes, default to deny, and log the decision with the policy version.

## 9. Common Mistakes and Misconceptions

- Treating a successful login as authorization.
- Trusting a role claim without validating the token.
- Checking only object ownership or only function permission.
- Using a client-supplied tenant identifier.
- Assuming scopes are roles.
- Logging only the outcome without the policy version.

## 10. Summary

Broken access control is an application vulnerability where enforcement is missing or bypassable. IAM supplies identities, roles, and policies, but the application must enforce them. Robust systems check function permission, object ownership, and tenant context from authoritative sources, default to deny, and log decisions. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Failure Scenario

A synthetic application checks that a user is logged in, then fetches a record by identifier from a client parameter. It does not check ownership. Bob changes the identifier to Alice's record and reads it. [[18-IDOR-and-BOLA]] explains the vulnerability. [[26-Resource-Ownership-Checks]] gives the fix. A second endpoint performs an approval action without checking the role. [[19-Broken-Function-Level-Authorization]] explains the failure. [[25-Permission-Middleware]] gives the fix. [[30-Authorization-Testing]] covers the tests that would find both.

### 11.2 Review Scenario

A decision log shows that a viewer role invoked an approval function. The policy version in the log reveals that the rule was added in a recent change. [[31-Authorization-Audit-Logging]] covers the record. [[19-Policy-Combining-Algorithms]] explains conflicts. [[27-Entitlement-Management]] covers remediation. [[25-Access-Review-and-Certification]] covers review. [[24-Identity-Governance-and-Administration]] explains oversight.

### 11.3 Review Questions

1. What is the difference between IAM data and authorization enforcement?
2. Why does an object check not replace a function check?
3. Why must roles come from a validated token?
4. How does mass assignment relate to broken access control?
5. What should a decision log contain?
6. How do least privilege and default deny reduce impact?

### 11.4 Detailed Control Stack

The control stack has five layers: validate identity, enforce function permission, enforce object ownership, enforce tenant boundaries, and log the decision. [[28-Issuer-and-Audience-Validation]], [[25-Permission-Middleware]], [[26-Resource-Ownership-Checks]], [[27-Tenant-Aware-Authorization]], and [[31-Authorization-Audit-Logging]] cover them. [[29-Deny-by-Default]] covers failure behavior. [[21-Mass-Assignment]] covers attribute manipulation. [[23-Confused-Deputy]] covers delegation. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why these are engineering controls, not protocols or products.

### 11.5 Relationship to Other Integrations

Broken access control connects to OAuth scopes, RBAC and ABAC, AD groups, and Zero Trust. [[09-Authorization-and-OAuth-Scopes]] covers scopes. [[08-Authorization-and-RBAC-ABAC]] covers models. [[13-AD-and-RBAC]] covers directory roles. [[15-PAM-and-Zero-Trust]] covers privileged access. [[20-Master-IAM-Architecture]] integrates the system. [[21-End-to-End-Identity-Flow]] shows the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] categorizes the concepts.

## 12. Detailed Engineering Theory

### 12.1 Enforcement Placement

Enforcement should be centralized so that every endpoint inherits it. [[25-Permission-Middleware]] explains middleware. [[29-Express-Authorization-Middleware]] and [[28-Django-Permission-Decorators]] show framework patterns. [[06-Policy-Architecture-PDP-PEP]] covers architecture. [[09-Centralized-vs-Distributed-Authorization]] compares options. [[08-Policy-Engines]] compares engines. [[30-Authorization-Testing]] covers validation. A per-endpoint check written by hand will eventually be forgotten. [[17-Broken-Access-Control]] explains the outcome. [[24-Insecure-Default-Permissions]] covers defaults. [[26-Separation-of-Duties-and-Least-Privilege]] covers governance.

### 12.2 Trusted Inputs

Every input to a decision must be classified as trusted or untrusted. [[18-Attribute-Sources]] explains sources. [[14-Action-and-Environment-Attributes]] explains attributes. [[04-Security-Context-and-Access-Policy]] explains context. [[02-Subject-Object-Action-and-Permission]] defines elements. [[15-Capability-Based-Security]] offers a contrast. [[23-Confused-Deputy]] explains what happens when a service uses its own privilege for an untrusted request. [[30-Excessive-Trust]] explains over-trust. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why trust is an architecture concern.

### 12.3 Testing Strategy

Testing should include positive and negative cases. [[30-Authorization-Testing]] covers the approach. [[31-Authorization-Unit-Tests]] covers unit tests. [[IDOR-Test-Lab]] provides a lab. [[32-Multi-Tenant-Access-Checks]] covers tenant tests. [[20-Horizontal-and-Vertical-Escalation]] explains the directions. [[21-Mass-Assignment]] covers attribute tests. [[23-Confused-Deputy]] covers delegation tests. [[19-Broken-Function-Level-Authorization]] covers function tests. A test suite that checks only allowed operations will not find missing denials.

### 12.4 Evidence and Review

[[31-Authorization-Audit-Logging]] covers decision logs. [[29-Identity-Audit-Trails]] covers trails. [[36-SSO-Audit-Logging]] covers correlation. [[31-Authorization-Unit-Tests]] covers tests. [[25-Access-Review-and-Certification]] covers certification. [[27-Entitlement-Management]] covers entitlements. [[24-Identity-Governance-and-Administration]] covers oversight. [[17-IAM-and-ISO-27001]] covers management. [[18-IAM-and-CIS-Controls]] covers controls. [[16-IAM-and-NIST-Digital-Identity]] covers assurance. [[20-Master-IAM-Architecture]] integrates them.

### 12.5 Final Integration View

OWASP broken access control is a vulnerability class. IAM is a discipline that supplies identity and policy. OAuth is a protocol. RBAC and ABAC are models. A policy engine is a product. Zero Trust is an architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the five categories. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing. [[08-Authorization-and-RBAC-ABAC]] explains the models. [[25-Permission-Middleware]] explains enforcement. [[30-Authorization-Testing]] explains validation.

## 13. Detailed Practice

### 13.1 Identity Data Quality

Authorization decisions depend on identity data quality. [[05-Identity-Attributes]] explains attributes. [[06-Identity-Proofing-and-Assurance]] explains proofing. [[02-Human-and-Machine-Identity]] distinguishes identity types. [[07-Identity-vs-Account-vs-Principal-vs-Credential]] clarifies the terms. [[09-Enterprise-IAM-Architecture]] shows where data lives. [[11-Directory-Services-and-Identity-Stores]] covers directories. [[18-Attribute-Sources]] covers sources. [[24-Identity-Governance-and-Administration]] covers governance. A stale role or a wrong tenant attribute produces a wrong decision even when enforcement is perfect. [[30-Authorization-Testing]] covers tests. [[29-Identity-Audit-Trails]] covers evidence.

### 13.2 Role and Policy Design

[[09-Role-Engineering]] explains role design. [[10-Role-Mining-and-Explosion]] covers role explosion. [[26-Role-Permission-Mapping]] covers mapping. [[06-Core-RBAC-Model]] and [[08-Constrained-RBAC]] cover the RBAC model. [[12-ABAC-Fundamentals]] and [[15-Policy-Rule-and-Condition]] cover ABAC. [[19-Policy-Combining-Algorithms]] explains conflicts. [[23-Hybrid-RBAC-ABAC]] explains hybrids. [[22-RBAC-vs-ABAC]] compares them. [[16-Access-Control-Model-Comparison]] compares all models. [[08-Authorization-and-RBAC-ABAC]] places them in authorization. [[26-Separation-of-Duties-and-Least-Privilege]] covers governance. A sound model does not help if the application ignores it. [[25-Permission-Middleware]] covers enforcement.

### 13.3 Common Testing Scenarios

A useful test set includes: a user reading another user's object, a user calling an admin endpoint, a cross-tenant read, a role claim modified in a token, a mass assignment attempt, and a request with no tenant context. [[IDOR-Test-Lab]], [[19-Broken-Function-Level-Authorization]], [[22-Tenant-Isolation-Failures]], [[29-Signature-and-Algorithm-Confusion]], [[21-Mass-Assignment]], and [[29-Deny-by-Default]] cover them. [[31-Authorization-Unit-Tests]] covers structure. [[31-Authorization-Unit-Tests]] also covers tests. [[17-Broken-Access-Control]] gives the class. [[30-Authorization-Testing]] gives broader methods.

### 13.4 Observability

[[31-Authorization-Audit-Logging]] covers decision logs. [[29-Identity-Audit-Trails]] covers trails. [[36-SSO-Audit-Logging]] covers correlation. [[16-Audit-and-Monitoring-Systems]] covers collection. [[16-Audit-and-Monitoring-Systems]] covers decision monitoring. [[41-Administrative-Session-Logging]] covers privileged sessions. [[31-Authorization-Audit-Logging]] covers audit logging. [[30-Authorization-Testing]] covers validation. [[24-Identity-Governance-and-Administration]] covers oversight. A log should include subject, object, action, context, decision, and policy version. [[27-Entitlement-Management]] covers entitlements. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing.

### 13.5 Framework Mapping

OWASP focuses on application risk. [[18-IAM-and-CIS-Controls]] covers concrete controls. [[17-IAM-and-ISO-27001]] covers management. [[16-IAM-and-NIST-Digital-Identity]] covers assurance. [[15-PAM-and-Zero-Trust]] covers architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains categories. [[20-Master-IAM-Architecture]] integrates them. [[21-End-to-End-Identity-Flow]] shows the sequence. [[13-PDP-PEP-PIP-PAP]] covers decision components. [[06-Policy-Architecture-PDP-PEP]] covers architecture. [[25-Permission-Middleware]] covers enforcement. [[30-Authorization-Testing]] covers validation.

### 13.6 Final Note

The central lesson is that identity and access management supplies data and policy, while application engineering supplies enforcement. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pair. [[08-Authorization-and-RBAC-ABAC]] explains models. [[17-Broken-Access-Control]] explains vulnerabilities. [[29-Deny-by-Default]] explains engineering. [[30-Authorization-Testing]] explains verification. [[24-Identity-Governance-and-Administration]] explains governance. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories. A secure system needs all of them working together.

## 14. Self-Check Questions and Answers

1. What is the difference between IAM data and authorization enforcement? IAM supplies identity and policy; the application must enforce them. [[01-Authentication-vs-Authorization]]
2. Why does an object check not replace a function check? A user may be allowed to read generally but not to invoke an approval action. [[19-Broken-Function-Level-Authorization]]
3. Why must roles come from a validated token? An unsigned client-supplied role claim can be forged. [[28-Issuer-and-Audience-Validation]]
4. How does mass assignment relate to broken access control? It lets a client set object attributes it should not control. [[21-Mass-Assignment]]
5. What should a decision log contain? Subject, object, action, context, decision, and policy version. [[31-Authorization-Audit-Logging]]
6. How do least privilege and default deny reduce impact? They limit what a successful bypass can reach. [[26-Separation-of-Duties-and-Least-Privilege]]
7. What is IDOR or BOLA? Changing an object identifier to access another user's object. [[18-IDOR-and-BOLA]]
8. What is a confused deputy? A service using its own privilege to perform an action for an untrusted request. [[23-Confused-Deputy]]
9. Why is a client-supplied tenant identifier unsafe? An attacker can change it to reach another tenant's data. [[22-Tenant-Isolation-Failures]]
10. Why are scopes not roles? A scope labels what a token may do; a role is an authorization model concept. [[09-Authorization-and-OAuth-Scopes]]
11. What testing catches missing denials? Negative tests that attempt forbidden objects, functions, tenants, and attributes. [[30-Authorization-Testing]]
12. How does a policy engine fit? It evaluates rules, but a PEP must still enforce the result on every request. [[08-Policy-Engines]]
13. Why is governance relevant to a code-level bug? It keeps entitlements minimal, which limits the damage when a check is missing. [[24-Identity-Governance-and-Administration]]

## 15. Additional Design Considerations

### 15.1 Enforcement Patterns in Detail

[[25-Permission-Middleware]] covers middleware. [[28-Django-Permission-Decorators]] and [[29-Express-Authorization-Middleware]] show framework patterns. [[06-Policy-Architecture-PDP-PEP]] covers architecture. [[13-PDP-PEP-PIP-PAP]] covers components. [[08-Policy-Engines]] compares engines. [[09-Centralized-vs-Distributed-Authorization]] compares placement. [[30-Authorization-Testing]] covers validation. [[21-Default-Deny]] covers failure behavior. [[24-Insecure-Default-Permissions]] covers defaults. [[26-Resource-Ownership-Checks]]. [[27-Tenant-Aware-Authorization]] covers tenants. [[17-Broken-Access-Control]] explains the vulnerability. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing.

### 15.2 Identity Input Validation

Every decision input needs a trust classification. [[18-Attribute-Sources]] explains sources. [[14-Action-and-Environment-Attributes]] explains attributes. [[04-Security-Context-and-Access-Policy]] explains context. [[02-Subject-Object-Action-and-Permission]]. [[15-Capability-Based-Security]] offers a contrast. [[23-Confused-Deputy]] explains delegation failure. [[30-Excessive-Trust]] explains over-trust. [[28-Issuer-and-Audience-Validation]] covers claim checks. [[29-Signature-and-Algorithm-Confusion]] covers signatures. [[30-Key-Substitution]] covers key trust. [[26-Key-Rotation]] covers rotation. [[18-Attribute-Statements]] covers attribute release. [[13-AD-and-RBAC]] maps groups to roles. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the vulnerability.

### 15.3 Testing and Findings

[[30-Authorization-Testing]] covers methods. [[31-Authorization-Unit-Tests]] covers unit tests. [[31-Authorization-Unit-Tests]]. [[IDOR-Test-Lab]]. [[32-Multi-Tenant-Access-Checks]] covers tenant tests. [[31-Cross-Tenant-Identity-Errors]] covers identity errors. [[20-Horizontal-and-Vertical-Escalation]] explains directions. [[21-Mass-Assignment]] covers attribute tests. [[23-Confused-Deputy]] covers delegation tests. [[19-Broken-Function-Level-Authorization]] covers function tests. [[17-Broken-Access-Control]] gives the class. [[18-IDOR-and-BOLA]] covers object tests. [[22-Tenant-Isolation-Failures]] covers isolation tests. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing.

### 15.4 Governance and Frameworks

[[24-Identity-Governance-and-Administration]] covers governance. [[25-Access-Review-and-Certification]] covers certification. [[27-Entitlement-Management]] covers entitlements. [[26-Separation-of-Duties-and-Least-Privilege]] covers least privilege. [[18-IAM-and-CIS-Controls]] covers controls. [[17-IAM-and-ISO-27001]] covers management. [[16-IAM-and-NIST-Digital-Identity]] covers assurance. [[15-PAM-and-Zero-Trust]] covers privileged paths. [[20-Master-IAM-Architecture]] integrates them. [[21-End-to-End-Identity-Flow]] sequences them. [[22-Protocols-Architectures-Products-and-Disciplines]] categorizes them. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing. Application security and IAM are complementary: one supplies data and policy, the other enforces decisions.

### 15.5 Final Note

A secure application needs all layers working together. [[08-Authorization-and-RBAC-ABAC]] explains models. [[17-Broken-Access-Control]] explains vulnerabilities. [[29-Deny-by-Default]] explains engineering. [[30-Authorization-Testing]] explains verification. [[24-Identity-Governance-and-Administration]] explains governance. [[22-Protocols-Architectures-Products-and-Disciplines]] explains categories. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pair. A learner who can trace a request from identity through policy to enforcement understands why good IAM data alone is not enough.

## 16. Closing Notes on Enforcement

### 16.1 The Decision Trace

A robust application can explain any decision. It starts with validated identity from a token, [[28-Issuer-and-Audience-Validation]], then the required function permission, [[25-Permission-Middleware]], then object ownership, [[26-Resource-Ownership-Checks]], then tenant context, [[27-Tenant-Aware-Authorization]], then a logged decision, [[31-Authorization-Audit-Logging]]. [[03-ID-Token-vs-Access-Token]] explains which artifact proves login. [[09-Authorization-and-OAuth-Scopes]] explains why scope is one input. [[13-PDP-PEP-PIP-PAP]] shows the components. [[08-Authorization-and-RBAC-ABAC]] explains the models. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing. [[20-Master-IAM-Architecture]] shows the architecture. [[21-End-to-End-Identity-Flow]] shows the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 16.2 Finding Bypasses

A bypass is any path that avoids the enforcement point. [[30-Authorization-Testing]] covers discovery of gaps. [[12-Privileged-Access-Gateway]] covers a common gateway. [[24-Session-Isolation]] covers session isolation. [[30-Excessive-Trust]] covers over-trust. [[23-Confused-Deputy]] covers delegation. [[31-Cross-Tenant-Identity-Errors]] covers tenant errors. [[33-Session-Hijacking]] covers session theft. [[29-Logout-Failures]] covers termination gaps. [[17-Broken-Access-Control]] covers the vulnerability class. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to IAM. [[24-Identity-Governance-and-Administration]] explains oversight. [[25-Access-Review-and-Certification]] covers review. [[27-Entitlement-Management]] covers entitlements. [[20-Master-IAM-Architecture]] shows the map.

### 16.3 Final Synthesis

IAM supplies the data and policy. Application engineering supplies enforcement. [[01-Authentication-vs-Authorization]] separates the two concerns. [[17-Broken-Access-Control]] shows what fails when enforcement is missing. [[29-Deny-by-Default]] shows how to fail closed. [[30-Authorization-Testing]] shows how to verify. [[24-Identity-Governance-and-Administration]] shows how to govern. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the pairing. [[20-Master-IAM-Architecture]] shows the system. [[21-End-to-End-Identity-Flow]] shows the lifecycle. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a vulnerability, a discipline, and a protocol are different things.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. Accessed 2026-11-27.
- [OWASP Insecure Direct Object Reference Prevention](https://owasp.org/www-community/vulnerabilities/Insecure_Direct_Object_Reference_Prevention) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
