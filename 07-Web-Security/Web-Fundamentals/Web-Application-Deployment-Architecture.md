---
title: Web Application Deployment Architecture
aliases:
  - Deployment Architecture
  - Web Application Infrastructure
tags:
  - web-security
  - web-fundamentals
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Web Application Deployment Architecture

> [!info]+ Key idea
>
> Deployment architecture describes how the pieces of a web application are placed and connected in a real environment. It spans DNS, edge services, load balancers, application servers, caches, databases, queues, and observability tools. Security depends on controlling every hop and on keeping configuration and secrets consistent across environments.

## What Deployment Architecture Means

A web application in production is more than code. It is a collection of services running on machines or containers, connected by networks, and supported by data stores and monitoring systems. Deployment architecture is the plan for how those pieces are arranged. It answers questions such as where TLS ends, which services can reach the database, how sessions are stored, and how failures are handled.

This topic differs from application architecture, which focuses on code structure. Deployment architecture focuses on runtime placement and connections. Both matter for security. A perfectly written authorization check can be bypassed if the network allows an attacker to reach a backend directly, and a well-segmented network cannot fix an application that trusts user input.

> [!note]+ Environment
>
> An environment is a separate instance of the application used for a stage of work. Common environments are development, testing, staging, and production. They should use separate data and credentials. Copying production data into development without sanitizing it is a common privacy mistake.

## History and Evolution

Early web applications ran on a single physical server. The web server, application code, and database all lived on one machine. This was simple but fragile. As traffic grew, teams separated the database onto its own server, creating a two-tier design. Later they added a separate application tier and a web tier, producing a three-tier architecture.

Virtual machines allowed several isolated servers to run on one physical host. Containers went further by packaging an application with its dependencies into a lightweight unit. Container orchestration systems such as Kubernetes manage many containers across many hosts, handling scheduling, scaling, and restarts.

Cloud providers added managed services for databases, queues, caches, and object storage. Serverless computing lets developers deploy functions without managing servers. Each step reduced operational work but changed the security boundary. In a serverless model, the provider manages the operating system, while the team still owns code, identity, and data permissions.

## A Representative Deployment

The diagram shows a common production layout.

```mermaid
flowchart TD
    U["Users"] --> DNS["DNS and anycast edge"]
    DNS --> CDN["CDN and WAF"]
    CDN --> LB["Load balancer"]
    LB --> RP["Reverse proxy and TLS termination"]
    RP --> A1["Application container one"]
    RP --> A2["Application container two"]
    A1 --> CACHE["Cache and session store"]
    A2 --> CACHE
    A1 --> DB[(Primary database)]
    A2 --> DB
    DB --> REPL[(Read replica)]
    A1 --> Q["Message queue"]
    A2 --> Q
    Q --> W["Background worker"]
    A1 --> OBJ["Object storage"]
    A1 --> LOG["Logging and metrics"]
```

The user reaches a CDN and WAF at the edge. A load balancer distributes traffic to application containers through a reverse proxy. The application uses a cache, a primary database, a read replica, a queue, and object storage. Logs and metrics flow to a central system.

### Key Components and Their Roles

- DNS and edge: route users to a nearby point of presence and filter obvious attacks.
- CDN and WAF: cache static content and block common attack patterns. See [[Content-Delivery-Networks]].
- Load balancer: spread traffic and remove unhealthy instances. See [[Load-Balancers]].
- Reverse proxy: terminate TLS, rewrite headers, and route paths. See [[Reverse-Proxies]].
- Application containers: run business logic. See [[Application-Server-Architecture]].
- Cache and session store: hold hot data and user sessions for quick access.
- Database: store persistent records, often with a read replica for queries.
- Message queue: decouple slow work from the request path. See [[Background-Jobs-and-Caching]].
- Object storage: hold files such as uploads and images.
- Observability: collect logs, metrics, and traces for detection and debugging.

### Trust Boundaries in the Layout

Every arrow in the diagram is a trust boundary. The user to edge boundary is exposed to the Internet. The edge to load balancer boundary is usually inside a provider network, but traffic may be decrypted there. The proxy to application boundary is internal. The application to database boundary holds privileged credentials. The application to queue boundary can carry commands that workers execute.

A useful rule is that each service authenticates calls from the previous service. Network location alone is not identity. Mutual TLS, signed tokens, and short-lived credentials are common solutions; see the API Security chapter.

## Security Analysis

Deployment mistakes create vulnerabilities that code review alone will not find.

Threats and root causes:

- Direct origin access. If the origin address leaks, attackers bypass the CDN and WAF. Restrict origin access to edge address ranges.
- Exposed management ports. Administrative interfaces reachable from the Internet invite credential attacks. Place them on private networks with strict access control.
- Secrets in images or repositories. Hard-coded database passwords and API keys are a frequent cause of compromise. Use a secrets manager and inject credentials at runtime.
- Configuration drift. Environments differ over time, so a fix applied in staging may be missing in production. Use infrastructure as code and automated checks.
- Over-privileged service accounts. An application that can drop tables or read all records turns a small flaw into a major breach. Apply least privilege at the database and cloud identity layers.
- Missing network segmentation. If every service can reach every other service, one compromise spreads widely. Segment networks and use explicit allowlists.
- Insecure CI/CD pipeline. A compromised build pipeline can push malicious code. Protect pipeline credentials, sign artifacts, and review changes.
- Supply chain risk. Third-party packages and base images may contain vulnerabilities or malicious code. Pin versions and scan dependencies. See the supply chain notes in the Common Vulnerabilities chapter.

Prerequisites vary. Direct origin access needs a leaked address. Secrets abuse needs access to a repository or image. Pipeline attacks need a foothold in build systems.

Impact includes data breaches, unauthorized changes, and long-lived attacker presence.

Detection includes configuration monitoring, secret scanning, runtime alerts for unusual network flows, and audit logs for administrative actions.

Prevention and mitigation:

- Keep management interfaces private and require strong authentication.
- Store secrets in a dedicated service and rotate them.
- Define infrastructure as code and review changes like application code.
- Give each service only the permissions it needs.
- Segment networks and enforce egress filters.
- Scan images and dependencies, and verify artifact signatures.
- Log decisions at every tier and centralize the logs.
- Test restores and failover regularly.

> [!warning]+ A secret in a container image is a secret everywhere
>
> Images are copied to many hosts and registries. Anyone who can pull the image can inspect its layers. Never bake credentials into an image.

Limitations include complexity. More tiers mean more places to configure and more chances of error. Automation reduces mistakes but introduces its own trust requirements.

## Practical Examples

The examples use a local Docker environment and do not touch cloud services.

### Example 1: A minimal docker-compose file

```yaml
services:
  web:
    build: .
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      - DATABASE_URL=sqlite:////data/lab.db
    volumes:
      - ./data:/data

  worker:
    build: .
    command: python worker.py
    depends_on:
      - web
```

Purpose: this defines two services. `web` exposes port 8000 only on the loopback address, which prevents outside access. `environment` supplies configuration. `volumes` mounts a local data directory. `worker` runs background jobs.

Prerequisites: Docker and Docker Compose installed in a lab.

Expected output is illustrative: `docker compose up` starts both services and logs their output.

Security implications: using environment variables for configuration is convenient but not a secrets manager. In production, inject real secrets from a protected store. Binding to `127.0.0.1` is a lab safety measure.

Common errors: a port conflict means another service uses port 8000. Change the host port.

Verification: run `curl http://127.0.0.1:8000/` and confirm a response.

### Example 2: Checking what a service exposes with curl

```bash
curl -I http://127.0.0.1:8000/admin
```

Purpose: this sends a HEAD request to an administrative path and prints headers. The test checks whether an admin interface is reachable without protection.

Prerequisites: the local service from Example 1.

Expected output is illustrative: `HTTP/1.1 404 Not Found` or `403 Forbidden` for a hardened service. A 200 with a login form means the interface is reachable, which may be acceptable only on a private network.

Security implications: administrative endpoints should require authentication and network restrictions. Hiding a path is not a control.

Verification: try the same request from another machine on the network. A correctly bound service will refuse the connection.

### Example 3: Verifying response behavior in Python

```python
import requests

paths = ["/health", "/admin", "/static/app.js"]
for path in paths:
    r = requests.get(f"http://127.0.0.1:8000{path}", timeout=5, allow_redirects=False)
    print(path, r.status_code, r.headers.get("Server", "not set"))
```

Purpose: the script probes a few local paths and prints status codes and the Server header. It helps verify that health checks are minimal and that admin paths are protected.

Prerequisites: Python 3.11, requests, and the local service.

Expected output is illustrative: `/health 200`, `/admin 403`, `/static/app.js 200`.

Security implications: a verbose Server header reveals versions. Remove it in production. Health endpoints should not expose dependency details.

Common errors: a `ConnectionError` means the service is not running.

Verification: compare these results before and after applying hardening changes.

## Advanced Topics

Blue-green deployment runs two complete versions of an application. Traffic points to one version; after validation, it switches to the other. Canary deployment sends a small fraction of traffic to a new version first. Both patterns support safe rollouts and quick rollback. They also create security considerations, because two versions may have different configurations.

Immutable infrastructure means replacing servers rather than modifying them in place. Images are built, tested, and deployed as a unit. This reduces configuration drift and makes rollbacks predictable. It also means a patched image must be rebuilt and redeployed rather than edited on a running host.

Zero trust architecture removes the assumption that internal networks are safe. Every request is authenticated and authorized, and policy is enforced near the resource. This reduces the value of network position to an attacker but increases reliance on identity systems and policy correctness.

Threat modeling is the practice of asking what can go wrong before deployment. A common method diagrams the system, identifies trust boundaries, and lists threats using a framework such as STRIDE, which stands for Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege. The result should drive concrete controls.

