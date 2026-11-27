---
title: Protocols Architectures Products Models and Disciplines
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - concepts
  - master-notes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-207 Zero Trust Architecture
  - NIST RBAC Standard
  - RFC 6749
  - OpenID Connect Core 1.0
---

# Protocols, Architectures, Products, Models, and Disciplines

> [!info]+ Key idea
>
> Identity engineering uses five kinds of things. A protocol defines messages on the wire. An architecture defines components and their responsibilities. A product is a vendor implementation. A model is an abstract rule system for decisions. A discipline is a body of practice with goals, processes, and evidence. Confusing them causes bad designs and bad purchases.

> [!warning]+ Authorized practice
>
> Use synthetic examples only. This note does not endorse any vendor and does not claim that any product satisfies a standard. It is a thinking tool, not a procurement guide.

## 1. Introduction

Learners often mix categories when discussing identity. They say that OAuth is an authentication protocol, that Active Directory is a protocol, that Zero Trust is a product, or that RBAC is a tool. Each statement mixes different kinds of things. The result is a design that cannot be reasoned about: it is unclear what must be implemented, what can be bought, and what must be governed.

This note defines the five categories and places the topics of this module into them. [[20-Master-IAM-Architecture]] uses the categories implicitly; this note makes them explicit. [[01-OAuth-2.0-Fundamentals]] through [[19-IAM-and-OWASP-Broken-Access-Control]] cover the topics in depth. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to this note from the integration index.

The distinction is practical. A protocol can be implemented correctly or incorrectly. An architecture can be coherent or incoherent. A product can fit an architecture or not. A model can express a decision or not. A discipline can be operated or merely documented. Each has its own validation method. [[30-Authorization-Testing]] covers testing, [[24-Identity-Governance-and-Administration]] covers governance, and [[29-Identity-Audit-Trails]] covers evidence.

## 2. Five Definitions

A protocol is a standardized set of rules for communication between systems. It defines messages, endpoints, parameters, and processing steps. OAuth 2.0 is defined in RFC 6749, OIDC in OpenID Connect Core 1.0, SAML 2.0 by OASIS, Kerberos in RFC 4120, and LDAP in RFC 4511. [[04-OAuth-and-OIDC]], [[07-SAML-and-SSO]], [[10-AD-and-Kerberos]], and [[11-AD-and-LDAP]] cover these protocols. [[22-Protocols-Architectures-Products-and-Disciplines]] returns here.

An architecture is a description of components, their responsibilities, and the boundaries between them. [[09-Enterprise-IAM-Architecture]] describes the enterprise architecture, and [[20-Master-IAM-Architecture]] presents the master architecture. NIST SP 800-207 defines Zero Trust Architecture as a set of principles for planning infrastructure and workflows. [[35-Zero-Trust-Identity-Principles]] explains the identity side. [[13-PDP-PEP-PIP-PAP]] is an architecture pattern for authorization.

A product is a specific implementation sold or distributed by a vendor. Active Directory is a directory product from Microsoft. An identity provider, a vault, a gateway, and a policy engine are product categories. [[02-AD-Domain-Services]], [[08-Credential-Vault-Architecture]], [[12-Privileged-Access-Gateway]], and [[08-Policy-Engines]] describe categories. Products can be replaced; protocols and architectures should be chosen more carefully.

A model is an abstract system of rules for making decisions. RBAC, ABAC, DAC, MAC, ReBAC, and capability-based security are models. [[12-Role-Based-Access-Control]], [[13-Attribute-Based-Access-Control]], [[10-Discretionary-Access-Control]], [[11-Mandatory-Access-Control]], [[14-Rule-Based-and-ReBAC]], [[15-Capability-Based-Security]], and [[16-Access-Control-Model-Comparison]] cover them. A NIST standard defines the RBAC model. [[08-Authorization-and-RBAC-ABAC]] connects models to authorization.

A discipline is a body of practice with goals, processes, roles, and evidence. IAM is a discipline. PAM is a discipline. Governance, risk management, and audit are disciplines. [[24-Identity-Governance-and-Administration]], [[01-Privileged-Account-Fundamentals]], and [[16-Audit-and-Monitoring-Systems]] cover them. A discipline can be performed with many different products. [[17-IAM-and-ISO-27001]] and [[18-IAM-and-CIS-Controls]] place disciplines in frameworks.

> [!note+] One-line test
>
> If it defines messages, it is a protocol. If it defines components and boundaries, it is an architecture. If you can buy or deploy it, it is a product. If it defines how a decision is derived, it is a model. If it defines goals, processes, and evidence, it is a discipline.

