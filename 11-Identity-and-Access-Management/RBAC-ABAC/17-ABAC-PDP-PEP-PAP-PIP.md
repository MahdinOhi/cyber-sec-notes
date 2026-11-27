---
title: ABAC PDP, PEP, PAP and PIP
module: Identity and Access Management
category: ABAC Architecture
difficulty: Advanced
tags:
  - identity-and-access-management
  - abac
  - pdp
  - pep
  - architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
---

# ABAC PDP, PEP, PAP and PIP

> [!info]+ Key idea
>
> ABAC separates decision from enforcement. The PEP blocks or allows actions, the PDP evaluates policy, the PAP manages policy, and the PIP supplies attributes. This separation lets one policy serve many enforcement points, but it also creates several trust boundaries that must be protected.

> [!note]+ Terminology origin
> >
> The terms PDP and PEP are defined in RFC 3198, Terminology for Policy-Based Management, and are used by XACML. The XACML specification maps PDP to Access Decision Function and PEP to Access Enforcement Function in ISO 10181-3.

## Introduction

The architecture of an ABAC system is usually described with four component names. They appear in XACML and in many products that do not use XACML syntax. Knowing them lets an engineer read an architecture diagram and identify where a control belongs.

The policy enforcement point is the component that stands in front of a resource. It receives a request, asks for a decision, and enforces the answer. The policy decision point is the component that evaluates policies and returns a decision. The policy administration point is where policies are authored and managed. The policy information point supplies attribute values needed for evaluation.

The separation is important for several reasons. A single decision point can serve many enforcement points, so a policy change takes effect everywhere. Enforcement points can be simple because they do not contain policy logic. Auditing can be centralised at the decision point. Policies can be signed and versioned in one place.

The separation also creates risks. If the decision point is unavailable, enforcement points must decide whether to deny or allow. If a policy information point is compromised, every decision that uses its attributes is suspect. If a policy administration point allows unrestricted editing, an attacker can rewrite policy globally. Each component needs its own security controls.

## Policy Enforcement Point

The enforcement point is the last line of defence. It must be placed at the trust boundary closest to the resource. A check in a user interface is not enforcement because an attacker can call the underlying interface directly. A check in an application programming interface handler is better. A check in the data layer is strongest when it can be applied without breaking the application.

A good enforcement point does four things. It constructs a complete request context from the actual operation. It asks the decision point for a decision. It enforces the decision without an override path. It writes an audit record that includes the request, the decision, and the policy identifiers returned.

A common failure is the fail-open behaviour. If the decision point cannot be reached, some systems allow the request so that availability is preserved. For authorization this is wrong. A decision point failure must produce denial or a tightly controlled degraded mode. The degraded mode should be documented, time-limited, and monitored.

Another failure is partial enforcement. Some paths to the resource call the enforcement point while others do not. An internal administrative script may bypass it. Batch jobs may bypass it. A single bypass makes the policy ineffective for that path. Inventory every path to a protected resource and confirm that each passes through enforcement.

Caching decisions is tempting for performance but dangerous if not done carefully. A cached permit may remain valid after attributes change. Cache only with a short lifetime and include all attributes that affect the decision in the cache key.

## Policy Decision Point

The decision point evaluates policies. It receives a request context, selects applicable policies, evaluates rules, combines results, and returns a decision. It may also return obligations and advice.

The decision point should be stateless with respect to individual requests. All facts needed for a decision come from the request context and the policy information points. This makes the component scalable and makes decisions reproducible. If the decision point keeps state between requests, replaying an audit event may produce a different result.

Performance matters. A decision point that evaluates thousands of policies on every request will be slow. Targets are used to select a small applicable set. Indexing and caching help, but caches must be invalidated when policies change.

The decision point is a high-value target. An attacker who can influence it can grant access everywhere. It should run with minimal privileges, accept requests only from known enforcement points, and verify the authenticity of those requests. Its logs must be protected because they reveal both policy structure and user behaviour.

## Policy Administration Point

The administration point is where policies are created, edited, approved, versioned, and published. It is the human-facing part of the architecture.

Policy authoring needs guardrails. Policies should be validated against the schema, type-checked, and tested against a decision table before publication. A policy that passes syntax validation may still produce wrong decisions, so test cases are essential.

Approval should be separated from authoring. The person who writes a policy should not be the only person who approves it. This is the same separation of duties principle applied to policy itself. For high-impact policies, require two approvers.

Versioning is essential. Every policy should have a version identifier, a publication date, and an author. When a decision is logged, record the policy version that produced it. Without that record, an incident responder cannot reconstruct what policy was in force.

