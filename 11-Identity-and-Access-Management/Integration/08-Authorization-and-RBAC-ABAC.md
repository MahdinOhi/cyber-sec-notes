---
title: Authorization and RBAC and ABAC
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - authorization
  - rbac
  - abac
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST RBAC Standard
  - OASIS XACML 3.0
  - OWASP Authorization Cheat Sheet
---

# Authorization and RBAC and ABAC

> [!info]+ Key idea
>
> Authorization decides what an authenticated subject may do. Role-based access control groups permissions by role; attribute-based access control decides from attributes of the subject, object, action, and environment. RBAC is simpler to administer; ABAC is more expressive. Most mature systems use a hybrid.

> [!warning]+ Authorized practice
>
> Use synthetic roles, users, and resources in an isolated lab. Never derive real entitlements from production directories in a note, and never store personal data in policy examples.

## 1. Introduction

Authentication establishes who a principal is. Authorization decides what that principal may do. [[01-Authentication-vs-Authorization]] explains the boundary. A login that succeeds does not grant access; a separate decision does.

Two models dominate practical authorization. Role-based access control (RBAC) assigns permissions to roles and assigns roles to users. Attribute-based access control (ABAC) evaluates a policy against attributes of the subject, the object, the action, and the environment. [[12-Role-Based-Access-Control]] and [[13-Attribute-Based-Access-Control]] introduce them. [[16-Access-Control-Model-Comparison]] compares them with other models.

This note connects authorization fundamentals to these two models. It explains the architecture that evaluates policies, the tradeoffs between the models, and how to choose and combine them. It does not repeat the full model definitions from those notes.

## 2. Definitions and Boundaries

A subject is an actor, usually an authenticated principal. An object is a resource being accessed. An action is an operation such as read, write, or delete. A permission is an approval to perform an action on an object. A policy is a rule that maps a set of conditions to a decision. [[02-Subject-Object-Action-and-Permission]] defines these terms.

RBAC introduces the role, which is a named collection of permissions. A user is assigned to one or more roles. [[06-Core-RBAC-Model]] describes the core model, [[07-Hierarchical-RBAC]] adds role inheritance, and [[08-Constrained-RBAC]] adds constraints such as separation of duties. [[05-Constraints-and-Separation-of-Duties]] explains the constraint family.

ABAC introduces attributes and rules. Subject attributes describe the user; object attributes describe the resource; action attributes describe the operation; environment attributes describe context such as time or network. [[13-Subject-and-Object-Attributes]] and [[14-Action-and-Environment-Attributes]] cover them. A policy combines attributes into a decision, and combining algorithms resolve conflicts. [[19-Policy-Combining-Algorithms]] explains the algorithms.

The policy architecture is shared by both models. The policy decision point (PDP) evaluates policies. The policy enforcement point (PEP) intercepts requests and enforces decisions. The policy information point (PIP) supplies attributes. The policy administration point (PAP) manages policies. [[13-PDP-PEP-PIP-PAP]] and [[17-ABAC-PDP-PEP-PAP-PIP]] explain the architecture.

> [!note]+ Model versus architecture
>
> RBAC and ABAC are models: ways of structuring decisions. PDP and PEP are architecture components: places where decisions are made and enforced. A product may implement either model using that architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 2.1 RBAC and ABAC Compared

| Aspect | RBAC | ABAC |
|---|---|---|
| Decision basis | Role membership | Attributes and rules |
| Administration | Assign roles to users | Write and maintain policies |
| Expressiveness | Moderate | High |
| Review clarity | High | Moderate |
| Dynamic context | Weak | Strong |
| Scale of roles | Can explode | Can grow in policy count |
| Best fit | Stable job functions | Fine-grained and contextual rules |

RBAC is easy to explain to an auditor: list the roles and the members. ABAC can express rules that RBAC cannot, such as "allow access only during business hours from a managed device". [[22-RBAC-vs-ABAC]] gives a fuller comparison. [[24-Use-Case-and-Complexity-Comparison]] helps choose.

### 2.2 Hybrid Models

A hybrid uses RBAC for baseline access and ABAC for exceptions or fine-grained rules. A user has a role that grants general access, and an attribute rule narrows it by department, region, or sensitivity. [[23-Hybrid-RBAC-ABAC]] explains the pattern. Most large systems are hybrids in practice, whether by design or by evolution. The advantage is administrative clarity for common cases and expressiveness where needed. The cost is two policy surfaces to govern.