### 2.1 Comparison Table

| Category | Question it answers | Example in this module | Validation method |
|---|---|---|---|
| Protocol | How do systems exchange data? | OAuth 2.0, SAML, Kerberos | Interoperability and conformance tests |
| Architecture | What components exist and where are boundaries? | Master IAM Architecture | Design review and threat model |
| Product | Which implementation do we deploy? | Active Directory, a vault | Fit and operational testing |
| Model | How is a decision derived? | RBAC, ABAC | Unit tests and policy review |
| Discipline | How do we govern and evidence it? | IAM, PAM, governance | Audit and review |

[[31-Authorization-Unit-Tests]] covers model tests. [[30-Authorization-Testing]] covers broader testing. [[24-Identity-Governance-and-Administration]] covers governance. [[29-Identity-Audit-Trails]] covers evidence. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the list.

## 3. Protocols in This Module

Protocols are standardized and testable. The module covers these:

- OAuth 2.0, an authorization framework defined in RFC 6749. [[01-OAuth-2.0-Fundamentals]]
- OpenID Connect, an identity layer on OAuth. [[01-OpenID-Connect-Fundamentals]]
- SAML 2.0, an OASIS standard for assertions. [[01-SAML-Fundamentals]]
- Kerberos, defined in RFC 4120. [[24-Kerberos-Fundamentals]]
- LDAP, defined in RFC 4511. [[17-LDAP-Fundamentals]]
- WebAuthn, a W3C Recommendation. Level 3 is dated 25 August 2026 and supersedes Level 2 from 2021. [[24-WebAuthn-Architecture]]
- TOTP, defined in RFC 6238. [[07-TOTP]]
- XACML, an OASIS policy language architecture. [[16-XACML-Concepts]]

OAuth and OIDC are related but distinct. [[03-Authentication-and-OAuth]] explains that OAuth is not an authentication protocol, and [[04-OAuth-and-OIDC]] explains what OIDC adds. RFC 9700 is the current OAuth Security Best Current Practice published in January 2025. [[30-RFC-9700-OAuth-Security-BCP]] covers it. [[07-SAML-and-SSO]], [[06-OIDC-and-SSO]], and [[05-OAuth-and-SSO]] show each protocol's role in SSO.

A protocol does not define governance. [[17-Authentication-Context]] explains context values, but an organization decides which context to require. [[16-IAM-and-NIST-Digital-Identity]] provides assurance levels. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the distinction.

### 3.1 Protocol Limitations

Every protocol covers a bounded problem. OAuth delegates API access but does not define login. [[09-Authorization-and-OAuth-Scopes]] explains the scope semantics. SAML carries assertions but does not authenticate users itself. [[37-SAML-Assertion-Validation-Steps]] covers validation. Kerberos authenticates principals inside a realm but does not define application authorization. [[10-AD-and-Kerberos]] explains the AD context. LDAP reads and modifies directory objects but does not define a directory's schema or replication. [[11-AD-and-LDAP]] explains the product context. [[20-Master-IAM-Architecture]] shows how protocols combine into a system.

A common error is to expect one protocol to solve the whole problem. [[01-SSO-Fundamentals]] explains that SSO is an architecture, not a protocol. [[17-SSO-Protocol-Comparison]] compares options. [[35-Shared-Identity-Authentication]] discusses shared identity. [[11-Identity-Broker]] shows how a broker bridges protocols. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories.

## 4. Architectures in This Module

An architecture assigns responsibilities. The module uses several architectural patterns:

- The enterprise IAM architecture. [[09-Enterprise-IAM-Architecture]]
- The IdP and service provider architecture. [[10-Identity-Providers-and-Service-Providers]], [[02-Identity-and-Service-Provider]]
- The directory and identity store architecture. [[11-Directory-Services-and-Identity-Stores]]
- The PDP and PEP architecture. [[13-PDP-PEP-PIP-PAP]], [[06-Policy-Architecture-PDP-PEP]]
- The OAuth architecture. [[01-OAuth-2.0-Fundamentals]], [[09-Authorization-Server-Metadata]]
- The OIDC architecture. [[13-OIDC-Architecture-Diagram]]
- The SAML architecture. [[07-SAML-Architecture]]
- The SSO architecture. [[01-SSO-Fundamentals]], [[03-Central-Authentication]]
- The AD forest and domain architecture. [[03-Domain-Tree-and-Forest]], [[09-Forest-Architecture]]
- The PAM architecture. [[08-Credential-Vault-Architecture]], [[12-Privileged-Access-Gateway]]
- The Zero Trust architecture. [[35-Zero-Trust-Identity-Principles]], [[15-PAM-and-Zero-Trust]]
- The master IAM architecture. [[20-Master-IAM-Architecture]]