Publication should be atomic. An enforcement point should never see a half-updated policy set. Publish a complete version and switch references to it in one step.

## Policy Information Point

The information point supplies attribute values. It may wrap a directory, a database, a device management service, a risk engine, or a token claims set. In XACML the context handler coordinates with policy information points to add attributes to the request context.

Attribute retrieval is asynchronous in many implementations and may fail. The decision point must know what to do when a required attribute is missing. Returning Indeterminate is the standard behaviour. The enforcement point should treat Indeterminate as deny.

Trust is the central concern. An attribute that affects a decision must come from an authoritative source. Values supplied by the requester are claims, not facts. A policy information point that reads a request parameter cannot be trusted for security attributes.

Performance is the second concern. A decision that requires calls to five remote services may be too slow. Cache attribute values with short lifetimes and refresh them on sensitive operations. Device posture and risk scores especially need short lifetimes because they change quickly.

Privacy is the third concern. A policy information point may expose sensitive subject attributes. Limit access to the attributes a policy actually needs, and log retrieval of sensitive values.

## Architecture Diagram

The diagram below shows all four components and the context handler that connects them.

```mermaid
flowchart TD
  USER["Subject"] --> PEP["Policy Enforcement Point"]
  PEP --> CH["Context Handler"]
  CH --> PIP["Policy Information Point"]
  PIP --> SRC["Authoritative attribute stores"]
  CH --> PDP["Policy Decision Point"]
  PAP["Policy Administration Point"] --> PR["Policy repository"]
  PR --> PDP
  PDP --> DEC["Decision with obligations and advice"]
  DEC --> CH
  CH --> PEP
  PEP --> RESOURCE["Protected resource"]
  PEP --> LOG["Audit log"]
```

Read the diagram as two flows. The attribute flow moves from authoritative stores through the information point and context handler into the decision point. The policy flow moves from the administration point through the repository into the decision point. The decision flows back through the context handler to the enforcement point.

Notice that the subject never supplies attributes directly to the decision point. Every value passes through an authoritative source. That is the key security property of the architecture.

## Trust Boundaries

There are four important trust boundaries in this architecture.

Between the subject and the enforcement point, the request is untrusted. Derive action and context from the actual operation, not from request parameters.

Between the enforcement point and the decision point, the decision request is trusted only if the enforcement point is authenticated. An attacker who can send fabricated decision requests could learn policy structure or influence behaviour.

Between the decision point and the information points, attribute values must be authenticated and protected in transit. A manipulated response changes decisions.

Between the administration point and the repository, policy changes must be signed or access-controlled. Unauthorized policy modification is the highest-impact attack in the system.

## Deployment Patterns

Small applications often combine several components in one process. The enforcement point may be middleware, the decision point a function call, the policy repository a JSON file, and the information point a database query. This is acceptable when the trust boundary is clear and the policy is small.

Larger systems separate the decision point into a service used by many applications. Policies are managed centrally and attributes come from shared services. This supports consistent decisions across many enforcement points.

Hybrid systems place a decision point near each application but centralise policy distribution. This reduces network latency while keeping policy consistent. Updates are pushed to local decision points with version identifiers.

Each pattern has failure modes. Combined components make bypass easy if a new code path forgets the check. Central decision services create availability dependency. Local decision points may drift if updates fail. Monitor for all three.

## Security Analysis

The assets are policies, attribute values, decision logs, and the components themselves. Policies need integrity and versioning. Attributes need integrity and freshness. Logs need immutability. Components need authentication between them.

Threats include policy tampering, attribute poisoning, decision request forgery, enforcement bypass, and denial of service against the decision point. Mitigations follow from the trust boundaries: authenticate components, validate sources, fail closed, and monitor availability.

Residual risk remains in policy correctness. A well-secured architecture can still enforce a wrong policy. Testing and review are as important as infrastructure controls.

## Common Mistakes

A common mistake is calling a decision from the user interface only. Enforcement must sit closest to the resource.

Another is failing open when the decision point is unavailable.

A third is trusting attributes supplied by the requester.

A fourth is ignoring obligations returned with a decision.

A fifth is publishing policy changes without versioning, which makes audit reconstruction impossible.

## Summary

> [!important]+ Key points to remember
> >
> PEP enforces, PDP decides, PAP manages policy, and PIP supplies attributes. Place enforcement at the trust boundary nearest the resource. Derive attributes from authoritative sources, fail closed, version policies, and authenticate every component interaction.