## 3. Background and Evolution

Access control began with discretionary and mandatory models. [[10-Discretionary-Access-Control]] and [[11-Mandatory-Access-Control]] describe them. Role-based access control was formalized to reduce the administrative cost of assigning permissions directly to users. The NIST RBAC model defined core, hierarchical, and constrained variants. [[06-Core-RBAC-Model]], [[07-Hierarchical-RBAC]], and [[08-Constrained-RBAC]] follow that structure.

RBAC became the default in enterprise systems because it maps to job functions. It also has a weakness: role explosion. When every small variation in access needs a new role, the number of roles becomes unmanageable. [[10-Role-Mining-and-Explosion]] discusses the problem. [[09-Role-Engineering]] explains how to design roles well.

ABAC emerged to handle dynamic and fine-grained decisions. XACML, an OASIS standard, provided a policy language and an architecture for distributed authorization. [[16-XACML-Concepts]] explains the concepts. ABAC is powerful but harder to administer and review, because the decision depends on many attributes. A wrong attribute value can silently change access.

The modern trend is policy as code, with version-controlled policies, automated tests, and continuous evaluation. [[28-Policy-Based-Authorization]] and [[30-Python-Policy-Evaluator]] show implementations. This brings software engineering discipline to authorization, which is appropriate because authorization logic is software.

## 4. Architecture: The Decision Path

The following diagram shows how a request becomes a decision.

```mermaid
flowchart TD
  R["Subject requests action on object"] --> PEP["Policy enforcement point intercepts"]
  PEP --> CTX["Build security context"]
  CTX --> PIP["Policy information point supplies attributes"]
  PIP --> PDP["Policy decision point evaluates policy"]
  PAP["Policy administration point manages rules"] --> PDP
  PDP -->|"permit or deny"| PEP
  PEP -->|"allow"| RES["Resource responds"]
  PEP -->|"deny"| DEN["Deny response and log"]
  PEP -->|"decision event"| LOG["Audit system"]
```

The diagram shows that the PEP is on the request path and the PDP may be a separate service. The PIP supplies attributes from directories and other sources. The PAP is the management interface. The audit system records decisions. [[06-Policy-Architecture-PDP-PEP]] covers the architecture in more detail.

### 4.1 RBAC Decision Logic

In RBAC, the PDP asks whether the subject holds a role with the required permission. A hierarchical model also considers inherited roles. Constraints can deny a request even when a role permits it, for example when two roles would violate separation of duties. [[05-Constraints-and-Separation-of-Duties]] explains the rules. [[26-Separation-of-Duties-and-Least-Privilege]] explains the governance goal.

RBAC decisions are stable and easy to cache, because role membership changes slowly. A system can cache a user's effective permissions and refresh on role change. The risk is stale cache after a revocation, so a revocation path must invalidate caches quickly.

### 4.2 ABAC Decision Logic

In ABAC, the PDP evaluates rules against a set of attributes. Rules may permit or deny, and combining algorithms resolve conflicts. [[19-Policy-Combining-Algorithms]] explains deny-overrides and permit-overrides. [[20-Deny-Overrides-and-Permit-Overrides]] compares them. A common design is deny-overrides with a default deny, so an explicit denial always wins. [[21-Default-Deny]] explains the principle.

```mermaid
sequenceDiagram
  participant S as Subject
  participant PEP as Enforcement point
  participant PIP as Information point
  participant PDP as Decision point
  S->>PEP: "Read object"
  PEP->>PIP: "Request subject and object attributes"
  PIP-->>PEP: "Attributes"
  PEP->>PDP: "Request decision with context"
  PDP->>PDP: "Evaluate rules and combining algorithm"
  PDP-->>PEP: "Permit"
  PEP->>S: "Object content"
  Note over PEP,PDP: "Decision is logged with context"
```

The sequence shows that attributes cross a boundary. They must be trustworthy, because a user who can supply their own department attribute can grant themselves access. [[18-Attribute-Sources]] discusses authoritative sources.

## 5. Security Analysis

### 5.1 Assets

The assets are the policy rules, the role assignments, the attribute values, the decision logs, and the enforcement points. An attacker who changes a role assignment gains access without changing any code. An attacker who supplies a false attribute can defeat an ABAC rule. An attacker who bypasses the PEP bypasses authorization entirely.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| IDOR or BOLA | Object access | Ownership checks at the PEP |
| BFLA | Function access | Function-level authorization |
| Mass assignment | Object attributes | Allow-listed fields |
| Role explosion | RBAC roles | Role engineering and reviews |
| Attribute spoofing | ABAC inputs | Trusted attribute sources |
| Stale cache | Revoked access | Fast invalidation |
| Broken tenant isolation | Cross-tenant data | Tenant-aware checks |