NIST SP 800-207 defines Zero Trust Architecture. [[15-PAM-and-Zero-Trust]] applies it to privileged access. [[36-Continuous-and-Context-Aware-Access]] covers continuous evaluation. [[09-Centralized-vs-Distributed-Authorization]] compares placement options. [[11-Identity-Broker]] describes a broker architecture. [[20-Master-IAM-Architecture]] integrates all of them. [[21-End-to-End-Identity-Flow]] adds the time dimension.

### 4.1 Architecture Is Not a Product

An architecture can be implemented by many products. [[10-Identity-Providers-and-Service-Providers]] describes a role, not a vendor. [[08-Credential-Vault-Architecture]] describes a vault pattern, not a specific product. [[12-Privileged-Access-Gateway]] describes a gateway role. [[08-Policy-Engines]] compares engines. [[11-Directory-Services-and-Identity-Stores]] describes stores. [[02-AD-Domain-Services]] is a product that fits one of those roles. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the distinction.

A product choice should follow an architecture decision. [[20-Master-IAM-Architecture]] shows the target. [[24-Identity-Governance-and-Administration]] explains governance. [[17-IAM-and-ISO-27001]] and [[18-IAM-and-CIS-Controls]] place control decisions in frameworks. [[16-IAM-and-NIST-Digital-Identity]] provides assurance language. [[15-PAM-and-Zero-Trust]] provides the modern architectural principle. [[21-End-to-End-Identity-Flow]] shows how components act in sequence.

## 5. Products in This Module

Products implement protocols and architectures. The module discusses these product categories:

- Directory services, including Active Directory. [[02-AD-Domain-Services]], [[11-Directory-Services-and-Identity-Stores]]
- Identity providers. [[10-Identity-Providers-and-Service-Providers]], [[06-Centralized-IdP]]
- Authorization servers. [[01-OAuth-2.0-Fundamentals]], [[09-Authorization-Server-Metadata]]
- Credential vaults. [[08-Credential-Vault-Architecture]], [[15-Secrets-Management-and-PIG]]
- Privileged access gateways and session managers. [[12-Privileged-Access-Gateway]], [[10-Session-Manager]]
- Policy engines. [[08-Policy-Engines]]
- Identity brokers. [[11-Identity-Broker]]
- Authentication and MFA systems. [[01-Authentication-Fundamentals]], [[29-MFA-Middleware]]

Products are replaceable. [[17-SSO-Protocol-Comparison]] compares protocol choices, and [[24-Use-Case-and-Complexity-Comparison]] compares model choices. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category question. A product should be evaluated against the architecture and the discipline, not against the protocol alone. [[24-Identity-Governance-and-Administration]] covers governance. [[29-Identity-Audit-Trails]] covers evidence. [[30-Authorization-Testing]] covers validation. [[20-Master-IAM-Architecture]] shows the target. [[21-End-to-End-Identity-Flow]] shows the sequence.

### 5.1 Product Claims and Standards

A vendor may claim support for a protocol or standard. Support means the product implements the required messages and behavior. It does not mean the product is configured securely or that the organization operates it well. [[30-RFC-9700-OAuth-Security-BCP]] covers current OAuth guidance. [[27-ID-Token-Validation-Steps]] covers validation that the application must still perform. [[37-SAML-Assertion-Validation-Steps]] covers SAML validation. [[39-Access-Token-Validation]] covers token validation. [[19-IAM-and-OWASP-Broken-Access-Control]] covers application failures. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the distinction between a product and an operating discipline.

## 6. Models in This Module

Models define how decisions are derived. The module covers these:

- Discretionary access control. [[10-Discretionary-Access-Control]]
- Mandatory access control. [[11-Mandatory-Access-Control]]
- Role-based access control. [[12-Role-Based-Access-Control]], [[01-RBAC-Fundamentals]]
- Attribute-based access control. [[13-Attribute-Based-Access-Control]], [[12-ABAC-Fundamentals]]
- Rule-based and relationship-based access control. [[14-Rule-Based-and-ReBAC]]
- Capability-based security. [[15-Capability-Based-Security]]
- Hybrid RBAC and ABAC. [[23-Hybrid-RBAC-ABAC]]
- XACML concepts. [[16-XACML-Concepts]]

