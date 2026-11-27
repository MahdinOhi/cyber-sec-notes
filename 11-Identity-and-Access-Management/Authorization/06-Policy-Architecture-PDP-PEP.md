---
title: Policy Architecture: PDP, PEP, PIP, and PAP
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - policy-architecture
  - pdp
  - pep
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Policy Architecture: PDP, PEP, PIP, and PAP

> [!info]+ Key idea
>
> A policy architecture separates deciding from enforcing. The PEP guards a resource and asks the PDP for a decision. The PIP supplies data and the PAP manages rules. Separation gives consistent decisions across many services.

## Introduction

A single application can keep authorization rules inside its own code. That works until the organization runs dozens of services in several languages. Each service then implements the same rule slightly differently. Fixing a mistake requires many deployments.

A policy architecture solves this by splitting authorization into roles. The idea comes from the XACML reference architecture published by OASIS. It also appears in modern systems that use Open Policy Agent (OPA) or similar engines.

The four core components are:

- Policy Enforcement Point (PEP): intercepts a request and enforces the decision.
- Policy Decision Point (PDP): evaluates policy and returns allow or deny.
- Policy Information Point (PIP): supplies attributes needed by the policy.
- Policy Administration Point (PAP): authors, stores, and versions policies.

> [!note]+ Decision versus enforcement
>
> The PDP never blocks a request itself. It returns a decision. The PEP blocks or allows. Keeping these jobs apart lets one PDP serve many PEPs.

## Architecture diagram

The diagram shows how the components interact.

```mermaid
flowchart TD
  A["Client request"] --> B["PEP in front of resource"]
  B --> C["Build decision request with subject, action, object, context"]
  C --> D["PDP evaluates policies"]
  D --> E["PIP supplies subject and object attributes"]
  E --> D
  F["PAP authors and publishes policies"] --> G["Policy repository"]
  G --> D
  D --> H["Decision with optional obligations"]
  H --> B
  B --> I{"Decision"}
  I -- Allow --> J["Resource responds"]
  I -- Deny --> K["PEP returns 403"]
```

Explanation of the diagram: the client never talks to the PDP. The PEP is the only gate. The PDP reads policies from a repository populated by the PAP. During evaluation, the PDP asks a PIP for attributes it does not already have. The decision travels back to the PEP, which enforces it.

## Component details

### Policy Enforcement Point

The PEP sits in the request path. It may be middleware in a web framework, an API gateway plugin, a service mesh sidecar, or a database proxy. Its jobs are:

1. Intercept requests to protected resources.
2. Extract subject, action, object, and context from trusted sources.
3. Send a decision request to the PDP.
4. Enforce the returned decision.
5. Apply any obligations, such as extra logging.
6. Fail closed if the PDP is unavailable.

The PEP must be small and hard to bypass. Every route to a protected resource should pass through it. An alternate route that skips the PEP defeats the architecture.

### Policy Decision Point

The PDP evaluates policy. It receives a decision request and returns a decision. It may be a library linked into the application or a network service.

A library PDP is fast and simple. Each service embeds the engine and loads policies at startup. The cost is that policy updates require redeployment or a reload mechanism.

A network PDP centralizes decisions. Every PEP calls the same service. Updates apply everywhere at once. The cost is latency and a dependency. Engineers mitigate this with local caching, health checks, and short timeouts.

The PDP returns more than a boolean in richer systems. It may return obligations and advice. An obligation is an action the PEP must perform, such as "log the full request". Advice is optional guidance, such as "consider step-up authentication". Confusing the two causes enforcement gaps.

### Policy Information Point

A PIP is a source of attributes. It may wrap a directory, a human resources database, a tenant registry, or a risk engine. The PDP calls the PIP during evaluation when an attribute is needed.

PIP design matters for performance and freshness. Common patterns include:

- Synchronous lookup for each decision. Fresh but slow.
- Short-lived cache with explicit invalidation. Balanced.
- Attributes pushed into the token at login. Fast but possibly stale.

> [!warning]+ PIP failures
>
> Decide what the PDP does when a PIP is unavailable. Returning "no attributes" can accidentally allow a rule. The safe behavior is to deny and raise an alert.

### Policy Administration Point

The PAP is where people write and manage policy. It provides authoring, validation, versioning, and publication. A good PAP treats policy as code: changes go through review, tests, and a controlled rollout.

Policy versioning is important for audit. A decision log should record which policy version produced it. Without that, an auditor cannot tell whether a past decision followed the rules in effect at the time.

## Decision request and response

XACML defines a structured request and response. Modern engines use JSON. The logical content is the same.

