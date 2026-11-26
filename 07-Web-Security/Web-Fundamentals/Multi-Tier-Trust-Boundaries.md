---
title: Multi-Tier Trust Boundaries
aliases:
  - Web Multi-Tier Trust Boundaries
  - Tiered Architecture Security
tags:
  - web-security
  - web-fundamentals
  - architecture
  - zero-trust
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Multi-Tier Trust Boundaries

> [!info]+ Key idea
>
> A tiered application crosses several trust boundaries: browser to edge, edge to application, application to data, and service to service. A boundary is a place where one component stops trusting another, so each crossing needs its own authentication, authorization, validation, and logging rather than relying on the previous hop.

## 1. Introduction and Fundamentals

A trust boundary is a line between components with different levels of trust. Data crossing that line may change from trusted to untrusted, or from one security domain to another. In a tiered web application, there are many such lines.

The classic tiers are presentation, application, and data. The presentation tier runs in the user's browser. The application tier runs business logic on servers. The data tier stores information. Modern systems add edge layers such as a content delivery network, a load balancer, an API gateway, and internal services that call each other.

The mistake that causes many breaches is assuming that traffic inside the network is trusted. An attacker who gains a foothold can move laterally. A compromised service can call another service. A boundary model treats every hop as potentially hostile and places controls at each one.

Key terms include tier (a layer with a distinct responsibility), boundary (the crossing between tiers), lateral movement (an attacker moving from one internal system to another), microsegmentation (dividing a network into small isolated zones), mutual TLS, abbreviated mTLS (TLS where both sides present certificates), and zero trust (a design that grants no implicit trust based on network location).

## 2. Mapping the Boundaries

The following diagram shows a typical tiered architecture and its boundaries.

```mermaid
flowchart TD
  A["User browser"] -->|"Boundary 1"| B["CDN and WAF"]
  B -->|"Boundary 2"| C["Load balancer"]
  C -->|"Boundary 3"| D["API gateway"]
  D -->|"Boundary 4"| E["Application service"]
  E -->|"Boundary 5"| F["Database and cache"]
  E -->|"Boundary 6"| G["Other internal services"]
  G --> H["External third-party APIs"]
```

In the diagram, each arrow crosses a boundary. Boundary 1 is the public internet, where anyone can connect. Boundary 2 is the edge network. Boundary 3 is the entry to the application zone. Boundary 4 is the gateway to services. Boundary 5 leads to data. Boundary 6 leads to peer services and external APIs.

### 2.1 Boundary 1: Browser to Edge

The user's browser is untrusted. The edge expects malformed requests, oversized bodies, and automated attacks. Controls include TLS, rate limits, a web application firewall, and size limits. Input validation at the edge is useful for abuse prevention but does not replace application validation.

### 2.2 Boundary 2 and 3: Edge to Application

The edge and load balancer route traffic to application instances. These hops may be inside a private network, but credentials and certificates still matter. A backend that accepts any identity header from a proxy can be reached directly by an attacker who bypasses the proxy.

### 2.3 Boundary 4: Gateway to Service

An API gateway performs coarse authentication and routing. The service must still make fine-grained authorization decisions. A gateway cannot know which records a user may see.

### 2.4 Boundary 5: Application to Data

The database is a high-value target. Application credentials should be least-privilege, queries parameterized, and network access restricted. Cache keys must include identity so that one user's data is not served to another.

### 2.5 Boundary 6: Service to Service

Internal services authenticate each other with tokens or mTLS. Each service validates identity and makes its own authorization decision. Assuming a peer already checked is unsafe.

## 3. Technical Internals

### 3.1 Identity Propagation

When a request passes through several services, identity must travel with it. A signed token carries claims that each service can verify. If a service forwards a header containing a user role without checking it, an attacker who can call that service directly can choose any role.

### 3.2 Mutual TLS

In mTLS both client and server present certificates. A service accepts connections only from clients with a certificate issued by the internal CA. This provides strong machine identity. It does not identify the end user, so user-level authorization is still needed.

### 3.3 Network Segmentation

Segmentation limits which hosts can reach which services. A database should accept connections only from application instances. A management interface should be reachable only from an administrative network. Segmentation reduces lateral movement after a compromise.

### 3.4 Trust Boundaries and Data Classification

Data changes classification as it crosses boundaries. Internal data may become public when rendered to a user. Public input becomes internal data when stored. Each transition needs a control: encoding on output, validation on input, and encryption for storage.

## 4. Security Analysis

### 4.1 Threat Model

The attacker starts at one boundary and tries to cross others. They may send crafted requests at the edge, spoof identity headers at a service, query the database directly, or call an internal API from a compromised host. The goal is to reach data or influence decisions at a tier where controls are weaker.