[[16-Access-Control-Model-Comparison]] and [[24-Use-Case-and-Complexity-Comparison]] compare them. [[22-RBAC-vs-ABAC]] focuses on the two most common models. [[08-Authorization-and-RBAC-ABAC]] connects models to authorization. [[09-Authorization-and-OAuth-Scopes]] explains that a scope is a label, not a model. [[13-AD-and-RBAC]] shows how a product can implement RBAC. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category.

### 6.1 Model Versus Mechanism

A model is abstract. A mechanism is a concrete way to apply it. [[06-Core-RBAC-Model]] describes the abstract RBAC relations. [[07-Hierarchical-RBAC]] and [[08-Constrained-RBAC]] add structure. [[26-Role-Permission-Mapping]] shows a database mapping. [[02-User-Role-Permission]] shows another view. [[30-Python-Policy-Evaluator]] shows a concrete evaluator. [[27-ABAC-Policy-Examples]] shows policy examples. [[25-Permission-Middleware]] shows enforcement. [[08-Policy-Engines]] compares engines. [[13-PDP-PEP-PIP-PAP]] shows the architecture that hosts the mechanism. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why model, mechanism, architecture, and product are different things. [[20-Master-IAM-Architecture]] shows the integrated system.

## 7. Disciplines in This Module

Disciplines define goals, processes, roles, and evidence. The module covers these:

- Identity and Access Management. [[09-Enterprise-IAM-Architecture]], [[24-Identity-Governance-and-Administration]]
- Privileged Access Management. [[01-Privileged-Account-Fundamentals]]
- Identity governance. [[24-Identity-Governance-and-Administration]], [[27-Entitlement-Management]]
- Audit and monitoring. [[16-Audit-and-Monitoring-Systems]], [[29-Identity-Audit-Trails]]
- Zero Trust as an architectural discipline. [[35-Zero-Trust-Identity-Principles]], [[15-PAM-and-Zero-Trust]]
- Frameworks that govern practice. [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], [[18-IAM-and-CIS-Controls]], [[19-IAM-and-OWASP-Broken-Access-Control]]

A discipline produces evidence. [[29-Identity-Audit-Trails]] covers identity trails. [[31-Authorization-Audit-Logging]] covers decisions. [[41-Administrative-Session-Logging]] covers privileged sessions. [[36-SSO-Audit-Logging]] covers federation. [[25-Access-Review-and-Certification]] covers certification. [[24-Identity-Governance-and-Administration]] covers oversight. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the distinction.

### 7.1 Discipline Versus Framework

A discipline is a body of practice. A framework is a structured set of requirements or controls that guides a discipline. [[17-IAM-and-ISO-27001]] covers a management system standard. [[18-IAM-and-CIS-Controls]] covers a prioritized control set. [[16-IAM-and-NIST-Digital-Identity]] covers identity guidelines. [[19-IAM-and-OWASP-Broken-Access-Control]] covers an application risk catalog. [[15-PAM-and-Zero-Trust]] covers an architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why these are different kinds of things. [[20-Master-IAM-Architecture]] shows the system they govern. [[21-End-to-End-Identity-Flow]] shows the lifecycle they govern.

## 8. Applying the Categories

The following diagram shows how the five categories relate.

```mermaid
flowchart TD
  D["Discipline sets goals and processes"] --> A["Architecture assigns components"]
  D --> M["Model defines decisions"]
  A --> P["Product implements components"]
  A --> PR["Protocol carries data between components"]
  M --> P
  PR --> E["Evidence and validation"]
  P --> E
  M --> E
  D --> E
  E -->|"review findings"| D
```

The diagram shows a cycle. A discipline sets goals, an architecture assigns components, a model defines decisions, products implement components, and protocols carry data. Evidence validates the result and feeds review. [[24-Identity-Governance-and-Administration]] explains governance, and [[29-Identity-Audit-Trails]] covers evidence. [[20-Master-IAM-Architecture]] shows the components. [[21-End-to-End-Identity-Flow]] shows the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories.

### 8.1 Worked Example: SSO

Consider SSO. [[01-SSO-Fundamentals]] explains that SSO is an architecture: one login seeds many sessions. SAML and OIDC are protocols that carry identity between an IdP and applications. [[07-SAML-and-SSO]] and [[06-OIDC-and-SSO]] explain them. A vendor identity provider is a product. [[10-Identity-Providers-and-Service-Providers]] describes the role. RBAC is a model that applications use to decide what a session may do. [[12-Role-Based-Access-Control]] explains it. IAM is the discipline that governs the lifecycle and assurance. [[24-Identity-Governance-and-Administration]] explains it. [[17-SSO-Protocol-Comparison]] compares protocols. [[20-Master-IAM-Architecture]] shows the architecture. [[21-End-to-End-Identity-Flow]] shows the flow. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category question.

