---
title: "API9:2023 Improper Inventory Management"
aliases:
  - Improper Inventory Management
  - API Inventory Failures
tags:
  - web-security
  - api-security
  - owasp-api-top-10
  - inventory
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API9:2023 Improper Inventory Management

> [!info]+ Key idea
>
> Improper Inventory Management means the organisation does not know which APIs it exposes, which versions are live, which environments are reachable, or who owns them. Unknown endpoints and deprecated versions escape security controls. OWASP ranks this as API9 in the 2023 API Security Top 10.

## 1. Fundamentals

### What an API inventory is

An API inventory is a maintained list of every API the organisation exposes. For each entry it records the host, the paths, the versions, the environment, the owner, the authentication method, the data classification, the deployment date, and the retirement date. It also records the entry points that are not obvious: mobile backends, partner endpoints, internal services reachable from outside, and endpoints created by a feature flag.

The official OWASP description says APIs tend to expose more endpoints than traditional web applications, so proper and updated documentation is highly important. It also names an inventory of hosts and deployed versions as a way to mitigate deprecated versions and exposed debug endpoints.

The word "inventory" is deliberately mundane. This is not a novel attack. It is bookkeeping, and the absence of bookkeeping is what makes the other categories harder to fix. You cannot patch, test, or monitor an endpoint you do not know exists.

### Shadow, zombie, and orphan APIs

Practitioners use several terms for unknown APIs:

- Shadow API: an endpoint that exists but is not in the official inventory. It may be deployed by a team without central review.
- Zombie API: an API that was deprecated but remains reachable.
- Orphan API: an API whose owner left the team or whose project was cancelled.
- Dark API: an endpoint that is undocumented and unmonitored, often discovered only after an incident.

All four have the same property: no one is watching them. A security control applied to the documented API set does not reach them. A penetration test scoped to the inventory misses them. An attacker who finds one has an unguarded path into the system.

### Simple examples

1. Version 1 of an API lacks rate limiting and remains reachable at `/v1`. The current version 3 has limits.
2. A staging deployment uses production data and has debug mode enabled. Its hostname is guessed from a naming pattern.
3. A mobile application calls an endpoint that the web documentation does not list.
4. A partner integration deploys a callback endpoint that nobody in the main team owns.
5. A temporary migration endpoint is left running after the migration finishes.

> [!note]+ Related note
>
> [[API-Inventory-and-Shadow-APIs]] covers the architecture and tooling for inventory systems. This note explains the category and its security consequences. [[API-Discovery]] and [[Endpoint-Enumeration]] cover the tester's side.

### Terminology

| Term | Meaning |
|---|---|
| Versioning | Publishing multiple interface versions at the same time. |
| Deprecation | Announcing that a version will be removed on a defined date. |
| Sunset | The date when a version stops serving traffic. |
| Attack surface | The set of entry points an attacker can reach. |
| Owner | The person or team responsible for an API's security and lifecycle. |
| OpenAPI | A machine-readable description of a REST API. See [[OpenAPI-Specifications]]. |

## 2. Technical Internals

### What the inventory stores

A useful inventory is not a spreadsheet that someone updates by hand once a year. It is generated from deployment metadata and traffic. The record for one API should include:

| Field | Why it matters |
|---|---|
| Host and base path | Defines reachability |
| Environment | Separates production from test and staging |
| Version and status | Identifies deprecated or zombie versions |
| Owner and team | Determines who fixes a finding |
| Authentication method | Guides testing and monitoring |
| Data classification | Sets the required controls |
| OpenAPI or schema reference | Enables automated testing |
| First seen and last seen | Detects drift and forgotten deployments |
| Sunset date | Drives retirement |

The last two fields are the ones most often missing. Without them, nobody notices that an endpoint kept running for eighteen months after its sunset date.

### Discovery sources

An inventory is built by combining several sources:

1. Deployment manifests and infrastructure definitions.
2. API gateway routes and logs.
3. Web application firewall logs.
4. DNS records and certificate transparency data.
5. Source code scanning for route declarations.
6. Client applications, including mobile binaries and JavaScript bundles.
7. Network traffic observation.
8. Manual declarations by team owners.

No source is complete. Gateway logs miss routes that bypass the gateway. Source scanning misses endpoints created dynamically. Traffic observation misses endpoints nobody has called yet. Combining sources gives coverage, and disagreements between sources are themselves findings.