Trade-offs include cost and speed. More tiers improve isolation but add latency and operational burden. Security decisions should match the value of the data and the likely threats.

## Common Misconceptions

- Misconception: a private network means services are safe. Correction: attackers who compromise one service can often move laterally. Authenticate every call.
- Misconception: containers are virtual machines. Correction: containers share the host kernel, so a kernel flaw can affect all containers.
- Misconception: infrastructure as code removes misconfiguration. Correction: it makes configuration reviewable and repeatable, but incorrect code is still incorrect.
- Misconception: a secrets manager removes the need to rotate credentials. Correction: rotation remains necessary.

## Worked Scenario: Reviewing a Deployment Before Release

A team prepares to release version 2 of a lab application. A reviewer walks the deployment rather than only the code. The first question is where secrets live. The reviewer opens the container definition and finds a database password baked into an environment value in the repository. This is rejected. The team moves the password to a secrets manager and injects it at runtime. The reviewer confirms that no credential appears in the image layers, the repository, or the build log.

The second question is network reachability. The reviewer lists listening ports on each service. The application listens on 8000, the database on 5432, and a management interface on 9090. The database and management ports are reachable from the same flat network as the web tier. The team adds network policies so only the application can reach the database and only administrators can reach the management interface from a bastion host. A test from an unrelated lab container is refused.

The third question is identity. The reviewer checks which database account the application uses. It owns every table and can drop schemas. The team creates a narrower account with permission to read and write only the tables the application needs. A separate migration account with broader rights is used only during deployment and its credentials are not available to the running application.

The fourth question is the build pipeline. The reviewer confirms that dependencies are pinned, images are scanned, and the build artifact is signed. A change to the pipeline configuration requires review from two people. Without these controls, an attacker who compromises a developer account could push a malicious image that runs with production privileges.

The fifth question is observability. The reviewer verifies that logs from every tier carry a correlation identifier that follows a request from edge to database. Without this, an incident responder cannot reconstruct an attack path across services. Alerts are defined for unusual authorization failures, health check flapping, and direct origin traffic.

The final question is rollback. The team practices reverting to version 1 and confirms that sessions remain valid and the database schema is compatible. A rollback plan that has never been tested is not a plan. The reviewer records the results of each check and attaches command output as evidence. The release proceeds only when every finding is closed or explicitly accepted with a documented reason.

## Common Mistakes and How to Avoid Them

- Copying production data into development. Real user records in a test environment create a second breach target. Use synthetic data or sanitized copies.

- Sharing credentials across environments. A development key that also works in production merges two trust zones. Issue separate credentials with separate permissions.

- Baking secrets into images. Images are copied to registries and many hosts. Inject secrets at runtime from a dedicated store.

- Flat networking. When every service can reach every other service, one compromise spreads widely. Segment networks and apply explicit allowlists.

- Unprotected management ports. Administrative interfaces reachable from the Internet invite credential attacks. Place them on private networks behind strong authentication.

- Unreviewed infrastructure changes. Manual changes drift away from documented state. Define infrastructure as code and review changes like application code.

- Untested restore procedures. Backups that have never been restored may be unusable. Practice restores on a schedule and record the results.

- Missing correlation identifiers. Without a value that follows a request across services, incident responders cannot reconstruct an attack path. Add one at the edge and propagate it.

Each item has a concrete check: list environment credentials, scan images for secret patterns, attempt a connection from an unrelated service, and restore a backup into a lab host. These checks are cheap compared with an incident. Deployment security is mostly about keeping boundaries clear as systems grow, and boundaries become unclear when teams take shortcuts for convenience.

## Summary

Deployment architecture places DNS, edge services, balancers, proxies, applications, caches, databases, queues, and observability tools into a working system. Every connection is a trust boundary. Security requires private management interfaces, managed secrets, least privilege, segmentation, protected pipelines, and trusted dependencies. Automation helps, but only when the code and policies are correct. The next note compares monolithic and microservice designs, which are two ways to organize the application tier.

## References

- [The Twelve-Factor App](https://12factor.net/) — Adam Wiggins et al. Accessed 2026-11-26.
- [Docker Documentation](https://docs.docker.com/) — Docker, Inc. Accessed 2026-11-26.
- [Kubernetes Documentation: Security](https://kubernetes.io/docs/concepts/security/) — Cloud Native Computing Foundation. Accessed 2026-11-26.
- [NIST SP 800-204: Security Strategies for Microservices-based Application Systems](https://csrc.nist.gov/pubs/sp/800/204/final) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [OWASP Cheat Sheet: Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Microsoft Learn: Well-Architected Framework security pillar](https://learn.microsoft.com/en-us/azure/architecture/framework/security/) — Microsoft. Accessed 2026-11-26.
- [Amazon Web Services Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — Amazon Web Services. Accessed 2026-11-26.
