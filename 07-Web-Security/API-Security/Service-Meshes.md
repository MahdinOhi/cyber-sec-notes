---
title: "Service Meshes"
aliases:
  - Service Mesh
tags:
  - web-security
  - api-security
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Service Meshes

> [!info]+ Key idea
>
> A service mesh is an infrastructure layer that handles communication between services. It provides mutual TLS, service identity, traffic policy, and telemetry without changing application code. It secures east-west traffic that an API gateway does not see.

## 1. Fundamentals

### What the mesh adds

In a microservice system, service A calls service B over the network. Without a mesh, each service implements its own TLS, retries, timeouts, and identity checks. A mesh moves those concerns into small proxy processes deployed beside each service. The application talks to its local proxy, and the proxies handle the connection.

The control plane configures all proxies. The data plane is the set of proxies that carry traffic. This split lets an operator define a policy once, such as "only the orders service may call the payments service", and have it enforced everywhere.

### Why it matters for API security

An API gateway sits at the edge. It authenticates external clients and applies public-facing policy. Once a request reaches the internal network, the services talk among themselves. Those internal calls often carry the same sensitive data and privileged operations. A compromised service can call other services freely unless policy restricts it. A mesh provides identity and policy for those calls.

The mesh does not replace object level authorization or field level policy. It answers "which workload may call which service", not "which user may read which record". See [[Service-to-Service-Authorization]] for the latter.

### Simple examples

1. A mesh issues a workload identity to each service and requires mutual TLS on every call.
2. A policy allows the web frontend to call orders but denies it direct access to the database service.
3. A retry policy limits attempts so a failed call does not create duplicate orders.
4. Telemetry records which service called which endpoint with a shared trace identifier.
5. A compromised service tries to call payments and is denied by policy.

> [!warning]+ A mesh is not a boundary for user identity
>
> Workload identity proves which service is calling. It does not prove which user initiated the request. Propagate a validated user context separately and never let a service assert an arbitrary identity.

### Terminology

| Term | Meaning |
|---|---|
| Sidecar | A proxy process deployed next to an application container. |
| Control plane | The component that distributes configuration to proxies. |
| Data plane | The proxies that carry traffic. |
| Workload identity | A cryptographic identity assigned to a service instance. |
| mTLS | Mutual TLS, where both sides present certificates. See [[Mutual-TLS]]. |
| Service discovery | Finding the network address of a service instance. |

## 2. Technical Internals

### Traffic flow

The application makes a local HTTP call. The sidecar intercepts it, discovers the destination, establishes mutual TLS with the destination sidecar, and forwards the request. The destination sidecar verifies the client certificate, checks policy, and forwards to the local application. Both sides record telemetry.

```mermaid
flowchart TD
  A["Service A application"] --> SA["Sidecar A"]
  SA --> M["Mutual TLS handshake"]
  M --> SB["Sidecar B"]
  SB --> P{"Policy allows call?"}
  P -- "No" --> F["Deny and log"]
  P -- "Yes" --> B["Service B application"]
  B --> R["Response through sidecars"]
```

The diagram shows the policy decision at the destination sidecar. Placing it there means a call is stopped even if the caller bypassed its own sidecar.

### Identity issuance

A mesh certificate authority issues short-lived certificates to workloads based on their platform identity. The certificate subject encodes the service name, namespace, and sometimes the environment. Policy rules refer to those identities. Short lifetimes reduce the value of a stolen certificate. Rotation is automatic, which removes a common operational failure.

### Policy model

A typical mesh policy has three parts: a source workload selector, a destination and port, and an action such as allow or deny. An allow-by-default mesh lets everything through; a deny-by-default mesh requires explicit rules. Deny by default is safer but needs a discovery phase to avoid breaking legitimate calls. Start in log-only mode, record actual calls, then write rules and switch to enforcement.

```yaml
# Local illustration of a mesh authorization policy
apiVersion: security.lab.local/v1
kind: AuthorizationPolicy
spec:
  source: "serviceaccount://orders"
  destination: "service://payments"
  ports: [8443]
  action: ALLOW
```