### Inventory data flow diagram

```mermaid
flowchart TD
  D["Deployment manifests"] --> I["Inventory builder"]
  G["Gateway route table"] --> I
  S["Source code route scan"] --> I
  N["Observed network traffic"] --> I
  I --> C["Compare with declared inventory"]
  C --> X{"Undeclared endpoint found?"}
  X -- "Yes" --> A["Create finding and assign owner"]
  X -- "No" --> U["Update last seen timestamps"]
```

The diagram shows inventory as a comparison process, not a document. New endpoints are detected because observed reality is compared with declared reality. A static list cannot do this.

### Versioning and compatibility

Teams keep old versions because clients depend on them. That decision is reasonable when the old version receives the same security updates as the current one. It becomes dangerous when a fix is applied only to the newest version. An attacker compares the two and uses the weaker one.

The safe pattern is to implement security controls in shared middleware and data layers so all versions inherit them. A version may change response shape, but it must not change the authorization model, the rate limits, or the validation strictness. When a version must be retired, the sunset is enforced at the gateway with a clear error and a documented migration path.

### Environments and data

A staging environment configured with production data is part of the production attack surface if it is reachable. Teams often apply weaker authentication to staging, which makes it an attractive target. The inventory must record which environments hold real data and which are reachable from outside the corporate network. Test data policy is a security control: production data should not be copied to a lower environment without approval and masking.

## 3. Security Analysis

### Root cause

The root cause is a gap between what is deployed and what is known. The gap grows because deployment is easy and inventory is manual. Microservices, serverless functions, and independent team pipelines accelerate the gap.

### Prerequisites

An attacker needs a way to discover unknown endpoints. Naming patterns, DNS records, certificate transparency logs, source repositories, mobile applications, and error messages all help. Port scanning and path wordlists are common. A forgotten endpoint does not need to be cleverly hidden; it only needs to be absent from the defender's list.

### Exploitation mechanism

The attacker enumerates hosts and paths, then tests the discovered endpoints for weak controls. A deprecated version may lack an authorization fix. A debug endpoint may expose configuration. A staging host may accept a default credential. The attacker then uses the weaker entry point to reach the same data as the protected API.

### Impact

Impact depends on the forgotten endpoint. Known outcomes include data exposure through an old version, administrative access through a debug console, bypass of rate limits through a parallel host, and financial loss from an unmetered paid endpoint. Because the endpoint is unmonitored, the incident may last a long time before detection.

### Detection

Detection has two sides. Defenders compare inventory sources continuously and alert on undeclared routes. Testers enumerate from outside and report anything the inventory did not predict. A useful metric is the ratio of discovered endpoints to declared endpoints; a high ratio is a governance finding. See [[API-Discovery]] and [[Endpoint-Enumeration]].

### Prevention and mitigation

1. Generate the inventory from deployment metadata automatically.
2. Assign an owner and a sunset date to every API at creation time.
3. Apply shared security controls so every version inherits fixes.
4. Enforce sunset dates at the gateway and remove routes, not just documentation.
5. Restrict non-production environments to internal networks and never copy production data without approval.
6. Scan client applications for endpoint addresses and feed them into the inventory.
7. Monitor traffic to undeclared paths and alert.
8. Include the inventory in incident response so an unknown host can be assessed quickly.

> [!warning]+ Removing documentation does not remove an endpoint
>
> Deleting a page from the developer portal changes nothing on the network. The route must be removed from the gateway and the application, and traffic must be verified to stop.

### Common mistakes

- Treating the API gateway route table as the complete inventory.
- Keeping deprecated versions indefinitely with no security owner.
- Allowing teams to deploy directly to a public hostname without registration.
- Ignoring mobile and partner endpoints.
- Recording the API but not the environments where it runs.

## 4. Practical Implementation

### Local lab setup

Build a loopback lab with two versions of a mock API, `/v1` and `/v2`, both served on port 8000. Version 1 intentionally omits a rate limit.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

The mock includes a declared inventory file listing only `/v2`. Expected output is a local startup line, which is illustrative. All data is dummy.

### Enumerating versions in the lab

```bash
for v in v1 v2 v3; do
  curl -s -o /dev/null -w "$v %{http_code}\n" \
    "http://127.0.0.1:8000/api/$v/health"
done
```

