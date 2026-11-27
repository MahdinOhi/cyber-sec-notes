---
title: Centralized vs Distributed Authorization
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - architecture
  - microservices
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Centralized vs Distributed Authorization

> [!info]+ Key idea
>
> Centralized authorization puts the decision in one service. Distributed authorization puts decisions in each service. Centralization gives consistency; distribution gives speed and independence. Most real systems use a hybrid.

## Introduction

An organization must decide where authorization lives. One option is a central service that answers every decision. Another option is to place decision logic inside each application. Both designs work, but they fail in different ways.

This note compares the two approaches and explains when each fits. It builds on [[06-Policy-Architecture-PDP-PEP]] and [[08-Policy-Engines]].

> [!note]+ Two axes
>
> "Centralized" can describe decision logic, policy storage, or enforcement. A system may store policy centrally but evaluate it locally. Name the axis when discussing design.

## Definitions

Centralized authorization means one logical decision point serves all protected resources. The decision may run in one service or in several instances of the same service. Enforcement still happens near each resource.

Distributed authorization means each service makes its own decisions using local logic and local or replicated data. There is no single decision authority at request time.

Hybrid authorization mixes the two. Global rules, such as tenant isolation, are evaluated centrally or through shared policy. Local rules, such as whether an invoice is editable in its current state, are evaluated inside the service.

## Centralized design

In a centralized design, every enforcement point sends a decision request to the policy decision point. The diagram shows the request path.

```mermaid
flowchart TD
  A["Client"] --> B["Service A with PEP"]
  A --> C["Service B with PEP"]
  A --> D["Service C with PEP"]
  B --> E["Central PDP cluster"]
  C --> E
  D --> E
  F["PAP and policy repository"] --> E
  G["PIP and attribute stores"] --> E
  E --> H["Decision returned to each PEP"]
```

Explanation: all services share one decision authority. Policy and attribute sources connect to the PDP. Each service keeps only a thin enforcement point.

### Benefits

1. Consistency. One rule applies everywhere.
2. Fast remediation. A policy fix updates all services at once.
3. Auditability. Decisions reference one policy version.
4. Lower duplication. Teams do not rewrite the same checks in several languages.
5. Global rules. Tenant isolation and separation of duties are easy to express once.

### Costs

1. Network latency on every decision.
2. Availability dependency. A PDP outage blocks protected requests.
3. Operational complexity. The PDP needs scaling, monitoring, and careful deployment.
4. Coupling. Services must agree on the decision request schema.

### Mitigations

- Cache decisions with a hash of the inputs and a short time-to-live.
- Run multiple PDP instances behind a load balancer.
- Fail closed with a clear error, and alert operators.
- Version the request schema and support old versions during rollout.
- Keep sensitive decisions on current state even when caches exist.

## Distributed design

In a distributed design, each service loads policy and evaluates locally. The diagram shows the contrast.

```mermaid
flowchart TD
  A["Client"] --> B["Service A with local PDP and PEP"]
  A --> C["Service B with local PDP and PEP"]
  A --> D["Service C with local PDP and PEP"]
  E["Policy distribution pipeline"] --> B
  E --> C
  E --> D
  F["Shared attribute data replicated locally"] --> B
  F --> C
  F --> D
```

Explanation: policy is published to each service. Decisions never leave the service. Enforcement and decision are local.

### Benefits

1. Low latency. No network call at decision time.
2. Independence. A policy engine outage in one service does not stop others.
3. Autonomy. Teams can add local rules without coordinating a central deployment.
4. Simpler request path. Fewer dependencies during a request.

### Costs

1. Drift. Services may run different policy versions.
2. Duplication. The same rule may be implemented several times.
3. Slower global fixes. Every service must receive the update.
4. Weaker audit. Decisions may be recorded in different formats.

### Mitigations

- Distribute signed policy bundles with version numbers.
- Record the policy version in every decision log.
- Add conformance tests that all services run against the same cases.
- Define a small set of mandatory global checks that no service may skip.

## Comparison table