```json
{
  "subject": {
    "id": "usr-10021",
    "tenant": "north",
    "roles": ["approver"]
  },
  "action": "invoice.approve",
  "object": {
    "id": "inv-8842",
    "type": "invoice",
    "tenant": "north",
    "state": "pending"
  },
  "context": {
    "time": "2026-11-27T10:15:00Z",
    "riskScore": 12
  }
}
```

Explanation: the request is a flat, serializable structure. Every field comes from a trusted source. The response is equally simple.

```json
{
  "decision": "permit",
  "obligations": [
    {"id": "log-detail", "parameters": {"level": "full"}}
  ],
  "policyVersion": "invoice-policy-3"
}
```

Explanation: `permit` is one of the standard decisions. Other outcomes include `deny`, `not-applicable`, and `indeterminate`. `not-applicable` means no policy covered the request. The PEP should treat it as deny. `indeterminate` means evaluation failed, also treated as deny. Purpose: show that absence of a rule is not permission.

## Sequence diagram

The sequence diagram shows a decision with a PIP lookup.

```mermaid
sequenceDiagram
  participant Client
  participant PEP
  participant PDP
  participant PIP
  participant Resource

  Client->>PEP: Request with verified session
  PEP->>PDP: Decision request with subject, action, object
  PDP->>PIP: Request current roles
  PIP-->>PDP: Roles for subject
  PDP-->>PEP: Decision and policy version
  alt Decision is permit
    PEP->>Resource: Forward request
    Resource-->>Client: Response
  else Decision is deny
    PEP-->>Client: 403 Forbidden
  end
```

Explanation: the PEP waits for the PDP before touching the resource. The PDP asks the PIP for fresh roles. The decision determines whether the request continues. Note over is not used here because the flow involves more than two participants.

## Benefits

Centralized policy architecture provides real advantages.

1. Consistency. One policy applies to every service that uses the PEP.
2. Auditability. Decisions reference a policy version and can be reproduced.
3. Faster fixes. A policy change updates all enforcement points without code deployment.
4. Separation of concerns. Application teams focus on business logic. Policy teams focus on rules.
5. Cross-service rules. Tenant isolation and separation of duties can be enforced globally.

## Costs and risks

The same architecture introduces challenges.

1. Latency. A network call per request adds time. Cache decisions with their input hash and a short time-to-live.
2. Availability. A PDP outage can stop all protected requests. Run redundant instances and fail closed.
3. Complexity. More components mean more failure modes. Document each component.
4. Policy bugs. A single bad rule affects every service. Test policies before publication.
5. Attribute freshness. Cached roles cause stale decisions. Use current-state lookups for sensitive actions.

## Deployment patterns

Three patterns appear in practice.

Embedded PDP. Each service loads the policy engine as a library. Policies are distributed through configuration. Low latency, but updates need a rollout.

Sidecar PDP. Each service pod runs a local policy agent that syncs from a central control plane. Good latency and central management. Common in Kubernetes environments.

Central PDP service. All PEPs call one service or a cluster. Strongest consistency, highest network cost.

The right choice depends on scale and risk. High-risk actions should use current state even in a cached architecture.

## Engineering example: OPA Rego policy

Purpose: show a small Rego policy that enforces tenant match and role.

Prerequisites: OPA installed, or use the online evaluator for learning only.

Dependencies and installation: download OPA from the official releases page and add it to the path.

```rego
package authorization.invoice

default allow := false

allow if {
  input.action == "invoice.read"
  input.subject.tenant == input.object.tenant
  "reader" in input.subject.roles
}

allow if {
  input.action == "invoice.read"
  input.object.owner == input.subject.id
  input.subject.tenant == input.object.tenant
}
```

Explanation: the default rule sets `allow` to false, so the policy is closed. The first rule allows readers in the matching tenant. The second allows owners in the matching tenant. Rego evaluates both rules and combines them with logical OR. There is no deny override in this small example; add one explicitly for sensitive actions.

Expected output: a JSON result with `allow` set to true or false for a given input document.

Common errors: forgetting the default rule, which can produce undefined results; omitting the tenant comparison; placing client-supplied values into the input.

Security considerations: the PEP must build `input` from trusted values. Validate the input schema before evaluation.

Limitations: this policy has no obligations and no environment conditions.

Testing: write unit tests with synthetic inputs. OPA supports test files using the Rego test framework.

```rego
package authorization.invoice

test_same_tenant_reader_allowed if {
  allow with input as {
    "action": "invoice.read",
    "subject": {"id": "usr-1", "tenant": "north", "roles": ["reader"]},
    "object": {"tenant": "north", "owner": "usr-2"},
  }
}

test_cross_tenant_denied if {
  not allow with input as {
    "action": "invoice.read",
    "subject": {"id": "usr-1", "tenant": "south", "roles": ["reader"]},
    "object": {"tenant": "north", "owner": "usr-2"},
  }
}
```