The loop probes three plausible version prefixes and prints a status for each. `-o /dev/null` discards the body and `-w` formats the output. In the lab, `v1` and `v2` return `200` while `v3` returns `404`. This is an illustrative expectation, not captured output. The point is that `/v1` exists even though the declared inventory lists only `/v2`.

### A comparison script

```python
import requests

DECLARED = ["/api/v2/health"]
PROBED = ["/api/v1/health", "/api/v2/health", "/api/v3/health"]

for path in PROBED:
    r = requests.get("http://127.0.0.1:8000" + path, timeout=5)
    state = "declared" if path in DECLARED else "undeclared"
    print(path, r.status_code, state)
```

This script compares a declared list with probed paths on the loopback mock. Install `requests` first. A `200` on an undeclared path is an inventory gap. Printed lines are expected classes, not captured output. Keep the target local.

### OpenAPI as a source of truth

Each API version should publish a machine-readable OpenAPI document. A pipeline fetches those documents from every host in the inventory and diffs them against the previous week. New paths appear as changes for review. The same documents drive contract tests in [[OpenAPI-Based-Testing]] and [[API-Schema-Testing]]. A diff is far easier to review than a manual list.

## 5. Advanced Topics

### Continuous attack surface management

Mature organisations treat discovery as a continuous process rather than a project. Crawlers run daily, certificates are monitored, and cloud APIs are queried for new public addresses. Findings flow into a tracker with an owner and a due date. The goal is not a perfect list at one moment but a short gap between deployment and registration.

### Serverless and ephemeral endpoints

Serverless functions may exist for minutes and have unique URLs. A static inventory cannot track them. The control moves to the deployment platform: every function must be created through a pipeline that registers it, and the platform must deny public invocation for functions without a registration tag. Traffic logs then confirm that no untagged function received external requests.

### Inventory in incident response

During an incident, responders need to know every place the affected data could be served. An inventory with data classification answers that question quickly. Without it, responders enumerate from scratch while an attacker still has access. This is the practical reason to include data classification, not only hostnames.

### Relationship to other categories

An unknown endpoint often carries several other defects: missing authentication, verbose errors, or no rate limit. Report the inventory gap separately because the remedy is different. Fixing the endpoint's configuration does not fix the process that allowed it to exist unseen. See [[API8-2023-Security-Misconfiguration]] and [[API-Versioning-Risks]].

> [!note]+ What was not tested
>
> The lab commands and script were written for this note and were not executed. Paths and statuses are illustrative. Real discovery depends on naming conventions and deployment topology.

### The attacker's discovery playbook

Understanding how unknown endpoints are found makes the inventory control concrete. An assessment begins with passive sources. Certificate transparency records list hostnames for which certificates were issued, including hostnames the organisation never advertised. Passively observed DNS data reveals subdomains such as `api-staging`, `internal-api`, and `v1-api`. Search engines index developer documentation and error pages that mention paths. Public source repositories sometimes contain configuration files with base addresses.

Active discovery follows. The tester resolves the discovered hostnames, checks which ports answer, and sends a small set of common path probes such as `/health`, `/api/v1`, `/swagger.json`, `/openapi.json`, `/graphql`, and `/actuator`. A response from any of these expands the map. The tester then reads any published schema and enumerates every path and method. Mobile applications are particularly valuable because they contain the full address of endpoints that never appear in public documentation.

The defender can replay the same playbook against their own estate. Anything an outsider can find that is absent from the internal inventory is a gap. Repeating the exercise on a schedule produces a trend line rather than a snapshot.

### Measuring inventory health

A few metrics reveal whether the inventory process works. Coverage is the percentage of observed endpoints that have an owner, an environment, and a data classification. Freshness is the time between a deployment and its appearance in the inventory. Staleness is the number of entries whose last-seen timestamp is older than an agreed threshold. Sunset compliance is the percentage of deprecated versions actually removed by their sunset date.

A low coverage score means teams are deploying without registration. A slow freshness score means discovery runs too rarely. A high staleness score means zombie APIs are accumulating. A low sunset compliance score means deprecation announcements are not enforced. Each metric points to a different process fix, which is more useful than a single overall grade.

Metrics also support incident response. If an incident involves a hostname, the responder can query the inventory for its owner and data classification in seconds. If the hostname is absent, the responder knows immediately that the gap is part of the incident and that the blast radius may be larger than the first finding.

