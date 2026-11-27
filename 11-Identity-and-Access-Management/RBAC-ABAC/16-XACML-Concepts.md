---
title: XACML Concepts
module: Identity and Access Management
category: ABAC Architecture
difficulty: Advanced
tags:
  - identity-and-access-management
  - xacml
  - abac
  - policy-language
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
---

# XACML Concepts

> [!info]+ Key idea
>
> XACML, the eXtensible Access Control Markup Language, is an OASIS standard for expressing authorization policies and exchanging decision requests. Version 3.0 became an OASIS Standard on 22 January 2013. It defines a policy language, a request and response format, combining algorithms, and a reference architecture of functional components.

> [!note]+ Specification citation
> >
> The OASIS specification uses the citation [XACML-V3.0] and declares the namespace urn:oasis:names:tc:xacml:3.0:core:schema:wd-17. It supersedes XACML 2.0 from 2005.

## Introduction

XACML is the most complete standardized language for attribute-based access control. It provides both a policy language and a wire format for decision requests and responses. The policy language describes rules, policies, and policy sets. The request format describes a subject, resource, action, and environment with their attributes. The response format carries a decision and optional obligations or advice.

The standard is large. The core specification runs to hundreds of pages and defines XML schemas, expression functions, evaluation rules, and conformance requirements. This note covers the concepts a reader needs to understand the architecture and to evaluate whether XACML suits a given problem. It does not attempt to reproduce the specification.

XACML is most useful where policies must be shared across systems or organizations. Because the request and response formats are standardized, a policy written once can be enforced by many enforcement points. Because policies are XML documents, they can be signed, versioned, and stored in a repository. These properties matter in government and large enterprises.

XACML is also complex. A simple policy that would be a few lines of application code becomes a substantial XML document. Tooling is almost essential. Teams that adopt XACML should plan for policy authoring tools, test harnesses, and trained administrators.

## Core Terminology

The XACML glossary defines terms precisely, and several differ from everyday usage.

Access is performing an action. Access control is controlling access in accordance with a policy or policy set. An action is an operation on a resource. A resource is data, a service, or a system component. The specification uses resource where other models use object.

A subject is an actor whose attributes may be referenced by a predicate. Requestors and initiators are covered by this term. An attribute is a characteristic of a subject, resource, action, or environment that may be referenced in a predicate or target.

A rule contains a target, an effect, a condition, and optional obligations or advice. The effect is Permit or Deny. A policy contains a set of rules, an identifier for the rule-combining algorithm, and optional obligations or advice. A policy set contains policies or other policy sets, a policy-combining algorithm, and optional obligations or advice.

A target is the set of decision requests that a rule, policy, or policy set is intended to evaluate. A condition is an expression of predicates that evaluates to true, false, or indeterminate. A predicate is a statement about attributes whose truth can be evaluated.

A decision is the result of evaluating a rule, policy, or policy set. An authorization decision is the result returned by the decision point to the enforcement point. The possible values are Permit, Deny, Indeterminate, and NotApplicable.

Obligations are operations that the enforcement point should perform in conjunction with enforcement. Advice is supplementary information that the enforcement point may ignore.

The specification deliberately avoids some common terms. It uses attribute instead of group or role, rule instead of privilege or permission, and resource instead of object. Understanding this vocabulary prevents confusion when reading the standard.

## Architectural Components

XACML defines several functional components. Their names are used widely beyond XACML.

The policy enforcement point, abbreviated PEP, performs access control. It makes decision requests and enforces authorization decisions. It is the component that actually allows or blocks an action.

The policy decision point, abbreviated PDP, evaluates applicable policy and renders an authorization decision. It does not enforce the decision.

The policy administration point, abbreviated PAP, creates a policy or policy set. It is the authoring and management component.

The policy information point, abbreviated PIP, acts as a source of attribute values. It supplies facts needed for evaluation.

The context handler converts decision requests from a native format into the canonical XACML form, coordinates with policy information points to add attribute values, and converts decisions back to the native response format.

The specification notes that some data flows may be facilitated by a repository and does not prescribe a communication protocol for them. This gives implementations freedom in how they connect the components.

## XACML PDP and PEP Diagram

The diagram below shows the core XACML data flow with the functions defined by the specification.

```mermaid
flowchart LR
  APP["Application request"] --> PEP["Policy Enforcement Point"]
  PEP --> CH["Context handler"]
  CH --> PIP["Policy Information Point"]
  PIP --> STORE["Attribute repositories"]
  STORE --> PIP
  PIP --> CH
  CH --> PDP["Policy Decision Point"]
  PAP["Policy Administration Point"] --> REPO["Policy repository"]
  REPO --> PDP
  PDP --> RESULT["Authorization decision"]
  RESULT --> CH
  CH --> PEP
  PEP --> ENF["Allow or deny action"]
  PEP --> AUDIT["Audit log"]
```