### 8.2 Worked Example: Privileged Access

Consider privileged access. PAM is a discipline. [[01-Privileged-Account-Fundamentals]] introduces it. A vault and a gateway are products. [[08-Credential-Vault-Architecture]] and [[12-Privileged-Access-Gateway]] describe them. Approval policy may use RBAC or ABAC models. [[08-Authorization-and-RBAC-ABAC]] explains models. MFA and WebAuthn are protocols and mechanisms. [[14-PAM-and-MFA]], [[24-WebAuthn-Architecture]] cover them. Kerberos is a protocol used by AD. [[10-AD-and-Kerberos]] covers it. Zero Trust is an architecture. [[15-PAM-and-Zero-Trust]] applies it. [[20-Master-IAM-Architecture]] shows the full system. [[21-End-to-End-Identity-Flow]] shows the flow. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories.

### 8.3 Worked Example: Access Review

Consider access review. Governance is a discipline. [[24-Identity-Governance-and-Administration]] explains it. Certification is a process within it. [[25-Access-Review-and-Certification]] covers it. RBAC is a model that defines what is being certified. [[12-Role-Based-Access-Control]] explains it. A directory is a product that holds the group membership. [[11-Directory-Services-and-Identity-Stores]] and [[13-AD-and-RBAC]] cover it. LDAP is a protocol used to query it. [[11-AD-and-LDAP]] covers it. Evidence is recorded in an audit system. [[29-Identity-Audit-Trails]] covers it. [[20-Master-IAM-Architecture]] shows the system. [[21-End-to-End-Identity-Flow]] shows the flow. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories.

## 9. Security Analysis of Category Confusion

### 9.1 Assets

The assets are design documents, product configurations, policies, and evidence. A confused design can lead to a wrong product choice or an unenforced policy. [[20-Master-IAM-Architecture]] shows the target design. [[24-Identity-Governance-and-Administration]] covers governance. [[29-Identity-Audit-Trails]] covers evidence. [[30-Excessive-Trust]] covers over-trust. [[26-Federation-Trust-Abuse]] covers trust abuse. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories.

### 9.2 Threats and Mitigations

| Confusion | Consequence | Mitigation |
|---|---|---|
| Protocol treated as discipline | No lifecycle or evidence | Assign governance ownership |
| Product treated as architecture | Gaps between components | Design before purchase |
| Model treated as mechanism | Policy never enforced | Place enforcement points |
| Architecture treated as proof | Unvalidated trust boundaries | Validate each boundary |
| Standard treated as conformance | Unimplemented requirements | Test and produce evidence |

[[19-IAM-and-OWASP-Broken-Access-Control]] covers missing enforcement. [[17-Broken-Access-Control]] covers the vulnerability class. [[25-Permission-Middleware]] covers placement. [[28-Issuer-and-Audience-Validation]] covers validation. [[30-Authorization-Testing]] covers tests. [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], and [[18-IAM-and-CIS-Controls]] cover standards. [[24-Identity-Governance-and-Administration]] covers governance. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the list.

### 9.3 STRIDE View

Category confusion is a design risk rather than a protocol flaw. Spoofing appears when a product's protocol support is mistaken for identity assurance. Tampering appears when policy is changed without governance. Repudiation appears when evidence is not produced. Information disclosure appears when a product's defaults expose data. Denial of service appears when an architectural dependency is not designed for availability. Elevation of privilege appears when a model is not enforced. [[24-Insecure-Default-Permissions]], [[29-Identity-Audit-Trails]], [[17-Broken-Access-Control]], and [[30-Excessive-Trust]] cover these. [[20-Master-IAM-Architecture]] shows the system. [[21-End-to-End-Identity-Flow]] shows the sequence.

### 9.4 Residual Risk

A clear categorisation does not guarantee a secure system. [[25-IdP-Compromise]] covers a trusted authority failure. [[32-Session-Hijacking-and-Token-Theft]] covers session theft. [[15-PAM-and-Zero-Trust]] covers privileged sessions. [[29-Identity-Audit-Trails]] covers evidence limits. [[24-Identity-Governance-and-Administration]] explains risk acceptance. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories. [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], and [[18-IAM-and-CIS-Controls]] place risk in frameworks.