### Governance and responsibility

An inventory is a governance artifact with a technical implementation. Someone must own the process, define the required fields, set the service level for registration, and review exceptions. Teams that deploy outside the process need a simple path to register an endpoint; if registration is painful, they will skip it. Automating registration from the deployment pipeline makes the easy path the compliant path. Exceptions should expire automatically so a temporary approval does not become permanent.

A useful governance rule is that an endpoint without an owner is shut down rather than tolerated. That rule sounds harsh but it gives teams a strong reason to register. A softer alternative is to route traffic from unregistered hosts to a quarantine network where the owner must identify the service before it is exposed. Both approaches turn inventory from a reporting exercise into an access decision.

### Why documentation alone is not an inventory

Teams sometimes treat a developer portal as the inventory. A portal is a publication, not a record of reality. It may omit internal endpoints, lag behind deployments, and contain entries for services that no longer exist. An inventory is derived from what runs, while documentation is written for readers. The two should be connected: the inventory generates the portal from the current schemas, so a change in deployment updates both. When a portal is maintained by hand, the difference between the two grows every week.

The same distinction applies to the OpenAPI document. A file in a repository describes an intention. A document served by the running service describes what is actually deployed. Fetching the live document from each inventory host and comparing it with the repository version detects drift. A service that fails to serve a valid document is itself a finding, because the absence of a schema prevents automated testing. See [[API-Schema-Testing]] and [[OpenAPI-Based-Testing]].

### A note on third-party and acquired systems

Inventory gaps often appear after an acquisition or when a third party operates an API on the organisation's behalf. Those systems may not use the standard deployment pipeline, so automatic registration misses them. A contractual requirement to provide an endpoint list, combined with external discovery, closes most of the gap. Treat the list as untrusted until discovery confirms it. An acquired service with weak controls should be placed behind a gateway that applies the organisation's baseline while it is being modernised. The gateway also records traffic that the acquired system may not log itself.

### Applied context

This section applies the ideas above to Improper Inventory Management. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses endpoint inventory and version lifecycle, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

A useful way to fix the ideas in this note is to build a tiny end to end scenario. Start two dummy principals on the loopback mock and give each one a small object. Walk the scenario once with the correct principal and observe the expected result. Then walk it again with the other principal and observe the difference. The contrast is the lesson: a control is real only when the wrong principal is denied.

Write down each step before you send it. Record the request method, the path, the headers that carry identity, and the body. After each request, check the stored state as well as the status code. A response can be polite while a change still happened. This habit of checking state separates a careful test from a quick probe.

Repeat the scenario after you apply a fix. The same two requests should now produce different results. Keep both recordings as a regression pair. Future changes can then be compared against a known good and a known bad case, which makes review faster and less subjective.

### What the client controls

It helps to separate values the client controls from values the server owns. The client controls the document or request body, the headers it sends, the query string, the chosen method, and the order of operations. The server owns the schema, the policy, the identity derived from a validated credential, and the state stored in the database. Security failures appear when a server-owned decision is moved into the client or derived from a client-controlled value.

A frontend may hide a button, omit a field, or validate a number before sending it. None of that is a security control. An attacker does not use that frontend. They send requests directly. Every rule that matters must be enforced again on the server, using a principal that the client cannot choose.

When you review a feature, list the client-controlled values first. For each one, ask where the server validates it and which decision depends on it. A value that reaches a database query, a redirect, an outbound request, or a response field without a clear check is a candidate finding. This simple inventory of inputs and decisions catches more issues than a checklist of attack names.

## References

- [OWASP API Security Top 10 2023 — API9:2023 Improper Inventory Management](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
- [OWASP API Security Project — API Security Testing guidance](https://owasp.org/www-project-api-security/) — OWASP. Accessed 2026-11-26.
- [CWE-1059: Insufficient Technical Documentation](https://cwe.mitre.org/data/definitions/1059.html) — MITRE. Accessed 2026-11-26.
- [Certificate Transparency documentation](https://certificate.transparency.dev/) — Certificate Transparency project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Fingerprinting Web Server](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/02-Fingerprint_Web_Server) — OWASP. Accessed 2026-11-26.
- [Google Cloud — API discovery and inventory guidance](https://cloud.google.com/apigee/docs/api-platform/security/secure-apis) — Google Cloud documentation. Accessed 2026-11-26.