### 4.2 Common Failures

Assuming internal traffic is trusted allows lateral movement. Trusting a user role from a header allows privilege escalation. Placing all controls at the gateway leaves services exposed when reached directly. Exposing a database to a broad network invites direct access.

### 4.3 Detection and Prevention

Detection uses network flow logs, service-to-service authentication logs, and alerts on unusual internal calls. Prevention uses mTLS, signed identity, segmentation, per-service authorization, and deny-by-default network policies.

## 5. Practical Implementation

### 5.1 Validating Identity Headers in Express.js

```javascript
function trustIdentity(req, res, next) {
  const proof = req.headers['x-service-token'];
  if (proof !== process.env.INTERNAL_SERVICE_TOKEN) {
    return res.status(401).json({ error: 'invalid service identity' });
  }
  req.service = req.headers['x-service-name'];
  next();
}
```

Purpose: accept a forwarded identity only when a secret proof accompanies it. The token is compared with a value from the environment. Dependencies: Express.js. Expected behavior: a request without the token is rejected. Security implication: a header alone is not proof; an attacker can add headers. Common error: trusting `x-user-role` without verification. Verification: call the service directly and confirm rejection.

### 5.2 Least-Privilege Database Network Rule

```text
Allow TCP 5432 from application subnet only.
Deny all other sources.
```

Purpose: restrict database access to application hosts. This is an illustrative policy statement rather than an executable command because firewall syntax varies by platform. Security implication: direct access from a user network is blocked. Verification: attempt a connection from an unauthorized lab host and confirm failure.

### 5.3 Cache Key Scoping in Django

```python
key = f"tenant:{request.tenant.id}:user:{request.user.id}:view:{view_name}"
value = cache.get(key)
```

Purpose: include tenant and user in the key. A missing dimension would leak data across tenants. Dependencies: Django cache framework. Expected behavior: two tenants requesting the same view get different values. Verification: repeat the request as two tenants and compare.

### 5.4 A Vulnerable and Secure Service Call

The vulnerable Python client disables verification for an internal endpoint.

```python
import requests
requests.get("https://internal.lab/api", verify=False)  # Vulnerable
```

The secure client verifies the internal certificate.

```python
import requests
requests.get("https://internal.lab/api", verify="/lab/internal-ca.pem", timeout=5)
```

Purpose: show that internal TLS still needs verification. `verify` points to the internal CA. `timeout` bounds the wait. Dependencies: the `requests` package and a lab CA. Security implication: disabling verification allows an attacker on the internal network to impersonate the service. Common error: copying the insecure flag from a debugging script. Verification: confirm a connection to a server with a wrong certificate fails.

## 6. Advanced Topics

### 6.1 Zero Trust Principles

Zero trust means no implicit trust from network location. Every request is authenticated and authorized, devices are assessed, and access is least-privilege. It is a design philosophy implemented with many of the controls in this note rather than a single product.

### 6.2 Service Meshes

A service mesh provides mTLS, retries, and telemetry between services. It simplifies transport security but does not understand business authorization. Applications still enforce object-level decisions.

### 6.3 Boundary Logging

Log decisions at each boundary: which identity was presented, which decision was made, and which resource was involved. A chain of boundary logs reconstructs an attack path. Correlation identifiers tie them together.

## 7. Common Mistakes and Misconceptions

Believing the internal network is safe is the primary mistake.

Trusting identity headers without proof allows impersonation.

Putting every control at the gateway leaves internal services exposed.

Assuming mTLS identifies an end user is wrong; it identifies a machine.

Using one cache key across tenants leaks data.

## 8. Worked Example: Following a Request Across Boundaries

### 8.1 The Path

A user requests a report. The request crosses the edge, the gateway, the report service, and the database. The review asks which control belongs at each step.

| Boundary | Identity | Control |
|---|---|---|
| Browser to edge | None or user token | TLS, rate limit, size limit |
| Edge to gateway | User token | Signature and expiry check |
| Gateway to service | Signed claims | Authorization on object |
| Service to database | Service account | Least privilege, parameters |
| Service to cache | Tenant and user | Scoped key |

### 8.2 A Misconfiguration to Find

If the report service accepts a role header without verifying the gateway, an attacker who reaches it directly can set `role=admin`. The fix is to derive the role from a verified token or from the user record.

```python
claims = verify_token(request.headers["authorization"])
if "report:read" not in claims["scopes"]:
    return forbidden()
```

Purpose: derive authorization from verified claims. `verify_token` checks signature, expiry, issuer, and audience. The scope check decides access. Dependencies: a JWT library and a trusted key. Expected behavior: a forged header has no effect. Verification: send a request with a fake role header and confirm denial.