This block describes one allow rule from orders to payments on one port. The identifiers are lab-only. Expected behaviour is that other services are denied. Real mesh products use their own API versions and fields; validate against the installed version.

### Observability and tracing

Each sidecar records source identity, destination, method, status, and latency. A trace identifier generated at the edge is propagated through every hop, so a single client request can be followed across services. See [[Distributed-Tracing]]. This visibility is often the first practical benefit teams see, before policy enforcement.

## 3. Security Analysis

### Root causes of mesh failures

1. Allow-by-default policy, so a compromised service can call anything.
2. Workload identity not tied to platform identity, allowing impersonation.
3. Plain HTTP permitted between sidecars.
4. No egress policy, so a compromised workload can call external destinations.
5. Application trusting a user identity header that any workload can set.
6. Policy drift as services are added without rules.

### Prerequisites

An attacker needs a foothold in one workload. That may come from a vulnerable endpoint, a leaked credential, or a malicious dependency. The mesh limits lateral movement only if policy is strict.

### Exploitation mechanism

The attacker uses the compromised workload to call other services. With allow-by-default policy, calls to databases, administration endpoints, and payment services succeed. The attacker may also set identity headers to escalate privileges in a downstream service.

### Impact

Impact includes lateral movement, access to other tenants' data, unauthorised privileged operations, and exfiltration through unrestricted egress. A strict mesh can reduce a serious compromise to a contained incident.

### Detection and prevention

Use deny-by-default policy after a discovery phase. Require mutual TLS for all sidecar traffic. Bind workload identity to platform identity. Apply egress policy. Never trust a user identity header that a peer workload can set; sign it or validate it centrally. Monitor denied calls as a signal of scanning. See [[Mutual-TLS]] and [[Service-to-Service-Authorization]].

## 4. Practical Implementation

### Local lab setup

A full mesh needs a container platform. For a single-machine lab, two local services can simulate the pattern with client certificates.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn service_a:app --host 127.0.0.1 --port 9001
uvicorn service_b:app --host 127.0.0.1 --port 9002
```

Run each command in a separate terminal. The services use locally generated certificates. Expected output is two startup lines, which are illustrative.

### Testing identity enforcement

```bash
curl -s -i --cacert lab-ca.pem --cert lab-client.pem \
  --key lab-client.key "https://127.0.0.1:9002/api/internal"
```

The flags supply a local certificate authority and a client certificate. Without a valid client certificate the connection is rejected. With one that has the wrong identity, policy rejects the call. These are illustrative lab outcomes, not captured output. Generate all certificates locally; never use production material.

### A Python call check

```python
import requests

r = requests.get("https://127.0.0.1:9002/api/internal",
                 cert=("lab-client.pem", "lab-client.key"),
                 verify="lab-ca.pem", timeout=5)