## Related Notes

- [[16-XACML-Concepts]] — the standard that defines these components.
- [[18-Attribute-Sources]] — attribute providers in detail.
- [[12-ABAC-Fundamentals]] — the overall evaluation model.
- [[29-Express-Authorization-Middleware]] — an enforcement point in code.

## Component Authentication

Each interaction between components crosses a trust boundary. The enforcement point authenticates to the decision point so that only legitimate callers can request decisions. The decision point authenticates to information points so that attribute responses cannot be forged. The administration point authenticates to the policy repository so that policy changes are attributable.

Use service identities with narrow permissions. An enforcement point should be able to request decisions but not to publish policies. A decision point should be able to read policies but not to edit them. This is least privilege applied to the authorization infrastructure itself.

## Availability and Failure

A central decision service is a dependency for every protected action. If it fails and the enforcement point fails closed, the application becomes unavailable. This is the correct security behaviour, but it must be planned. Use redundant decision points, short timeouts, and local caching of stable policies.

A degraded mode may be necessary for emergency access. Define it explicitly. A degraded mode should allow a narrow set of actions, require a strong identity check, write detailed logs, and expire automatically. It must never be an accidental side effect of an exception handler.

## Observability

An ABAC deployment needs observability at each component. Track decision latency, the proportion of decisions by effect, the rate of Indeterminate results, and policy publication events. A sudden rise in Indeterminate results usually indicates a broken attribute source. A sudden rise in permits may indicate a policy error or an attack.

Correlation identifiers should follow a request from enforcement point to decision point to information point and back. Without them, an investigator cannot assemble the chain. Store the policy version and the set of attribute categories used in each decision. Avoid storing full sensitive attribute values unless the policy requires it for audit.

## Placement Patterns

Small applications often combine all components in one process. The enforcement point is middleware, the decision point is a function call, the policy repository is a file, and the information point is a database query. This is acceptable when the trust boundary is clear.

Large systems separate the decision point into a service shared by many applications. Policies are managed centrally and attributes come from shared services. This supports consistent decisions but creates a network dependency.

A third pattern places a decision point near each application while centralising policy distribution. Updates are pushed with version identifiers. This reduces latency but requires monitoring to detect local drift. Each pattern needs a clear inventory of enforcement points so that coverage can be reviewed.

## Audit Requirements

Every decision should be logged with a correlation identifier, the principal, the action, the object, the decision, the policy version, and the rules that fired. Administrative actions on policies and attributes need separate logs with the actor and reason. The two logs together allow an investigator to answer both what was decided and why the policy said so.

Logs must be immutable to administrators. If the same account can change policy and edit logs, evidence can be erased. Ship logs to a central store where possible and restrict write access.


## Context Handler in Detail

The context handler performs three conversions. It turns a native request into the canonical XACML form. It coordinates with policy information points to add attributes. It turns the canonical decision back into a native response. This abstraction lets one decision point serve many enforcement points with different request formats.

A context handler that omits an attribute can change a decision. Treat it as a security component and test it directly. Verify that every attribute required by applicable policies is present in the context. Verify that no attribute comes from an untrusted source.

## Policy Repository

The policy repository stores published policy versions. It should support version identifiers, atomic publication, and retrieval by identifier. An enforcement point should never see a half-updated set. A decision point should record the policy version it used.

The repository needs integrity protection. An attacker who can edit it can grant access globally. Restrict write access to the administration point, sign published versions where possible, and log every change.

## Delegation of Administration

A large system may delegate policy administration to several teams. Delegation must be bounded. A team should be able to edit policies for its own resources but not for the entire system. The top-level policy set remains under central control.

Delegated administrators need the same separation of duties as other privileged users. The person who authors a policy should not be the only approver. Record both identities in the publication metadata.

## Failure Modes by Component

If the enforcement point fails open, every other control is irrelevant. Test each enforcement point with missing inputs. If the decision point is unavailable, enforcement must deny. If an information point is unavailable, the decision should become Indeterminate and then deny. If the administration point publishes a bad policy, a pre-publication test should catch it.

Each component should expose health signals. Track decision latency, attribute retrieval failures, and policy publication events. Alert on changes in the distribution of decisions. A component that fails silently is more dangerous than one that fails visibly.

## Capacity and Performance

A central decision point serving many applications needs capacity planning. Measure decisions per second and the cost of attribute retrieval. Cache stable attributes and policy sets. Avoid caching volatile values with long lifetimes.