> [!warning+] A boundary inside the network is still a boundary
>
> Internal attackers and compromised services cross these lines every day. Treat them with the same rigor as the public edge.

## 9. Worked Example: Designing Controls for Three Tiers

### 9.1 The Scenario

A small application has a browser frontend, an application server, and a database. The team wants a clear control at each boundary without adding unnecessary infrastructure.

### 9.2 Boundary Control Table

| Boundary | Authentication | Authorization | Validation | Logging |
|---|---|---|---|---|
| Browser to app | Session cookie | Route-level check | Schema on input | Login and denial events |
| App to database | Service account | Least-privilege grants | Parameterized queries | Query errors without values |
| App to cache | Shared credential | Key scoping | Key allowlist | Hit and miss metrics |
| App to email service | API token | Per-queue permission | Template allowlist | Delivery outcome |

The table shows that each boundary has a small set of controls. The goal is not maximum complexity but complete coverage.

### 9.3 Enforcing Least Privilege in PostgreSQL

```sql
CREATE ROLE app_rw LOGIN PASSWORD 'labpass';
GRANT SELECT, INSERT, UPDATE ON orders TO app_rw;
GRANT SELECT ON products TO app_rw;
REVOKE DELETE ON orders FROM app_rw;
```

Purpose: give the application only the operations it needs. `CREATE ROLE` makes an account. `GRANT` adds specific rights. `REVOKE` removes a dangerous right. Dependencies: PostgreSQL in a lab. Expected output is success messages. Security implication: an injected query under this account cannot delete records. Verification: connect as `app_rw` and attempt a delete; confirm failure.

### 9.4 Restricting Network Reach

```text
Application subnet may reach database port 5432.
User subnet may not reach database port 5432.
Admin workstation may reach management port only through bastion.
```

Purpose: express a segmentation policy in plain language. Each rule names a source, destination, and port. Dependencies: a network firewall or cloud security group. Security implication: a compromised user machine cannot connect directly to the database. Verification: test from allowed and denied lab hosts.

### 9.5 Handling Identity Between Tiers

The frontend sends a session cookie to the application. The application derives the user id from validated session state. When the application calls another service, it uses a machine identity and passes the user id as a signed claim. The receiving service verifies the claim and makes its own decision. It never trusts a plain header.

```python
claims = verify_service_token(request.headers["authorization"])
user_id = claims["sub"]
if not can_read_report(user_id, report_id):
    return forbidden()
```

Purpose: derive identity from a verified token and authorize locally. `verify_service_token` checks signature and lifetime. `can_read_report` applies object-level rules. Dependencies: a JWT library. Expected behavior: a forged header is ignored. Verification: call the service with an unsigned token and confirm denial.

### 9.6 Reviewing the Boundaries

Walk through a request and ask four questions at each crossing: who is calling, how is that proven, what may they do, and what is recorded. A boundary without an answer to any question needs attention. This exercise is simple and finds gaps that architecture diagrams hide.

| Question | Missing answer means |
|---|---|
| Who is calling? | Unauthenticated access |
| How is it proven? | Spoofable identity |
| What may they do? | Missing authorization |
| What is recorded? | No detection or investigation |

> [!important+] Boundaries are where controls belong
>
> A control placed too early may be bypassed by another route to the same resource. Place it at the closest boundary to what it protects.

### 9.7 Failure Modes at Boundaries

Consider what happens when a control fails. If the gateway is unavailable, does traffic bypass it to the application? If the token signing key is rotated, do services reject old tokens cleanly or accept anything? If the database credential is leaked, does segmentation limit the damage? Designing the failure path is as important as designing the normal path.

A system that fails open when a control is missing is dangerous. Prefer fail-closed behavior: if identity cannot be verified, deny the request. Fail-closed systems may have outages, but outages are safer than silent unauthorized access.

### 9.8 Documentation

Record each boundary in an architecture document with its controls, owners, and data flows. Review the document when a service is added. A diagram without owners tends to become stale, so assign responsibility for each line.

Periodic tabletop exercises help teams practice crossing these boundaries during an incident, which reveals gaps before an attacker does.

Review these boundaries again whenever a new service or network path is added to the architecture.

Keep the boundary diagram next to the deployment diagram so they are reviewed together.

## 10. Summary

Tiered applications cross multiple trust boundaries: browser to edge, edge to application, application to data, and service to service. Each crossing needs its own controls. Internal traffic is not automatically trustworthy. Signed identity, mTLS, segmentation, scoped cache keys, and per-service authorization prevent lateral movement and data leakage. A worked request path shows where each control belongs.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — NIST. 2020. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [OWASP Microservices Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Microservices_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Istio security documentation](https://istio.io/latest/docs/concepts/security/) — Istio Authors. Accessed 2026-11-26.