Explanation: the first test asserts an allow. The second asserts a denial across tenants. Use synthetic identifiers only. Expected output: both tests pass. See [[30-Authorization-Testing]].

## Summary

A policy architecture splits authorization into PEP, PDP, PIP, and PAP. The PEP enforces. The PDP decides. The PIP supplies attributes. The PAP manages policies. Decisions reference a policy version, and obligations describe extra enforcement duties. Treat absence of a rule as deny. Manage latency with careful caching and freshness with current-state lookups. Fail closed on every dependency failure. Test policies with synthetic inputs before publication.

## Standards Background

The PDP and PEP terminology comes from the XACML reference architecture published by OASIS. XACML also defines the policy repository, the policy administration point, and the policy information point. Later systems adopted the vocabulary even when they did not use XACML.

Open Policy Agent uses different names for some components but keeps the same split. Rego policies play the role of the policy repository. The OPA daemon is the decision point. Application middleware is the enforcement point. Data documents act as information points.

The split remains useful because the components change at different rates. Policies change often. Attribute sources change rarely. Enforcement code changes with application features. Separating them reduces coupling.

## Obligations in Detail

An obligation is an action the enforcement point must perform after a decision. Common obligations include:

- Write a detailed audit event.
- Require step-up authentication before the action.
- Mask fields in the response.
- Notify a data owner.
- Limit the action to a time window.

An advice is optional. The enforcement point may ignore it. Confusing advice with obligations creates enforcement gaps. Define the contract so that an unhandled obligation causes an error rather than a silent allow.

> [!warning]+ Unhandled obligations
>
> If a policy returns an obligation that the enforcement point does not understand, deny the request. Allowing it defeats the control.

## Deployment Considerations

A network decision point needs health checks, timeouts, and redundancy. Run several instances behind a load balancer. Set a short timeout and fail closed. Alert on a high rate of indeterminate decisions.

A local decision point needs a policy distribution mechanism. Use signed bundles with version numbers. Verify the signature before loading. Record the version in decisions.

Both designs benefit from canary rollout. Publish a policy change to one service or one tenant first. Watch denial rates. Roll back if the change behaves unexpectedly.

## Common Mistakes and Misconceptions

Mistake one: letting the PEP build attributes from client input. The PEP should collect trusted facts only.

Mistake two: treating `not-applicable` as allow. It means no rule covered the request.

Mistake three: caching decisions without a policy version. A cache entry from an old policy may survive an update.

Mistake four: placing business logic in the policy. Policies should decide, not perform work.

Mistake five: allowing a PEP to bypass the PDP for performance. This creates inconsistent decisions.

Mistake six: omitting the original subject in delegated calls. See [[23-Confused-Deputy]].

## Review Questions

1. What does each of PEP, PDP, PIP, and PAP do?
2. Why should the PEP fail closed when the PDP is unavailable?
3. What is the difference between an obligation and advice?
4. How does a policy version support audit?
5. What happens when no policy applies to a request?
6. Name two benefits and two costs of a network decision point.
7. Why should policy changes use canary rollout?

## Additional Practical Example: PIP with Bounded Cache

Purpose: add a short-lived attribute cache with explicit invalidation.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: standard library.

```python
# Synthetic PIP cache, no real credentials
import time


class CachedPIP:
    def __init__(self, store, ttl_seconds=5):
        self.store = store
        self.ttl = ttl_seconds
        self.cache = {}

    def roles_for(self, subject_id):
        now = time.monotonic()
        hit = self.cache.get(subject_id)
        if hit and hit[1] > now:
            return hit[0]
        roles = self.store.load_roles(subject_id)
        self.cache[subject_id] = (roles, now + self.ttl)
        return roles

    def invalidate(self, subject_id):
        self.cache.pop(subject_id, None)
```

Explanation: role lookups are cached for a short window. Purpose: reduce store load while limiting staleness.

Expected output: a role set.

Common errors: long time-to-live for privileged roles; forgetting invalidation after a role change.

Security considerations: call `invalidate` in the role-management flow.

Limitations: the cache is local to one process.

Testing: change the store, assert old roles persist within the window and new roles appear after expiry or invalidation.

## References

- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [Open Policy Agent Rego policy language](https://www.openpolicyagent.org/docs/latest/policy-language/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Policy-as-Code guidance](https://github.com/OWASP/CheatSheetSeries) — OWASP. Accessed 2026-11-27.