| Dimension | Centralized | Distributed | Hybrid |
|---|---|---|---|
| Decision latency | Higher | Lower | Mixed |
| Consistency | High | Lower | High for global rules |
| Availability risk | Central dependency | Local only | Reduced |
| Policy update speed | Fast | Slower | Mixed |
| Audit uniformity | High | Lower | High if logs are standard |
| Operational burden | Higher | Lower per service | Moderate |
| Best fit | Many services, shared rules | Few services, distinct rules | Most enterprises |

## Choosing an approach

Use centralized authorization when:

- Many services enforce the same rule.
- Audit reproducibility matters.
- Policy changes often.
- Global rules such as tenant isolation dominate.

Use distributed authorization when:

- Services have genuinely different rules.
- Latency budgets are tight.
- A central dependency is unacceptable.
- The number of services is small and well controlled.

Use a hybrid when:

- Global rules exist alongside local business rules.
- You want central policy with local evaluation through signed bundles.
- Different risk levels justify different designs.

> [!important]+ Enforcement still belongs near the resource
>
> Centralizing decisions does not mean centralizing enforcement. A central service that also runs business logic becomes a bottleneck and a single point of failure. Keep enforcement points at each resource.

## Consistency problems in distributed designs

Drift is the main risk. Three common causes appear.

1. Different policy versions. Service A received an update; Service B did not. Detection: emit the policy version in logs and compare.
2. Different code. Two teams implemented the same rule with subtle differences. Detection: shared conformance tests.
3. Different attributes. Services read different stores or use different attribute names. Detection: a canonical context schema.

A conformance test suite is a practical defense. It contains synthetic requests with expected decisions. Every service runs the suite in continuous integration. See [[30-Authorization-Testing]].

## Centralization and blast radius

Centralization reduces the number of places to fix but increases the impact of one mistake. A bad rule in a central policy can deny every user or allow a dangerous action everywhere.

Controls for blast radius:

- Canary deployment of policy changes to one service or one tenant.
- Automated policy tests before publication.
- A break-glass path with strong logging for emergencies.
- Rollback to the previous policy version.
- Deny overrides for explicit security rules.

These controls mirror safe software deployment practices. Treat policy as code.

## Engineering example: shared conformance tests

Purpose: define one test suite that every service can run against its local decision function.

Prerequisites: Python test runner and a decision function exposed by each service.

Dependencies: none beyond the standard library.

Installation: place the suite in a shared package imported by each service.

```python
# Synthetic conformance cases shared by all services
CASES = [
    {
        "name": "same tenant reader allowed",
        "input": {
            "tenant": "north", "object_tenant": "north",
            "roles": ["reader"], "action": "document.read",
        },
        "expected": "permit",
    },
    {
        "name": "cross tenant denied",
        "input": {
            "tenant": "south", "object_tenant": "north",
            "roles": ["reader"], "action": "document.read",
        },
        "expected": "deny",
    },
    {
        "name": "unknown action denied",
        "input": {
            "tenant": "north", "object_tenant": "north",
            "roles": ["reader"], "action": "document.export",
        },
        "expected": "deny",
    },
]


def run_conformance(decide):
    """Run shared cases against a service-specific decision function."""
    failures = []
    for case in CASES:
        actual = decide(case["input"])
        if actual != case["expected"]:
            failures.append((case["name"], actual, case["expected"]))
    return failures
```

Explanation: `decide` is supplied by the service under test. `run_conformance` returns a list of failures. An empty list means the service agrees with the shared rules.

Expected output format: a list of tuples. The test runner asserts the list is empty.

Common errors: passing client-supplied values into `decide`; implementing a service-specific bypass for one case.

Security considerations: keep cases synthetic. Do not include production identifiers or real attributes.

Limitations: the shared suite covers global rules only. Each service adds its own local tests.

## Engineering example: cache with input hash

Purpose: reduce centralized decision latency without accepting stale permissions blindly.

Prerequisites: Python with standard library.

Dependencies: none.