Read the diagram as a loop. The enforcement point receives an application request and sends a decision request through the context handler. The context handler asks policy information points for attribute values and places them in the canonical context. The decision point retrieves applicable policies from the repository and evaluates them. The resulting authorization decision travels back through the context handler to the enforcement point, which enforces it and writes an audit record.

The important architectural property is the separation of decision from enforcement. A decision point can serve many enforcement points, and policies can be changed centrally. The context handler provides the abstraction layer that lets different enforcement points speak different native formats while the decision point sees one canonical format.

## Request and Response Context

A decision request contains attributes grouped by category. Standard categories cover subject, resource, action, and environment. The specification also supports multiple subjects acting in different capacities, which is useful for policies that require approval from more than one person.

Attributes may have multiple values. XACML represents them as a bag, which is an unordered collection that may contain duplicates. A bag differs from a set because duplicates are allowed. The specification defines higher-order functions that let a policy writer state exactly how multiple values should be handled.

The resource may be included in the request or referenced by a locator. When the resource is an XML document, an XPath expression in the policy can select values from the document content. This supports policies based on the contents of the resource.

A response contains one or more results. Each result carries a decision, a status, optional obligations, optional advice, and a list of policy identifiers that contributed to the decision. The policy identifier list is valuable for debugging because it shows which policies were consulted.

## Expression Language

XACML defines a typed expression language. Functions have specified argument types and return types, which allows type checking when a policy is written. Functions may be nested using the Apply element, so complex expressions are built from simple parts.

The standard defines equality predicates, arithmetic functions, string conversion, numeric conversion, logical functions, numeric comparison, date and time functions, string functions, bag functions, set functions, higher-order bag functions, and regular expression functions. Extension functions allow implementations to add their own.

Typed expressions are safer than untyped string comparisons. A policy that compares an integer clearance with a string label is rejected or produces indeterminate rather than an unpredictable result. This is one reason XACML is preferred where policy correctness matters.

## Combining Algorithms

XACML 3.0 defines several standard combining algorithms. Deny-overrides and ordered-deny-overrides give deny results priority. Permit-overrides and ordered-permit-overrides give permit results priority. Deny-unless-permit returns Permit only if a permit is found, otherwise Deny. Permit-unless-deny returns Deny only if a deny is found, otherwise Permit. First-applicable uses the first applicable rule or policy. Only-one-applicable applies only to policies and requires exactly one applicable policy.

The specification also defines legacy variants of the override algorithms. These exist for compatibility with earlier versions. New policies should use the current algorithms.

The rule-combining algorithm is named on a policy, and the policy-combining algorithm is named on a policy set. A decision therefore passes through two levels of combination. Administrators must trace both levels to understand a result.

## Obligations and Advice

Obligations and advice are returned to the enforcement point with the decision. XACML 3.0 defines no standard meanings for obligation actions, so a policy administration point and an enforcement point must agree on interpretation. A conforming enforcement point must deny access unless it understands and can discharge all obligations associated with the applicable policy.

This fail-closed requirement is important. Adding an obligation to a policy can break enforcement points that do not support it. Test every enforcement point before adding an obligation.

Advice may be ignored safely. It is useful for informational messages, such as telling a user why additional training is recommended. Confusing advice with obligations leads to controls that are not enforced.

## Security Considerations

The XACML specification includes a threat model. It lists unauthorized disclosure, message replay, message insertion, message deletion, message modification, NotApplicable results, negative rules, and denial of service.

Message replay and modification matter when decision requests travel between components. Authenticate and protect the messages. A policy repository needs integrity protection because a change to a policy changes decisions globally.

The specification calls out NotApplicable results and negative rules as areas needing care. A policy that unexpectedly returns NotApplicable may allow another policy to permit. A negative rule that is too broad may deny legitimate work.

Safeguards listed by the specification include authentication, policy administration controls, confidentiality, policy integrity, policy identifiers, trust model, and privacy. These map directly to a deployment checklist.

## When to Use XACML

XACML fits environments where policies must be standardized, shared, audited, and enforced at many points. Government information sharing and large federated enterprises are typical examples.

XACML is heavy for a small application. A simple Python policy evaluator may be more appropriate. [[30-Python-Policy-Evaluator]] shows a smaller approach. The decision should consider policy complexity, the number of enforcement points, the need for interoperability, and the available expertise.

## Common Mistakes

A common mistake is treating XACML as an implementation rather than a standard. Different products implement different subsets. Check conformance claims carefully.