[[17-Broken-Access-Control]], [[18-IDOR-and-BOLA]], and [[19-Broken-Function-Level-Authorization]] explain the vulnerability family. OWASP ranks broken access control as a top web risk. [[19-IAM-and-OWASP-Broken-Access-Control]] connects it to IAM.

### 5.3 STRIDE View

Spoofing appears when a subject claims a role or attribute it does not hold. Tampering targets policies and attribute stores. Repudiation requires decision logs that record subject, object, action, context, and outcome. Information disclosure appears when attributes leak in responses. Denial of service can target a central PDP. Elevation of privilege is the core risk, both horizontal between peers and vertical to higher privilege. [[20-Horizontal-and-Vertical-Escalation]] explains the two directions.

### 5.4 Residual Risk and Trust Boundaries

Authorization depends on trusted inputs. If authentication is weak, the subject identity is wrong and every decision is wrong. If attributes come from an untrusted source, ABAC is unreliable. If the PEP is missing on an endpoint, that endpoint is unprotected. [[29-Deny-by-Default]] recommends failing closed when context is missing.

```mermaid
flowchart LR
  SUBJ["Subject is untrusted"] -->|"request"| PEP["Enforcement boundary"]
  ATTR["Attribute sources are trusted only if authoritative"] -->|"attributes"| PDP["Decision boundary"]
  POL["Policy store is trusted and versioned"] -->|"rules"| PDP
  PEP -->|"decision request"| PDP
  PDP -->|"result"| PEP
  PEP -->|"logged decision"| LOG["Audit store"]
```

The diagram shows that the enforcement boundary must be on every request path. A single unguarded endpoint defeats the model.

## 6. Practical Implementation

### 6.1 Purpose

The example evaluates a simple hybrid policy in Python. It uses synthetic users and resources and no external packages. It demonstrates role checks plus an attribute condition.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later. Values are synthetic and defined in code for clarity; a production system loads them from authoritative stores.

### 6.3 Code

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Subject:
    user_id: str
    roles: frozenset[str]
    department: str

@dataclass(frozen=True)
class Resource:
    resource_id: str
    owner_id: str
    sensitivity: str

def decide(subject: Subject, resource: Resource, action: str) -> str:
    if subject.user_id == resource.owner_id and action == "read":
        return "permit"
    if "viewer" not in subject.roles:
        return "deny"
    if resource.sensitivity == "restricted" and subject.department != "lab":
        return "deny"
    if action not in {"read", "list"}:
        return "deny"
    return "permit"