Performance work must not change semantics. A cache key that omits the tenant can return a decision from another customer. A cache that serves a stale permit after a policy change is a security defect. Include every attribute that affects the decision in the key and invalidate on change.

## Building a Small Implementation

A teaching implementation can combine the components in one process. The enforcement point is middleware, the decision point is a function, the policy repository is a dictionary, and the information point reads a dictionary of attributes. This makes the flow visible. Later, each component can be separated into a service without changing the decision logic.

When separating components, add authentication between them. A local function call does not need a network identity, but a service call does. This is the main new concern introduced by distribution.


## Designing for Testability

A testable ABAC architecture lets each component be exercised in isolation. The decision point should accept a context and return a decision without needing a live user session. The information points should be replaceable with fixtures. The enforcement point should accept a decision stub so that failure paths can be simulated.

This separation is valuable for security testing. A fail-open bug in the enforcement point can be found by supplying a stub that returns an unexpected value. A broken attribute source can be found by supplying a stub that raises an exception. A policy error can be found by supplying a context with missing attributes. None of these tests require a full deployment.

## Incident Response in an ABAC System

When an incident involves an unexpected decision, the responder needs four pieces of evidence: the request context, the policy version, the attribute values with their sources, and the rules that fired. If any of these are missing, reconstruction becomes guesswork. Build logging with this list in mind.

Start the investigation from the decision log, not from the policy. The log says what actually happened. Then retrieve the policy version and replay the decision in a staging engine. If the replay produces a different result, the difference points to a context or attribute problem rather than a policy problem.

## Governance of Component Changes

Changes to any component can affect decisions. A new attribute source, a policy engine upgrade, or a change in the context handler all need testing. Treat them as policy changes with the same approval path. A decision service upgrade that changes how Indeterminate results are handled can silently alter outcomes across every policy.

Maintain a component inventory with owners and versions. Record the engine version in decision logs. When a defect is found, the inventory tells the responder which systems to check.

## Final Perspective

The four components are a way of assigning responsibility. Enforcement belongs at the resource boundary. Decisions belong in a component that evaluates policy. Policy creation belongs with an administration point that enforces approval and versioning. Attribute values belong with authoritative sources. Keeping those responsibilities separate is the architecture's main benefit. Blurring them, for example by letting an enforcement point fetch its own policy, destroys that benefit and reintroduces hard-coded checks.


## Final Perspective

The four components are a way of assigning responsibility. Enforcement belongs at the resource boundary. Decisions belong in a component that evaluates policy. Policy creation belongs with an administration point that enforces approval and versioning. Attribute values belong with authoritative sources. Keeping those responsibilities separate is the architecture's main benefit. Blurring them, for example by letting an enforcement point fetch its own policy, destroys that benefit and reintroduces hard-coded checks.

A testable architecture lets each component be exercised in isolation. Supply a decision stub to the enforcement point and verify failure paths. Supply a context fixture to the decision point and verify policy behaviour. Supply an attribute fixture to the information point and verify retrieval. No single test requires a full deployment, and together they provide strong assurance.


## Deployment Patterns in Depth

A small application can combine all four components in one process. The enforcement point is middleware, the decision point is a Python function, the policy repository is a dictionary, and the information point reads a dictionary of attributes. This makes the flow visible and easy to test. The limitation is that a bypass of the middleware bypasses everything, and there is no central policy service for other applications to use.

A large enterprise usually deploys a shared decision service. Enforcement points in many applications call it over the network. Policy is managed centrally and attributes come from shared services. Decisions are consistent, but availability depends on the service and its dependencies. Use redundant instances, short timeouts, and a fail-closed enforcement point.

A third pattern places a local decision point next to each application and distributes policy versions from a central repository. This reduces latency and removes a shared failure point. The cost is drift: a local copy may fail to update. Monitor version identifiers and alert on differences. A local decision point that runs an old policy is more dangerous than an unavailable central service, because it continues to grant access.

## Data Flow Verification

Verify the data flow with a synthetic request that carries a distinctive marker. Trace the marker from enforcement point to context handler, to information point, to decision point, and back to the audit log. If the marker disappears at any stage, that stage is not logging correctly. This technique is useful when setting up observability in a new deployment.

Check that attribute values cannot be injected by the caller. A request that supplies a department value should be ignored. The context handler must retrieve the value from an authoritative source. A test with a deliberately wrong client-supplied value should still produce the decision based on the authoritative value.

## References

- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [RFC 3198, Terminology for Policy-Based Management](https://www.rfc-editor.org/rfc/rfc3198) — IETF. November 2001. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