## 10. Practical Implementation

### 10.1 Purpose

The example classifies synthetic IAM artifacts into the five categories. It uses no real data and no external packages.

### 10.2 Prerequisites and Dependencies

Use Python 3.11 or later. Values are synthetic.

### 10.3 Code

```python
from dataclasses import dataclass

CATEGORIES = {"protocol", "architecture", "product", "model", "discipline"}

@dataclass(frozen=True)
class Artifact:
    name: str
    category: str

def classify(artifacts: list[Artifact]) -> dict:
    grouped: dict[str, list[str]] = {c: [] for c in CATEGORIES}
    for artifact in artifacts:
        if artifact.category not in CATEGORIES:
            raise ValueError("unknown category")
        grouped[artifact.category].append(artifact.name)
    return grouped

items = [
    Artifact("OAuth 2.0", "protocol"),
    Artifact("Master IAM architecture", "architecture"),
    Artifact("Credential vault", "product"),
    Artifact("RBAC", "model"),
    Artifact("IAM governance", "discipline"),
]
print(classify(items))
```

### 10.4 Explanation

The function groups artifacts by category and fails on an unknown category. [[20-Master-IAM-Architecture]] is an architecture, [[08-Authorization-and-RBAC-ABAC]] discusses a model, and [[24-Identity-Governance-and-Administration]] covers a discipline. [[04-OAuth-and-OIDC]] covers a protocol, and [[08-Credential-Vault-Architecture]] covers a product. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories. [[31-Authorization-Unit-Tests]] covers testing.

### 10.5 Execution and Expected Output

Run the script. Expected output is a dictionary with five keys, each holding one synthetic artifact name. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 10.6 Security and Limitations

The function contains no secrets. Limitations are that classification is supplied by the caller and is not verified. A small test should assert that an unknown category raises an error. [[21-End-to-End-Identity-Flow]] shows the lifecycle. [[20-Master-IAM-Architecture]] shows the components. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories.

## 11. How the Categories Depend on Each Other

