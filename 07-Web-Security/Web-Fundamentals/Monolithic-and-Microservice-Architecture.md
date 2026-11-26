---
title: Monolithic and Microservice Architecture
aliases:
  - Monolith vs Microservices
  - Service Architecture Styles
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Monolithic and Microservice Architecture

> [!info]+ Key idea
>
> A monolith builds one application as a single deployable unit, while a microservice system splits it into small services that communicate over a network. The monolith has fewer network boundaries but larger blast radius. Microservices give independent scaling and deployment but add many new trust boundaries and operational challenges.

## What These Architecture Styles Mean

Monolithic and microservice architectures are two ways to organize application code and deployment.

A monolith is an application built and deployed as one unit. Its modules for user management, billing, search, and content all run in the same process and share one database. A change to any part usually requires rebuilding and redeploying the whole application.

A microservice system splits an application into small services. Each service owns a specific capability, has its own data store, and exposes a network interface, often an HTTP API. Services can be developed, deployed, and scaled independently. A separate frontend or gateway routes requests to the right service.

Neither style is automatically secure. They distribute trust differently, so the security work changes shape.

> [!note]+ Blast radius
>
> Blast radius is the amount of damage a single failure or compromise can cause. In a monolith, a flaw can often reach all data in the shared process. In microservices, a compromised service should be limited to its own data, if boundaries are enforced correctly.

## History and Evolution

Early web applications were monoliths because they were simpler to build and deploy. A team could ship one artifact and manage one database. As applications and teams grew, monoliths became hard to change. Deployments were slow, and one team's bug could block everyone.

Microservices emerged from service-oriented architecture (SOA) and were popularized by large technology companies in the 2010s. The promise was independent teams, independent deployments, and technology choice per service. Containers and orchestration made this practical.

The industry later recognized that microservices bring real costs. Network calls fail, data is spread across stores, and debugging becomes harder. Some teams moved back to a "majestic monolith" or a middle ground with a few coarse services. The current practice is to choose the style that matches organizational and technical needs rather than following a trend.

## Architecture Comparison

The diagram contrasts the two styles.

```mermaid
flowchart TD
    subgraph M["Monolith"]
        MU["Client"] --> MA["Single application process"]
        MA --> MB["Shared database"]
        MA --> MC["Shared modules"]
    end
    subgraph S["Microservices"]
        SU["Client"] --> SG["API gateway"]
        SG --> S1["User service"]
        SG --> S2["Order service"]
        SG --> S3["Catalog service"]
        S1 --> D1[(User data)]
        S2 --> D2[(Order data)]
        S3 --> D3[(Catalog data)]
        S2 --> E["Event bus"]
        S3 --> E
    end
```

In the monolith, all modules share memory and one database. In the microservice system, each service has its own data and communicates through the gateway or an event bus. An event bus is a messaging system that lets services publish and subscribe to events without direct calls.

### Comparison Table

| Aspect | Monolith | Microservices |
|---|---|---|
| Deployment | One artifact | Many artifacts |
| Communication | In-process function calls | Network calls |
| Data | One shared database | Database per service |
| Failure isolation | Low within one process | Higher between services |
| Scaling | Scale whole application | Scale individual services |
| Transaction handling | Simple local transactions | Distributed transactions are hard |
| Authorization checks | One codebase | Must be consistent across services |
| Operational complexity | Lower | Higher |

## Security Analysis

The two styles create different attack surfaces and different failure modes.

Monolith security considerations:

- A single flaw can expose all modules and all data because they share a process and database.
- Internal function calls are not authenticated, so a bug in one module can call privileged functions in another.
- Deployments are large, so a security fix may wait for a slow release cycle.
- A single database means one set of credentials with broad access, which increases the impact of injection.

Microservice security considerations:

- Every service call crosses a network trust boundary and must be authenticated and authorized.
- A compromised service can attack other services unless network and identity controls limit it.
- Data consistency is harder. A security decision made in one service may not be visible to another, leading to stale or conflicting state.
- More services mean more dependencies, more images, and more credentials, expanding the supply chain attack surface.
- Distributed tracing and logs are required to reconstruct an attacker's path.

Prerequisites for attacks differ. In a monolith, an attacker needs one exploitable flaw. In microservices, the attacker may need to move laterally through several services, but a single weak service can be enough if it holds powerful credentials.

Impact in a monolith tends to be broad. Impact in microservices depends on segmentation quality. Detection in microservices requires correlation across services; a single service log rarely shows the whole attack.

Prevention and mitigation:

- In a monolith, enforce module boundaries in code and use least-privilege database accounts.
- In microservices, authenticate every service-to-service call with mutual TLS or signed tokens.
- Give each service only the data and permissions it needs.
- Use an API gateway for external entry, but still authorize inside each service.
- Apply consistent validation and encoding libraries across services.
- Protect the event bus and validate event schemas.
- Use centralized logging with a correlation identifier that follows a request across services.
- Scan every service image and dependency.

> [!important]+ A gateway is not an authorization layer for internal calls
>
> An API gateway checks external requests. Internal service-to-service calls bypass it. Each service must still decide whether the caller is allowed.

Limitations include complexity and performance. Network calls add latency and failure modes. Distributed transactions require patterns such as sagas, which are difficult to reason about and can introduce inconsistent states that attackers exploit.

## Practical Examples

The examples use local services and show the security difference.

### Example 1: A monolithic route with shared access

```python
from flask import Flask, request

app = Flask(__name__)

def admin_delete(user_id):
    return f"deleted {user_id}"

@app.get("/delete")
def delete_unsafe():
    user_id = request.args.get("id", "")
    return admin_delete(user_id)
```

Purpose: this Flask route calls a privileged function with no authorization check. In a monolith, such internal calls are easy to add accidentally because there is no network boundary to force a decision.

Prerequisites: Flask and a local app.

Expected output is illustrative: `deleted 5` for a crafted request.

Security implications: internal function calls are not automatically trusted. Require an authorization check before privileged operations.

Common errors: relying on a hidden button in the user interface instead of a server-side check.

Verification: call the route directly with curl and confirm the missing check.

### Example 2: A microservice call with a verified token

```python
import requests

def call_order_service(item_id, service_token):
    response = requests.get(
        "http://127.0.0.1:9001/orders",
        params={"item": item_id},
        headers={"Authorization": f"Bearer {service_token}"},
        timeout=5,
    )
    response.raise_for_status()
    return response.json()
```

Purpose: this function calls another service with a bearer token. The receiving service must validate the token, including signature, expiry, audience, and scopes. Passing a token is not enough; verification on the receiver is what provides security.

Prerequisites: Python 3.11, requests, and a local order service on port 9001.

Expected output is illustrative: a JSON list of orders.

Security implications: use short-lived tokens and verify them locally with a trusted key. Never accept a token solely because it is present.

Common errors: a 401 status means the token was missing or invalid. A 403 means the token was valid but lacked permission.

Verification: call the service without a token and confirm rejection.

### Example 3: Inspecting both services with curl

```bash
curl -s http://127.0.0.1:5000/delete?id=5
printf '\n'
curl -s -H "Authorization: Bearer lab-token" http://127.0.0.1:9001/orders?item=5
```

Purpose: the first command exercises the monolith route. The second calls the microservice with a token. Comparing them shows where checks live.

Prerequisites: both local services from Examples 1 and 2.

Expected output is illustrative: the first returns a delete message, the second returns JSON.

Security implications: the monolith example is intentionally unsafe. In real code, add authorization before the privileged call. Label all such examples as lab-only.

Verification: add the missing check to Example 1 and confirm the first command is rejected.

## Advanced Topics

The database-per-service pattern improves isolation but complicates queries that span services. Teams use API composition or event-driven replication to answer such queries. Each approach creates consistency windows where data may be stale. Security decisions based on stale data can be wrong, so critical authorization should use fresh authoritative state.

Saga patterns manage long-running transactions across services. A saga is a sequence of local transactions with compensating actions on failure. From a security view, each step must be idempotent and authorized, because retries can occur.

Service mesh technology moves service-to-service security into sidecar proxies. The proxies handle mutual TLS, retries, and policy, so application code stays simpler. However, policy still needs correct configuration, and a misconfigured mesh can allow unintended calls.

Choosing between styles is a trade-off. Small teams often move faster with a well-structured monolith. Large organizations with many independent teams may benefit from microservices despite the cost. Security maturity matters: a team that cannot consistently patch and monitor one application will struggle with dozens of services.

## Common Misconceptions

- Misconception: microservices are inherently more secure. Correction: they provide isolation only if boundaries are enforced.
- Misconception: a monolith cannot scale. Correction: it can scale, though less flexibly, and many large sites use monoliths successfully.
- Misconception: service-to-service traffic is internal and therefore trusted. Correction: treat it as untrusted traffic.
- Misconception: each microservice must use a different programming language. Correction: technology choice is optional, not required.

## Worked Scenario: Choosing an Architecture for a Lab Project