Another is ignoring the two-level combining path. A result may be combined inside a policy and again at the policy set level.

A third is adding obligations without confirming enforcement support.

A fourth is assuming that a decoded XML policy is a valid policy. Validate against the schema and type-check expressions.

## Summary

> [!important]+ Key points to remember
> >
> XACML 3.0 is an OASIS Standard from 22 January 2013. It defines rules, policies, policy sets, targets, conditions, combining algorithms, a request and response context, and the PEP, PDP, PAP, and PIP components. Trace decisions through both combination levels and confirm enforcement support for obligations.

## Related Notes

- [[15-Policy-Rule-and-Condition]] — the building blocks in plain language.
- [[17-ABAC-PDP-PEP-PAP-PIP]] — the architecture in detail.
- [[19-Policy-Combining-Algorithms]] — combining algorithms in depth.
- [[20-Deny-Overrides-and-Permit-Overrides]] — the common override algorithms.

## Schema and Namespace Discipline

XACML policies are XML documents governed by a schema. A policy must validate against the declared namespace before it is published. The XACML 3.0 core namespace is `urn:oasis:names:tc:xacml:3.0:core:schema:wd-17`. Mixing elements from different versions produces documents that some engines reject and others interpret differently.

Type checking is the second discipline. Functions have defined argument and return types. A policy that compares incompatible types should be rejected at authoring time. This is a significant advantage over ad hoc policy languages, where a type mismatch may only surface during a live decision.

## Multiple Decision Requests

XACML 3.0 supports multiple decision requests, which allow a caller to ask about several resources in one request. The Multiple Decision Profile defines this behaviour. This is useful for bulk operations and for listing which resources a user may see. It also increases the amount of data returned and must be protected against information leakage.

A caller that can ask for every resource and receive the decision for each can map the policy structure. Limit multiple decision requests to authorised enforcement points, and log their use. Return only the decisions needed for the operation, not full policy details.

## Hierarchical Resources

The XACML Hierarchical Resource Profile addresses resources that are organised as a tree or graph. A policy may apply to a parent resource and its descendants. This is useful for document folders and organisational structures. It also creates ambiguity about which attributes are inherited from a parent and which are local.

Define inheritance rules for resource attributes explicitly. A classification label on a folder may apply to all documents inside it, but a document may carry a higher label. The effective classification should be the maximum, not the most recent. Test these cases because a mistake can expose a document that appears to be internal but contains restricted content.

## Policy Indexing

A large policy repository cannot evaluate every policy on every request. Policy indexing selects a small set of candidates based on target attributes. Some implementations store policies in a database and form a query from the request context. Others load all policies and evaluate targets in memory.

Indexing must not change semantics. A policy excluded by an index must be one that would have returned NotApplicable. If an index is too aggressive, it can remove an applicable deny rule and produce a permit. Test indexes against the full evaluation path and verify that both approaches return the same result.

## Conformance

XACML defines conformance tables covering schema elements, identifier prefixes, algorithms, status codes, attributes, data types, and functions. A product that claims conformance should state which tables it satisfies. Many implementations support a subset.

Before selecting a product, list the features the policy needs and confirm they are supported. A policy that uses a function outside the product's conformance set will fail at evaluation time. Validate policies in the target product during design, not after deployment.

## Security Considerations in the Specification

The specification's threat model includes unauthorized disclosure, replay, insertion, deletion, modification, NotApplicable results, negative rules, and denial of service. These are not theoretical concerns. Each maps to a deployment control. Protect messages between components, authenticate policy administration, and monitor for unusual decision patterns.

The specification also discusses privacy. Attribute values may be personal data, and policies may reveal organizational structure. Limit access to policy repositories and decision logs. Where policies are shared across organizations, agree in advance on which attributes may be exchanged.


## Request Context in Detail

The XACML context is the canonical representation of a decision request. It groups attributes by category: subject, resource, action, and environment. The context handler converts a native request into this form and adds attribute values from policy information points.

A request may include multiple subjects. This supports policies that require two people acting in different capacities, such as a requester and an approver. Each subject is placed in a distinct category. A policy can then require attributes from both.

Bags represent multiple values. A bag may contain duplicates, which matters when a policy counts values or checks membership. Higher-order bag functions let a policy writer state whether any, all, or a specific number of values must satisfy a predicate. This avoids ambiguous behaviour when an attribute has several values.

## Response Context in Detail

A response contains one or more results. Each result includes a decision, a status, optional obligations, optional advice, and a list of policy identifiers that contributed. The policy identifier list is valuable for debugging and audit. It shows which policies were consulted and which produced the final effect.