A discipline sets goals. An architecture arranges components to meet them. A model defines decisions within those components. Products implement the components. Protocols carry data between them. Evidence validates the whole and feeds review. [[20-Master-IAM-Architecture]] shows the map, [[21-End-to-End-Identity-Flow]] shows the sequence, and [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

The dependency runs in both directions. A protocol without an architecture is a message format with no system around it. An architecture without protocols has components that cannot communicate. A product without a model enforces nothing coherent. A model without a discipline drifts. A discipline without evidence cannot be assessed. [[24-Identity-Governance-and-Administration]], [[29-Identity-Audit-Trails]], [[13-PDP-PEP-PIP-PAP]], and [[04-OAuth-and-OIDC]] cover the pieces. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories.

> [!important]+ Design rule
>
> Choose the discipline and architecture first, then the model, then the protocols, then the products. Validate each layer with evidence before moving to the next.

## 12. Common Mistakes and Misconceptions

- Saying OAuth is an authentication protocol. It is an authorization framework.
- Saying Active Directory is a protocol. It is a product with a LDAP interface and Kerberos authentication.
- Saying Zero Trust is a product. It is an architecture.
- Saying RBAC is a tool. It is a model that a tool can implement.
- Treating a product's standard support as secure configuration.
- Buying products before defining the architecture.

## 13. Summary

Identity engineering uses protocols, architectures, products, models, and disciplines. Each has a distinct question, validation method, and failure mode. A secure system needs all five aligned. [[20-Master-IAM-Architecture]] shows the map. [[21-End-to-End-Identity-Flow]] shows the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories. [[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] cover the relationships in depth.

## 14. Worked Scenario and Operational Review

### 14.1 Synthetic Design Review

A synthetic team proposes to "buy OAuth to fix broken access control". The review classifies the proposal: OAuth is a protocol, broken access control is a vulnerability class, and the missing piece is enforcement in the application. [[04-OAuth-and-OIDC]] explains the protocol, [[19-IAM-and-OWASP-Broken-Access-Control]] explains the vulnerability, [[25-Permission-Middleware]] explains enforcement, and [[30-Authorization-Testing]] explains validation. The team revises the plan: define the authorization model, place enforcement points, use OAuth only for token transport, govern roles through IAM, and record decisions. [[20-Master-IAM-Architecture]] shows the architecture, [[21-End-to-End-Identity-Flow]] shows the flow, and [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 14.2 Review Questions

1. Define protocol, architecture, product, model, and discipline.
2. Which category does OAuth belong to? Which does OIDC belong to?
3. Which category does Active Directory belong to?
4. Which category does Zero Trust belong to?
5. Which category does RBAC belong to?
6. Why should governance be treated as a discipline rather than a product?

### 14.3 Detailed Category Map

Protocols: [[04-OAuth-and-OIDC]], [[07-SAML-and-SSO]], [[10-AD-and-Kerberos]], [[11-AD-and-LDAP]], [[02-Authentication-and-MFA]]. Architectures: [[09-Enterprise-IAM-Architecture]], [[13-PDP-PEP-PIP-PAP]], [[15-PAM-and-Zero-Trust]], [[20-Master-IAM-Architecture]], [[01-SSO-Fundamentals]]. Products: [[02-AD-Domain-Services]], [[08-Credential-Vault-Architecture]], [[12-Privileged-Access-Gateway]], [[08-Policy-Engines]], [[11-Identity-Broker]]. Models: [[12-Role-Based-Access-Control]], [[13-Attribute-Based-Access-Control]], [[16-Access-Control-Model-Comparison]], [[15-Capability-Based-Security]], [[08-Authorization-and-RBAC-ABAC]]. Disciplines: [[24-Identity-Governance-and-Administration]], [[01-Privileged-Account-Fundamentals]], [[16-Audit-and-Monitoring-Systems]], [[17-IAM-and-ISO-27001]], [[18-IAM-and-CIS-Controls]]. [[21-End-to-End-Identity-Flow]] shows the lifecycle, and [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category list.

### 14.4 Relationship to the Integration Notes

[[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] connect pairs of topics. [[20-Master-IAM-Architecture]] shows the components. [[21-End-to-End-Identity-Flow]] shows the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories. [[20-Master-IAM-Architecture]] returns to the map. A learner who can classify each topic understands what to design, what to buy, what to implement, and what to govern.

## 15. Detailed Category Theory

### 15.1 Protocol characteristics

A protocol is defined by a specification. It has named messages, defined fields, and processing rules. Implementations can be tested for interoperability. [[27-ID-Token-Validation-Steps]] and [[37-SAML-Assertion-Validation-Steps]] show the validation steps a correct implementation performs. [[30-RFC-9700-OAuth-Security-BCP]] gives the current best practice for OAuth. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] covers extensions. [[04-OAuth-and-OIDC]] and [[07-SAML-and-SSO]] explain what each protocol does and does not cover. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the definition. A protocol does not decide which assurance level an organization needs, which is a governance decision. [[16-IAM-and-NIST-Digital-Identity]] covers that decision.

### 15.2 Architecture characteristics

An architecture is a model of responsibilities and boundaries. It can be reviewed for gaps before any product is selected. [[20-Master-IAM-Architecture]] is the reference architecture for this module. [[13-PDP-PEP-PIP-PAP]] is a smaller pattern for authorization. [[15-PAM-and-Zero-Trust]] is a pattern for privileged access. [[09-Centralized-vs-Distributed-Authorization]] compares two placement choices. [[11-Identity-Broker]] describes a bridging pattern. [[21-End-to-End-Identity-Flow]] shows how architectural components act in time. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category. An architecture is validated by review and threat modeling, not by interoperability tests.

### 15.3 Product characteristics

A product is deployable. It has configuration, upgrades, and operational behavior. [[02-AD-Domain-Services]] is a directory product. [[08-Credential-Vault-Architecture]] and [[12-Privileged-Access-Gateway]] describe product categories. [[08-Policy-Engines]] compares engines. [[10-Identity-Providers-and-Service-Providers]] describes a role that many products can fill. [[11-Identity-Broker]] describes another. [[24-Session-Fixation-and-Hijacking]] and [[30-Excessive-Trust]] cover configuration risk. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category. A product is validated by fit to the architecture and by operational testing. [[30-Authorization-Testing]] covers validation methods. [[24-Identity-Governance-and-Administration]] covers governance.

### 15.4 Model characteristics

A model is a rule system. It can be expressed formally and tested independently of any product. [[06-Core-RBAC-Model]], [[07-Hierarchical-RBAC]], and [[08-Constrained-RBAC]] describe RBAC. [[12-ABAC-Fundamentals]], [[13-Subject-and-Object-Attributes]], and [[15-Policy-Rule-and-Condition]] describe ABAC. [[19-Policy-Combining-Algorithms]] resolves conflicts. [[16-Access-Control-Model-Comparison]] compares models. [[23-Hybrid-RBAC-ABAC]] explains hybrids. [[30-Python-Policy-Evaluator]] shows a concrete evaluator. [[31-Authorization-Unit-Tests]] covers tests. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category. A model is validated by tests that check both permits and denials. [[30-Authorization-Testing]] covers broader testing.

### 15.5 Discipline characteristics

A discipline is practised. It has goals, roles, processes, and evidence. [[24-Identity-Governance-and-Administration]] explains IAM governance. [[01-Privileged-Account-Fundamentals]] introduces PAM. [[16-Audit-and-Monitoring-Systems]] covers monitoring. [[29-Identity-Audit-Trails]] covers evidence. [[17-IAM-and-ISO-27001]] and [[18-IAM-and-CIS-Controls]] provide frameworks. [[16-IAM-and-NIST-Digital-Identity]] provides assurance. [[19-IAM-and-OWASP-Broken-Access-Control]] connects to application risk. [[15-PAM-and-Zero-Trust]] connects to architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the category. A discipline is validated by audit and review. [[25-Access-Review-and-Certification]] covers certification.

### 15.6 Why the Categories Matter

The categories matter because each has a different failure mode. A protocol can be misimplemented. An architecture can have a missing component. A product can be misconfigured. A model can be too weak. A discipline can produce no evidence. [[27-ID-Token-Validation-Steps]], [[20-Master-IAM-Architecture]], [[30-Excessive-Trust]], [[16-Access-Control-Model-Comparison]], and [[29-Identity-Audit-Trails]] cover the five failure modes. [[17-Broken-Access-Control]] shows what happens when enforcement is missing. [[19-IAM-and-OWASP-Broken-Access-Control]] connects enforcement to IAM. [[22-Protocols-Architectures-Products-and-Disciplines]] returns to the categories. A review should ask which layer failed before proposing a fix.

### 15.7 Final Integration View

The integration layer of this module consists of three master notes. [[20-Master-IAM-Architecture]] is the architecture map. [[21-End-to-End-Identity-Flow]] is the lifecycle sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] is the category guide. Together with the nineteen pairwise notes from [[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]], they connect every topic in the module. [[09-Enterprise-IAM-Architecture]] provides the earlier foundation, [[35-Zero-Trust-Identity-Principles]] provides the modern context, and [[17-Joiner-Mover-Leaver]] provides the lifecycle. A learner who can move between the map, the sequence, and the categories understands the module as one system.

## 16. Self-Check Questions and Answers

1. Define a protocol. A standardized set of rules for messages, endpoints, parameters, and processing between systems. [[04-OAuth-and-OIDC]]
2. Define an architecture. A description of components, responsibilities, and boundaries. [[20-Master-IAM-Architecture]]
3. Define a product. A specific vendor implementation that can be deployed and configured. [[08-Credential-Vault-Architecture]]
4. Define a model. An abstract rule system for deriving decisions. [[12-Role-Based-Access-Control]]
5. Define a discipline. A body of practice with goals, processes, roles, and evidence. [[24-Identity-Governance-and-Administration]]
6. Which category does OAuth belong to? A protocol, specifically an authorization framework defined by RFC 6749. [[01-OAuth-2.0-Fundamentals]]
7. Which category does OIDC belong to? A protocol layer on OAuth that adds an ID token. [[04-OAuth-and-OIDC]]
8. Which category does Active Directory belong to? A product, with LDAP as an interface and Kerberos as an authentication protocol. [[10-AD-and-Kerberos]]
9. Which category does Zero Trust belong to? An architecture, defined as a set of principles in NIST SP 800-207. [[15-PAM-and-Zero-Trust]]
10. Which category does RBAC belong to? A model that a product can implement. [[08-Authorization-and-RBAC-ABAC]]
11. Why should governance be treated as a discipline? It needs ownership, process, and evidence, which a product cannot supply by itself. [[17-IAM-and-ISO-27001]]
12. What is the failure mode of a model without a discipline? It drifts as roles and attributes change without review. [[27-Entitlement-Management]]
13. What is the failure mode of an architecture without protocols? Components have no standardized way to communicate. [[13-PDP-PEP-PIP-PAP]]
14. What is the failure mode of a discipline without evidence? It cannot be assessed or improved. [[29-Identity-Audit-Trails]]
15. How should a design review use the categories? Ask which layer failed before proposing a fix. [[19-IAM-and-OWASP-Broken-Access-Control]]

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — NIST. August 2020. Accessed 2026-11-27.
- [NIST RBAC Standard](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OASIS SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.
- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [RFC 4511: Lightweight Directory Access Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. Accessed 2026-11-27.