alice = Subject("synthetic-alice", frozenset({"viewer"}), "lab")
secret = Resource("synthetic-resource-01", "synthetic-bob", "restricted")
print({"decision": decide(alice, secret, "read")})
```

### 6.4 Explanation

The function first allows owners to read their own resources, then applies role membership, then an attribute condition, then an action restriction. The order matters: an explicit deny for restricted resources overrides a general role permit. [[31-Authorization-Unit-Tests]] explains how to test such logic. [[31-Authorization-Audit-Logging]] covers logging decisions.

### 6.5 Execution and Expected Output

Run the script. Expected output is `{"decision": "deny"}` because the sensitivity is restricted and the department is lab, which this synthetic rule denies. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The function returns deny by default when no rule permits. Limitations are that policies are hard-coded, attributes are not fetched from an authoritative source, and no caching exists. A small test should assert that a non-owner without the viewer role is denied, that a viewer reading a normal resource is permitted, and that a viewer writing any resource is denied.

### 6.7 Role Assignment Check

A second function can compute effective permissions from a role hierarchy. It should use a visited set to avoid cycles. Hierarchical RBAC is covered in [[07-Hierarchical-RBAC]]. A test should assert that a role inherits its parent's permissions and that a cycle does not cause infinite recursion.

## 7. Advanced Topics

### 7.1 Role Engineering

Good roles reflect job functions, not individual exceptions. Role engineering analyzes permissions, groups them, and names roles that are meaningful to reviewers. [[09-Role-Engineering]] explains the method. [[10-Role-Mining-and-Explosion]] discusses automated discovery. A role that exists for one user is usually a sign that an ABAC condition is needed instead.

### 7.2 XACML Architecture

XACML defines a policy language and a reference architecture with PDP, PEP, PIP, and PAP components. [[16-XACML-Concepts]] explains the standard. [[15-Policy-Rule-and-Condition]] describes rules and conditions. Combining algorithms resolve multiple applicable rules. [[19-Policy-Combining-Algorithms]] explains them. XACML is powerful but complex, so many teams implement a simpler policy engine with the same architectural roles.

### 7.3 Distributed Authorization

A central PDP gives consistent decisions but adds latency and a dependency. Distributed decisions are faster but can drift. [[09-Centralized-vs-Distributed-Authorization]] compares them. A common compromise is to push decisions close to resources while keeping policies centrally managed and versioned.

### 7.4 Failure Modes and Audit

Authorization failures include missing PEPs, stale caches, wrong attributes, and conflicting policies. Each decision should be logged with the policy version that produced it. [[31-Authorization-Audit-Logging]] covers the model. Without a policy version, an auditor cannot explain why a decision was made months ago. [[30-Authorization-Testing]] covers testing.

### 7.5 Scale Considerations

At large scale, policy evaluation must be fast. ABAC rules should be ordered so common denials happen early. Attribute fetches should be cached with short lifetimes. Role assignments change slowly, so RBAC decisions can be cached more aggressively. [[08-Policy-Engines]] discusses engines. The PDP should expose metrics on decision latency and deny rate.

### 7.6 Governance and Review

Roles and policies are entitlements and must be reviewed. [[27-Entitlement-Management]] explains governance. [[25-Access-Review-and-Certification]] covers certification. Reviewers need human-readable explanations of what a role permits and what a policy decides. A policy that nobody can explain is a governance failure even if the code is correct.

### 7.7 Relationship to OAuth Scopes

OAuth scopes describe what a token may do at an API. They are a coarse form of authorization metadata, not a full model. [[09-Authorization-and-OAuth-Scopes]] explains how scopes relate to RBAC and ABAC. A resource server may map a scope to a role or use it as one attribute in an ABAC decision. The key is that token issuance and token enforcement must agree.

## 8. How Authorization, RBAC, and ABAC Depend on Each Other

Authorization is the decision. RBAC and ABAC are ways of structuring that decision. A system needs an authorization mechanism; it chooses a model to implement it. RBAC answers by role membership. ABAC answers by attributes and rules. Hybrid systems use both.

The models depend on the architecture components. Without a PEP on every path, neither model is enforced. Without a trusted PIP, ABAC inputs are unreliable. Without a PAP and versioning, policies drift. IAM governs the whole set. [[08-Authorization-and-RBAC-ABAC]] returns to the same relationship from the integration side.

> [!important]+ Design rule
>
> Place enforcement at every resource boundary, default to deny, keep attribute sources authoritative, and version every policy so decisions can be explained later.

## 9. Common Mistakes and Misconceptions

- Treating a successful login as authorization.
- Trusting client-supplied attributes in an ABAC decision.
- Creating a role for every exception, which causes role explosion.
- Forgetting a PEP on an administrative endpoint.
- Allowing by default when context is missing.
- Logging only the decision, not the policy version and inputs.

## 10. Summary

Authorization decides what authenticated subjects may do. RBAC structures the decision by role; ABAC structures it by attributes and rules. Both use a PDP and PEP architecture. Hybrids are common. Enforcement on every path, deny by default, trusted attributes, and policy versioning are the essential controls.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Policy Scenario

A synthetic analyst holds the viewer role and belongs to the finance department. A resource is marked restricted and has a different owner. The analyst requests a write. The PEP builds context, the PIP supplies the role and department, and the PDP evaluates the rules. The write is denied because the action is not permitted for viewers and the resource is restricted. A second request to read a normal resource is permitted. A third request by the owner to read their own resource is permitted regardless of role. Each decision is logged with the policy version.

### 11.2 Review Questions

1. What is the difference between a model and an architecture component?
2. When is RBAC preferable to ABAC?
3. What problem does a hybrid solve?
4. Why must attributes come from authoritative sources?
5. What does deny by default mean when context is missing?
6. Why should a decision log include the policy version?

### 11.3 Risk and Governance

Authorization risk is centralized in the policy and the enforcement points. A single unguarded endpoint can expose everything. [[17-Broken-Access-Control]] explains the vulnerability class. Governance must keep role assignments and policies under review. [[26-Separation-of-Duties-and-Least-Privilege]] connects the model to the goal. [[24-Identity-Governance-and-Administration]] explains the oversight function.

### 11.4 Detailed Evaluation Order

A robust PDP applies explicit denies first, then explicit permits, then a default deny. This ordering prevents a broad permit from overriding a narrow deny. [[20-Deny-Overrides-and-Permit-Overrides]] explains the algorithms. Attribute fetches should be performed only for rules that need them, which improves performance and reduces exposure. A decision trace that records which rule fired is valuable for review and should be stored without sensitive attribute values.

### 11.5 Relationship to Zero Trust

Zero Trust requires authorization at every access, not only at login. [[35-Zero-Trust-Identity-Principles]] explains the principle. ABAC is a natural fit because it can include environment attributes such as device posture. [[36-Continuous-and-Context-Aware-Access]] extends evaluation during a session. RBAC remains useful as a stable baseline, with ABAC adding context. This layered use is the practical bridge between the models and the discipline.

## 12. Deeper Theory and Practice

### 12.1 Formal RBAC Relationships

The NIST RBAC model defines a small set of relations that make the model precise. Users are assigned to roles, roles are authorized for permissions, and permissions are approvals of operations on objects. Role hierarchy adds a partial order: a senior role inherits the permissions of a junior role. Constraints restrict assignments, for example by preventing a user from holding two roles that conflict. [[06-Core-RBAC-Model]] and [[08-Constrained-RBAC]] explain the structure.

Thinking in relations helps when reviewing a system. Instead of asking "can Alice read this file", ask "which role is Alice assigned, which permissions does that role hold, and does any constraint deny the operation". This decomposition makes reviews repeatable and allows automation. [[26-Role-Permission-Mapping]] describes the mapping in a database. A reviewer can then sample assignments rather than guessing from application behavior.

Role hierarchy must be acyclic. A cycle in the inheritance graph makes effective permissions ambiguous and can cause evaluation loops. A small validation step on every policy change prevents this. [[07-Hierarchical-RBAC]] covers the hierarchy rules. [[41-GPO-Inheritance-and-Filtering]] discusses a similar inheritance concept in a different domain, illustrating how the pattern recurs.

### 12.2 Formal ABAC Structure

ABAC evaluates a predicate over a set of attributes. A rule can be read as: if the subject has attribute value X, the object has value Y, the action is Z, and the environment meets condition W, then the decision is permit or deny. Multiple rules may apply, so a combining algorithm produces one decision. [[15-Policy-Rule-and-Condition]] explains rules and conditions. [[19-Policy-Combining-Algorithms]] explains the algorithms.

The expressive power of ABAC comes with a cost: the decision depends on data that changes. A user's department can change, a resource can be reclassified, and time always moves. A system that caches decisions without a clear invalidation policy will make wrong decisions. [[18-Attribute-Sources]] explains how to identify authoritative sources. The rule of thumb is to cache attributes, not decisions, except for short windows.

### 12.3 Policy Languages and Their Tradeoffs

XACML provides a standard policy language with a rich rule and combining model. [[16-XACML-Concepts]] explains it. Many teams prefer a simpler domain-specific language because it is easier to read and test. The tradeoff is interoperability: XACML policies can move between products, while a custom language ties the organization to one engine. [[08-Policy-Engines]] compares engines. Regardless of language, policies should be version-controlled, reviewed, and tested like code. [[27-ABAC-Policy-Examples]] gives examples.

A useful practice is to write negative tests first: cases that must be denied. Positive tests tend to confirm what the policy already allows, while negative tests find missing restrictions. [[31-Authorization-Unit-Tests]] covers the test approach. [[30-Authorization-Testing]] describes broader testing.

### 12.4 Enforcement Placement

The PEP must intercept every path to the resource. Common placements include a reverse proxy, an application middleware layer, and a data access layer. A proxy is easy to deploy but cannot see application-level objects. Middleware sees requests and can check function-level permission. A data layer can enforce row and object ownership. The strongest design uses more than one layer, because each covers different bypass paths. [[25-Permission-Middleware]] and [[26-Resource-Ownership-Checks]] explain the application patterns. [[27-Tenant-Aware-Authorization]] covers tenant boundaries.

A recurring failure is an administrative or batch path that bypasses the normal PEP. These paths are often added later and are not included in the authorization model. A review should enumerate every entry point, including command-line tools, scheduled jobs, and internal APIs. [[30-Authorization-Testing]] suggests methods for finding such gaps.

### 12.5 Decision Logs as Evidence

A decision log is not the same as an access log. An access log says a request happened; a decision log says why it was allowed or denied. It should include the subject identifier, object identifier, action, relevant attributes, policy version, and decision. Sensitive attribute values should be hashed or omitted. [[31-Authorization-Audit-Logging]] covers the design. [[29-Identity-Audit-Trails]] places it in the broader audit system.

Decision logs support three use cases: incident investigation, access review, and policy debugging. For investigation they show whether a specific action should have been allowed. For review they show how entitlements are used in practice. For debugging they explain a surprising denial. A log that records only a boolean outcome supports none of these well.

### 12.6 Choosing a Model

Choose RBAC when access maps to stable job functions, when reviewers need simple answers, and when the resource set is well defined. Choose ABAC when access depends on context, when fine-grained variation is common, or when resource attributes are already maintained. Choose a hybrid when a stable baseline needs contextual exceptions. [[24-Use-Case-and-Complexity-Comparison]] gives a structured comparison. [[22-RBAC-vs-ABAC]] gives another perspective.

The decision should be documented with the reasons, because future teams will inherit the model. A model chosen without a record becomes hard to change safely. [[24-Identity-Governance-and-Administration]] explains why documentation is part of governance rather than an optional extra.

### 12.7 Final Note on Least Privilege

Both models exist to express least privilege. RBAC does it by limiting role membership; ABAC does it by narrowing the conditions under which access is permitted. Neither model grants least privilege automatically. A role with excessive permissions or a policy with a broad permit produces over-privilege just as surely as direct permissions would. [[26-Separation-of-Duties-and-Least-Privilege]] explains the governance goal, and [[29-Deny-by-Default]] explains the engineering rule that supports it. A periodic check should compare granted permissions with observed use, because unused permissions are the clearest signal that a role or policy is broader than necessary. [[22-Reconciliation-and-Orphaned-Accounts]] describes a similar reconciliation method for accounts, and the same idea applies to entitlements.

The result of that check is not just a cleanup list. It is evidence that the authorization model is being maintained rather than merely deployed. A reviewer who can see that a role's permissions were used in the last quarter can make a confident decision about renewal. A reviewer without that evidence can only guess.

## 13. Self-Check Questions and Answers

1. What is the difference between a model and an architecture component? A model structures decisions; an architecture component such as a PDP or PEP is where decisions are made and enforced. [[22-Protocols-Architectures-Products-and-Disciplines]]
2. When is RBAC preferable? When access maps to stable job functions and reviewers need simple answers. [[22-RBAC-vs-ABAC]]
3. When is ABAC preferable? When access depends on context such as time, device, or resource attributes. [[13-Attribute-Based-Access-Control]]
4. What problem does a hybrid solve? It keeps a stable baseline from RBAC while allowing narrow contextual exceptions from ABAC. [[23-Hybrid-RBAC-ABAC]]
5. Why must attributes come from authoritative sources? A user who can supply their own department attribute can grant themselves access. [[18-Attribute-Sources]]
6. What does deny by default mean when context is missing? The request is denied rather than allowed, so a missing signal fails closed. [[29-Deny-by-Default]]
7. What should a decision log include? Subject, object, action, decision, relevant context, and the policy version that produced the decision. [[31-Authorization-Audit-Logging]]
8. Why can role explosion occur? When every small variation becomes a new role instead of an attribute condition. [[10-Role-Mining-and-Explosion]]
9. Why must a PEP exist on every path? An unguarded administrative or batch endpoint bypasses the entire model. [[25-Permission-Middleware]]
10. How do combining algorithms resolve rules? They define what happens when multiple rules apply, for example deny-overrides. [[19-Policy-Combining-Algorithms]]
11. How do scopes relate to authorization models? A scope is one input, which can be mapped to a role or treated as an attribute. [[09-Authorization-and-OAuth-Scopes]]
12. Why is least privilege not automatic? A role with excessive permissions or a broad permit rule produces over-privilege just as direct rights would. [[26-Separation-of-Duties-and-Least-Privilege]]
13. What does XACML provide? A standard policy language and reference architecture with PDP, PEP, PIP, and PAP components. [[16-XACML-Concepts]]

## References

- [NIST RBAC Standard](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Accessed 2026-11-27.
- [OASIS XACML 3.0](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Top 10 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