Status information distinguishes a successful evaluation from an error. A policy engine that returns Deny because of a syntax error is different from one that returns Deny because a rule fired. Log both the decision and the status so that an error cannot be mistaken for a policy outcome.

## The Rule, Policy, Policy Set Hierarchy

A rule is the smallest unit and is intended to be managed inside a policy administration point, not evaluated alone. A policy contains rules and a rule-combining algorithm. It is the basic unit used by the decision point. A policy set contains policies or other policy sets and a policy-combining algorithm. This hierarchy supports modular policy design.

Modularity helps when different teams own different policies. A finance team may own the payment policy while a security team owns the device policy. A top-level policy set combines them. Each owner can change their own policy without editing others, provided the combination rules are understood.

## Attribute Selectors and Resource Content

An attribute designator references a named attribute by identifier. An attribute selector uses an XPath expression to select a value from the resource content. This supports policies based on the contents of an XML document, such as a rule that permits access when a field inside a record matches the subject.

Attribute selectors are powerful and dangerous. An expression that selects the wrong node can produce unexpected results. Validate selectors against representative documents and keep them simple. Where the resource is not an XML document, use named attributes instead.

## Extended Indeterminate

XACML 3.0 defines extended Indeterminate values to distinguish the reason a rule could not be decided. A deny-biased Indeterminate differs from a permit-biased one. This matters to combining algorithms because an Indeterminate result may carry a potential deny that should be preserved.

Policy authors should understand how their engine handles these values. A simplified engine that treats all Indeterminate results as deny is safe but not fully conformant. A full engine may produce different results depending on the algorithm. Test with missing attributes under each algorithm in use.

## Obligations and Advice Revisited

There are no standard obligation actions in XACML 3.0. A policy administration point and an enforcement point must agree on interpretation. This agreement is a deployment contract. Document it and test it. A policy with an obligation that an enforcement point does not understand must result in denial.

Advice may be ignored. It is useful for informational messages. Confusing the two leads to controls that are silently skipped.


## Practical Adoption Guidance

Teams adopting XACML should begin with a small policy set and a clear test harness. A single policy with a target, a permit rule, and a deny rule is enough to validate the tool chain. Add complexity only when a requirement cannot be expressed more simply. A team that starts with a hundred policies and a deeply nested policy set will struggle to debug the first unexpected decision.

Training matters. Policy authors need to understand targets, conditions, effects, combining algorithms, obligations, and the meaning of Indeterminate. Reviewers need enough knowledge to challenge a policy rather than accept it because it parses. A certified or maintained engine reduces implementation risk but does not remove the need for human judgement about intent.

## Relationship to Other Standards

XACML draws on RFC 3198 for the terms policy decision point and policy enforcement point. It references ISO 10181-3 for the access control framework. It uses LDAP attribute definitions for common subject attributes. It builds on XML Schema and XPath for policy syntax and resource selection. Understanding these relationships helps when integrating an XACML engine into an existing identity infrastructure.

XACML is complementary to authentication standards. It consumes attributes that may have been established by SAML assertions, OpenID Connect claims, or directory lookups. It does not prove identity and does not issue tokens. A decision request must be tied to an authenticated subject through a trusted context handler.

## Final Checklist for XACML Deployment

Before deployment, validate every policy against the schema and type-check its expressions. Confirm that combining algorithms match intent at both levels. Confirm that enforcement points understand all obligations. Confirm that multiple decision requests are restricted to authorised callers. Confirm that decision logs include policy versions and contributing policy identifiers. Confirm that policy distribution is atomic and that local caches invalidate on version change. These checks convert a complex standard into a manageable deployment.


## Practical Adoption Guidance

Teams adopting XACML should begin with a small policy set and a clear test harness. A single policy with a target, a permit rule, and a deny rule is enough to validate the tool chain. Add complexity only when a requirement cannot be expressed more simply. A team that starts with a hundred policies and a deeply nested policy set will struggle to debug the first unexpected decision.

Training matters. Policy authors need to understand targets, conditions, effects, combining algorithms, obligations, and the meaning of Indeterminate. Reviewers need enough knowledge to challenge a policy rather than accept it because it parses. A maintained engine reduces implementation risk but does not remove the need for human judgement about intent.

## Final Checklist for XACML Deployment

Before deployment, validate every policy against the schema and type-check its expressions. Confirm that combining algorithms match intent at both levels. Confirm that enforcement points understand all obligations. Confirm that multiple decision requests are restricted to authorised callers. Confirm that decision logs include policy versions and contributing policy identifiers. Confirm that policy distribution is atomic and that local caches invalidate on version change. These checks convert a complex standard into a manageable deployment.

## References

- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