```python
# Synthetic decision cache, no real credentials
import hashlib
import time


class DecisionCache:
    def __init__(self, ttl_seconds=5):
        self.ttl = ttl_seconds
        self.entries = {}

    def _key(self, decision_request):
        blob = repr(sorted(decision_request.items())).encode("utf-8")
        return hashlib.sha256(blob).hexdigest()

    def get_or_fetch(self, decision_request, fetch):
        key = self._key(decision_request)
        now = time.monotonic()
        hit = self.entries.get(key)
        if hit and hit[1] > now:
            return hit[0]
        decision = fetch(decision_request)
        self.entries[key] = (decision, now + self.ttl)
        return decision
```

Explanation: the cache key is a hash of the sorted request fields. The entry stores the decision and an expiry time from a monotonic clock. A miss calls `fetch`, which contacts the PDP.

Expected output: the decision string from cache or from the PDP.

Common errors: using a long time-to-live for sensitive actions; hashing mutable objects without sorting; caching decisions without their input hash.

Security considerations: keep the time-to-live short for privileged actions. Invalidate the cache when policies change. Do not cache decisions that depend on rapidly changing risk scores.

Limitations: this in-memory cache is per process. It does not coordinate invalidation across instances.

Testing: call `get_or_fetch` twice with the same synthetic request and a counting `fetch`. Assert `fetch` runs once. Advance time or set a tiny time-to-live and assert a second call fetches again.

## Summary

Centralized authorization gives consistency and fast policy updates at the cost of latency and a shared dependency. Distributed authorization gives low latency and independence at the cost of drift and duplicated logic. A hybrid is common: central global rules with local business rules. Keep enforcement near the resource in every design. Mitigate centralization with caching and redundancy. Mitigate distribution with signed policy bundles, version logs, and shared conformance tests. Treat policy as code and test it everywhere.

## Historical Background

Early applications were monolithic. Authorization lived inside the application and there was no architectural choice to make. Microservices changed this. Each service needed decisions, and teams had to decide whether to share one authority or let each service decide locally.

Centralized designs grew from the policy-server pattern. Distributed designs grew from locally evaluated policy files. Hybrid designs appeared when organizations wanted global rules without a network dependency at decision time.

## Failure Modes Compared

Centralized systems fail as a shared dependency. If the decision service is unavailable, every protected request is affected. Mitigations include redundancy, caching, and fail-closed responses.

Distributed systems fail through drift. One service runs an old policy or a different implementation. Detecting drift requires version logs and conformance tests.

Hybrid systems fail at the boundary between global and local rules. If the two disagree, the result depends on undocumented precedence. Define deny overrides across both layers.

> [!important+] Blast radius
>
> A centralized mistake affects every service. A distributed mistake affects one service but may persist unnoticed. Both need testing, with different emphasis.

## Operational Considerations

A centralized decision point needs capacity planning. Measure decision rate, latency, and attribute lookup volume. Add caching where safe. Monitor the ratio of indeterminate decisions.

A distributed design needs a policy distribution pipeline. Sign bundles. Verify signatures. Track which version each service runs. Roll out gradually.

Both designs need a route inventory. A new endpoint that skips enforcement is a finding regardless of architecture.

## Common Mistakes and Misconceptions

Mistake one: assuming centralization eliminates local checks. Enforcement still belongs near the resource.

Mistake two: caching decisions for minutes to save a network call. Stale decisions outlive revocation.

Mistake three: letting each service invent its own attribute names. Use a canonical schema.

Mistake four: failing open when the central service is down.

Mistake five: skipping conformance tests because policy is shared. Shared policy does not guarantee shared interpretation.

## Review Questions

1. What three things can be centralized in authorization?
2. Which failure mode is most characteristic of centralized designs?
3. Which failure mode is most characteristic of distributed designs?
4. Why is a hybrid design common?
5. How do signed policy bundles reduce drift?
6. What should a PEP do when the PDP times out?

## Additional Practical Example: Policy Version Report

```python
# Synthetic version report, no real credentials
def services_behind(current_version, reported_versions):
    return {
        service: version
        for service, version in reported_versions.items()
        if version != current_version
    }
```

Explanation: the function lists services not running the current version.

Expected output: a dictionary of service names to versions.

Testing: provide three synthetic services with one stale version and assert it is returned.

## References

- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