A small team builds a lab application with four features: accounts, orders, catalog, and notifications. They debate whether to use a monolith or microservices. The reviewer asks concrete questions rather than following a trend.

The first question is team size. Three developers work on the project. They share one code review process and deploy once a week. Independent deployment offers little benefit at this scale. A monolith would reduce operational work and let the team focus on correctness.

The second question is isolation requirements. Orders contain payment data, while catalog data is public. If a flaw in the catalog module could reach the payment database in a monolith, the blast radius is large. The team can either enforce strict module boundaries and separate database accounts inside the monolith, or split orders into its own service. They choose a middle design: one monolith for the main application, with a separate service for payment processing that holds only the credentials it needs.

The third question is failure tolerance. Notifications are slow and sometimes fail. In a monolith, a blocking notification call can delay a user request. The team moves notifications to a background queue with workers, which is useful in either architecture. This decision independent of the monolith question shows that many performance problems are solved by queues, not by splitting services.

The fourth question is authorization consistency. In a monolith, one middleware chain can enforce checks for all routes. In microservices, each service must check identity, and a call from one service to another must carry a delegated identity. The team recognizes that they do not yet have the tooling to manage service identities reliably. This weighs against splitting further.

The fifth question is observability. The team already has centralized logging with a correlation identifier for the monolith. They have no distributed tracing system. Microservices would make it hard to reconstruct a request path during an incident.

The team chooses the hybrid design and documents why. They also list the conditions that would change the decision: a larger team, a need for independent scaling of orders, and a distributed tracing system. This is the point of the exercise. Architecture is a set of trade-offs tied to organizational reality, and security depends on enforcing boundaries that the team can actually maintain. A small monolith with strong checks can be safer than a dozen services with weak ones.

## Security Comparison in Practice

A useful way to compare the two styles is to ask what an attacker can reach after one successful flaw. Consider a SQL injection in a single handler. In a monolith with one database account that owns every table, the attacker may read users, orders, and payment records. In a microservice design where the vulnerable handler belongs to the catalog service and that service has a database account limited to the catalog tables, the damage stops at the catalog. This is isolation in action, and it comes from database permissions and service boundaries, not from the word microservice.

Now consider a different flaw: a missing authorization check on an internal service endpoint. In a monolith, there is no internal endpoint; the call is a function call inside one process, so the missing check affects the application in one place. In a microservice design, every service exposes a network interface. If the team assumes internal calls are trusted, the missing check becomes reachable from any compromised service or from an attacker who can reach the internal network. The microsystem has traded one large blast radius for many smaller ones, but it needs a consistent identity and policy layer to realize that benefit.

Operational security also differs. A monolith has one deployment artifact, so a security patch produces one thing to test and ship. A microservice system may have dozens of services with different libraries. A vulnerability in a shared logging library may require dozens of coordinated updates. Teams that cannot track their service inventory reliably will leave vulnerable copies running. This is why inventory and automated dependency scanning matter more as the number of services grows.

Detection differs as well. In a monolith, one application log can show a full request path. In a microservice system, the path spans services, and without a correlation identifier the logs are fragments. An incident responder who cannot join the fragments cannot tell whether an attacker moved laterally. Centralized logging with consistent identifiers is a prerequisite, not an optional improvement.

The conclusion is not that one style is always safer. A well-structured monolith with strong module boundaries, least-privilege database accounts, and a fast patch process can be safer than a poorly governed microservice system. The review question is always the same: where are the trust boundaries, and is each one enforced by something stronger than network position?

## Summary

Monoliths deploy as one unit with shared data, giving simpler operations but a larger blast radius. Microservices split capabilities into independent services with their own data, improving isolation and scaling but adding network trust boundaries and operational complexity. Security in a monolith requires strong internal module discipline; security in microservices requires authenticated service calls, least privilege, consistent policy, and cross-service observability. The next note explains how rendering work is divided between server and client.

## References

- [Microservices: a definition](https://martinfowler.com/articles/microservices.html) — James Lewis and Martin Fowler. Accessed 2026-11-26.
- [MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html) — Martin Fowler. Accessed 2026-11-26.
- [NIST SP 800-204: Security Strategies for Microservices-based Application Systems](https://csrc.nist.gov/pubs/sp/800/204/final) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [NIST SP 800-204A: Building Secure Microservices-based Applications Using Service-Mesh Architecture](https://csrc.nist.gov/pubs/sp/800/204/a/final) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/) — Eric Evans. Accessed 2026-11-26.
- [Saga pattern](https://microservices.io/patterns/data/saga.html) — Chris Richardson. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. Accessed 2026-11-26.