print(r.status_code)
```

This script calls the local service with a client certificate. Install `requests` first. A policy that allows the identity returns `200`; another identity is denied. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### Multi-cluster and federation

A mesh may span several clusters. Identity must remain meaningful across them, and a trust bundle allows sidecars in different clusters to verify each other's certificates. Policy should refer to identities rather than addresses, because addresses change. A compromise in one cluster should not grant identity in another.

### Relationship to gateways

The gateway protects north-south traffic, and the mesh protects east-west traffic. Both should use the same identity model where possible. A token validated at the gateway can be exchanged for a short-lived internal credential or propagated as a signed assertion. See [[Microservice-Authentication]].

### Trade-offs

A mesh adds proxies, latency, and operational complexity. The security gain is centralised identity and policy for internal traffic. Teams with a few services may achieve similar results with network policies and application middleware. The mesh earns its cost when service count and heterogeneity make per-service controls impractical.

> [!note]+ What was not tested
>
> The YAML and commands are lab illustrations written for this note. They were not executed. Mesh APIs differ between products.

### Applied context

This section applies the ideas above to service meshes. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses east west identity and policy, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

A useful way to fix the ideas in this note is to build a tiny end to end scenario. Start two dummy principals on the loopback mock and give each one a small object. Walk the scenario once with the correct principal and observe the expected result. Then walk it again with the other principal and observe the difference. The contrast is the lesson: a control is real only when the wrong principal is denied.

Write down each step before you send it. Record the request method, the path, the headers that carry identity, and the body. After each request, check the stored state as well as the status code. A response can be polite while a change still happened. This habit of checking state separates a careful test from a quick probe.

Repeat the scenario after you apply a fix. The same two requests should now produce different results. Keep both recordings as a regression pair. Future changes can then be compared against a known good and a known bad case, which makes review faster and less subjective.

### What the client controls

It helps to separate values the client controls from values the server owns. The client controls the document or request body, the headers it sends, the query string, the chosen method, and the order of operations. The server owns the schema, the policy, the identity derived from a validated credential, and the state stored in the database. Security failures appear when a server-owned decision is moved into the client or derived from a client-controlled value.

A frontend may hide a button, omit a field, or validate a number before sending it. None of that is a security control. An attacker does not use that frontend. They send requests directly. Every rule that matters must be enforced again on the server, using a principal that the client cannot choose.

When you review a feature, list the client-controlled values first. For each one, ask where the server validates it and which decision depends on it. A value that reaches a database query, a redirect, an outbound request, or a response field without a clear check is a candidate finding. This simple inventory of inputs and decisions catches more issues than a checklist of attack names.

### Common mistakes in review

Several mistakes appear again and again. The first is confusing a valid request with an allowed request. A document that passes validation is merely well formed. It may still ask for a privileged operation or another user's object. The second is applying a check to one method or one version and assuming it covers the rest. Attackers enumerate methods and versions precisely because controls are uneven.

The third mistake is trusting a header that a proxy is expected to set. If the application cannot prove the header came from the proxy, a client can set it. The fourth is using a denylist of forbidden values where an allowlist of permitted values is needed. A denylist fails when a new sensitive field or path appears. An allowlist fails safely because an unknown value is rejected.

The fifth mistake is returning detailed errors during development and forgetting to change them for production. A stack trace is useful to a developer and useful to an attacker. A stable error code plus a request id gives the developer what they need without giving away implementation details. Each of these mistakes is inexpensive to avoid when it is named explicitly in review.

### Operational checklist

A short checklist keeps the topic practical. Identify the owner of the control and the date it was last reviewed. Confirm that the behaviour in production matches the behaviour in the test environment. Verify that anonymous, low privilege, and high privilege principals produce the expected decisions. Check that errors are generic internally detailed, with a request id that joins the two.

Confirm that limits exist where work or cost is created, and that they fail closed for authenticated clients. Confirm that logs record the decision without recording secrets. Confirm that the deployed schema or route table matches the approved artifact. Finally, confirm that a regression test exists for each defect that was found previously.

Each line needs evidence, not a verbal assurance. A screenshot with a redacted token, a test output, or a configuration export is enough. Keeping the evidence next to the checklist turns it into an audit trail rather than a form.

### How this fails in production

In production the failure is rarely dramatic. A setting is copied from a development file. A new field is added to a shared model and appears in responses. A route is added to a test group and inherits no policy. A limit is relaxed during an incident and never restored. Each change is small and reasonable in isolation. Together they create an exposed endpoint.

Detection is hard because the system still works. Legitimate traffic succeeds, logs look normal, and no alert fires. The difference only appears when a caller does something unusual. That is why regression tests and configuration diffs matter more than watching a dashboard for errors.

When an incident does happen, the first question is which layer failed to make a decision. Answering that precisely leads to a fix in the right place. A vague answer leads to a broad change that may break other features and leave the real gap open.

### Verification and regression tests

A fix is complete only when a test proves the wrong case fails and the right case still succeeds. Keep both cases in the suite. The right case protects against an overzealous fix that blocks legitimate users. The wrong case protects against a regression that reopens the gap.

Make the test independent of incidental details. Use a stable dummy object and a stable principal. Avoid depending on timestamps, identifiers generated at random, or the order in which tests run. A flaky security test gets ignored, and an ignored test is worse than none.

Report the result as a decision table rather than a pass count. A table shows which principal did what to which object and what happened. A reviewer can read a decision table and agree or disagree with each expectation. A pass count hides the expectations and makes review impossible.

### Connecting the five depth levels

The fundamentals explain what the control is and why it exists. The internals show where the decision is made in the request path. The security analysis names the failure modes and the impact. The practical section shows how to reproduce and correct the issue on a local mock. The advanced section places the control in a larger system where identity, policy, and telemetry cross many boundaries.

A reader who learns only the fundamentals can repeat definitions but cannot fix a real defect. A reader who learns only the commands can reproduce a lab case but cannot explain why it works. Moving through all five levels is what turns a topic into usable knowledge.

When you revisit this note later, start from the internals section. Trace one request through the diagram and name each decision. If you can do that from memory, the practical examples will make sense without being reread.

### Questions for a threat model

Who can call this operation, and how is that identity established? What values does the caller supply, and which of those values name a server side object? Which of those objects can be shared, inherited, or delegated? What happens if the caller supplies an identifier for an object owned by someone else? What happens if the caller repeats the operation many times?

Where does the request cross a trust boundary, and which component makes the decision at that boundary? Can the decision be reached through another route, another method, another version, or another hostname? Is the decision recorded, and can an investigator reconstruct it later?

Answer these questions for a new feature before implementation. The answers become a small design record. During review, compare the record with the code. A mismatch is a finding that is much cheaper to fix at design time than after release.

### Evidence and reporting

A finding is only useful if another engineer can reproduce it. Record the exact request, the principal role, the expected decision, the observed decision, and the state change. Redact tokens and personal data before saving. Give the evidence an identifier so the report can refer to it without repeating sensitive values.

Distinguish a confirmed defect from an observation. An undocumented endpoint is an observation until you show what happens when it is called. A verbose error is an observation until you show which internal detail it reveals. A report that mixes observations with confirmed defects loses credibility.

Include the fix and a regression test in the finding. The fix names the layer where the decision belongs. The test proves the wrong case fails. A report without these two items leaves the reader to do the hardest part of the work again.

### Change management

Most defects arrive through ordinary changes. A new field, a new route, a new client, or a new dependency changes the attack surface without anyone deciding that security should change. Attach a short security question to each change: does this add a request value, a reachable object, a new principal, or a new outbound call?

If the answer is yes, name the decision that covers it. A decision with no owner is a gap. Add the case to the test suite before the change lands. A generated suite does this automatically; a manual suite needs a reviewer to remember.

Review the removal side too. When a credential, version, or route is retired, confirm that it stopped serving traffic. A retirement that only changes documentation leaves the old path live. This is one of the most common sources of long lived exposure.

### Relationship to adjacent controls

This topic does not stand alone. Authentication establishes the principal; authorization uses it. Validation shapes the input; error handling shapes the output. Rate limiting bounds the volume; logging records the decision. A gateway applies some checks, a service applies others, and a mesh applies a third set. Each is a piece of one request path.

When a control fails, check the adjacent ones before assuming the whole design is wrong. A missing ownership check is not fixed by a better token. A verbose error is not fixed by a stricter schema. Naming the exact failed control keeps the remedy small and testable.

Use the links in this note to follow the request into the next layer. Reading two or three adjacent notes in sequence builds a mental model that no single note can provide. The model is the goal, not a collection of definitions.

## References

- [Istio documentation — Security](https://istio.io/latest/docs/concepts/security/) — Istio. Accessed 2026-11-26.
- [Envoy Proxy documentation](https://www.envoyproxy.io/docs/envoy/latest/) — Envoy. Accessed 2026-11-26.
- [CNCF — Service mesh](https://www.cncf.io/projects/) — Cloud Native Computing Foundation. Accessed 2026-11-26.
- [SPIFFE specification](https://spiffe.io/docs/latest/spiffe-about/overview/) — SPIFFE. Accessed 2026-11-26.
- [NIST SP 800-207 — Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST. 2020. Accessed 2026-11-26.
- [CWE-290: Authentication Bypass by Spoofing](https://cwe.mitre.org/data/definitions/290.html) — MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. 2023. Accessed 2026-11-26.
- [Linkerd documentation — Security](https://linkerd.io/2/features/security/) — Linkerd. Accessed 2026-11-26.
