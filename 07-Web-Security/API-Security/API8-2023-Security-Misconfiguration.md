---
title: "API8:2023 Security Misconfiguration"
aliases:
  - API Security Misconfiguration
  - API8 2023
tags:
  - web-security
  - api-security
  - owasp-api-top-10
  - configuration
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API8:2023 Security Misconfiguration

> [!info]+ Key idea
>
> Security Misconfiguration happens when an API or its supporting systems are deployed with unsafe defaults, debug features, verbose errors, weak transport settings, or permissive cross-origin rules. OWASP ranks this as API8 in the 2023 API Security Top 10. The defect is usually a setting, not a line of business logic.

## 1. Fundamentals

### What configuration means for an API

An API runs on a stack of configurable components: a web server, a reverse proxy, an application framework, a database, a cache, an identity provider client, and a cloud platform. Each component has defaults. Defaults are chosen for ease of use, not for security. A framework may enable a debug console in development mode. A proxy may forward all headers. A database may allow connections from any address. A cloud storage bucket may be public until changed.

Security Misconfiguration is the result of leaving a default in place, changing a setting incorrectly, or failing to keep a component patched. The official OWASP description says APIs and their supporting systems contain complex configurations intended to make them customizable. Engineers can miss these configurations or fail to follow security best practice, opening the door to different attacks.

### Why APIs are especially affected

APIs expose machine-readable interfaces that are easy to enumerate. A debug endpoint that a developer would never find by clicking through a page is trivially found by a scanner. A verbose stack trace returned as JSON may reveal framework versions and internal paths. A permissive CORS (Cross-Origin Resource Sharing) policy may let any website read authenticated API responses from a victim's browser. Missing TLS (Transport Layer Security) settings may let a token travel in clear text.

Configuration also drifts. A setting added for a temporary test survives into production. A new environment is created from an old image. A feature flag defaults to on. A container image is rebuilt with a different base version. Without automation, the secure state is temporary.

### Simple examples

1. A production API returns `X-Powered-By: Framework 4.1` and a stack trace on error.
2. `/api/debug/config` is reachable and returns connection strings.
3. Access-Control-Allow-Origin is `*` on an endpoint that uses cookies.
4. An older TLS version is enabled, and HSTS (HTTP Strict Transport Security) is missing.
5. A directory listing is enabled on a static asset path that contains backups.
6. Default credentials remain on an administrative console.

> [!note]+ Not the web Top 10 A02
>
> The web application OWASP Top 10 has A02:2025 Security Misconfiguration. The API list has API8:2023 Security Misconfiguration. The topics overlap, but the category codes belong to different lists. See `03-OWASP-Top-10/` in this vault.

### Terminology

| Term | Meaning |
|---|---|
| Hardening | Reducing attack surface by removing unnecessary features and tightening settings. |
| Default deny | A configuration where access is blocked unless explicitly allowed. |
| Debug mode | A development setting that exposes diagnostics and detailed errors. |
| CORS | Cross-Origin Resource Sharing, a browser mechanism that controls cross-origin reads. |
| HSTS | A response header that tells browsers to use HTTPS only. |
| Banner | A header or response that reveals software names and versions. |
| Infrastructure as code | Defining configuration in version-controlled files rather than by hand. |

## 2. Technical Internals

### Layers that carry configuration

| Layer | Common misconfiguration |
|---|---|
| Edge and CDN | Missing TLS, weak ciphers, no HSTS, caching of authenticated responses |
| Gateway | Permissive routes, missing size limits, forwarded internal headers |
| Application framework | Debug mode, stack traces, default error pages, directory listing |
| Authentication client | Wildcard redirect URIs, disabled issuer checks |
| Database and cache | Public bind address, default passwords, no authentication |
| Cloud platform | Public buckets, over-broad roles, exposed management ports |
| Observability | Verbose logs containing secrets, public dashboards |

Every layer needs a baseline. A baseline is a written set of required settings with a check that verifies them. Without a baseline, "secure" means whatever the engineer remembers.

### Response header review

A local mock can show the difference. A misconfigured API returns:

```http
HTTP/1.1 500 Internal Server Error
X-Powered-By: LabFramework/1.0
Server: lab-server
Content-Type: application/json

{"error":"Traceback (most recent call last): File \"/app/handlers.py\" ..."}
```

The banners reveal software, and the body reveals an internal path. A hardened API returns:

```http
HTTP/1.1 500 Internal Server Error
Cache-Control: no-store
Content-Type: application/json

{"error":"internal_error","request_id":"lab-7c1"}
```

The hardened response gives the caller a correlation id for support, reveals no internals, and prevents caching. The application log records the full exception with the same id. See [[API-Error-Handling]].

### CORS configuration

CORS is a browser control, not an access control for non-browser clients. A permissive policy on a cookie-authenticated endpoint lets a malicious site read responses. A safe policy lists exact origins and methods:

```python
# Local illustration of a strict CORS policy
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.lab.local"],
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["Content-Type", "Authorization"],
    max_age=600,
)
```

This block allows one exact origin, permits cookies through `allow_credentials`, limits methods and headers, and sets a preflight cache time. A vulnerable configuration uses `allow_origins=["*"]` together with credentials, which browsers reject in modern implementations but which still appears in older stacks and in non-browser clients that ignore CORS. Do not rely on a browser to enforce an API security boundary.

### Configuration flow diagram

```mermaid
flowchart TD
  S["Version-controlled configuration file"] --> V["Pipeline validates baseline"]
  V --> B{"Baseline passed?"}
  B -- "No" --> F["Block deployment"]
  B -- "Yes" --> D["Deploy to isolated environment"]
  D --> T["Runtime configuration scan"]
  T --> A{"Drift detected?"}
  A -- "Yes" --> R["Alert and remediate"]
  A -- "No" --> O["Mark environment compliant"]
```

The diagram puts a gate before deployment and a scan after deployment. The first catches bad changes; the second catches drift caused by manual changes or an old image.

### Error and debug settings

Debug mode often changes several behaviours at once: stack traces in responses, an interactive console, disabled caching, and relaxed authentication. A single boolean therefore has a large security effect. Keep development and production configuration in separate files, with production generated by the pipeline. Never derive production settings from a development template.

## 3. Security Analysis

### Root cause

The root cause is an unsafe setting in a component that participates in the API. It is not a bug in business logic. The setting may be a default, a copy of a development value, a value added for troubleshooting, or a missed patch.

### Prerequisites

An attacker needs reachability. Many misconfigurations are visible without authentication because banners, error pages, and debug routes sit outside the authentication path.

### Exploitation mechanism

The attacker scans the API for version banners, debug paths, permissive CORS headers, and verbose error bodies. Each finding informs the next step. A version banner suggests known vulnerabilities. A stack trace reveals file paths and libraries. A debug console may allow code execution. A permissive CORS policy enables a browser attack against a logged-in user. A public storage bucket exposes backups.

### Impact

Impact varies widely with the setting. Information disclosure is the most common. More severe cases include remote code execution through a debug console, credential theft through verbose logs, account takeover through a permissive redirect URI, and data exposure through public storage. Because configuration is shared, one mistake can affect every user at once.

### Detection

Detection relies on scanning and configuration review. Automated checks compare the deployed configuration with a baseline. External scans look for banners, debug endpoints, and permissive headers. Log reviews look for secrets in messages. Dependency scans look for outdated components. A drift alert fires when a running component differs from the declared state.

### Prevention and mitigation

1. Define a hardening baseline for every layer and store it in version control.
2. Validate the baseline in the deployment pipeline and block on failure.
3. Disable debug mode and interactive consoles in production.
4. Remove banners and return generic errors with a correlation id.
5. Configure CORS with exact origins and methods.
6. Enforce TLS with a current protocol version and HSTS. See `01-Networking-Fundamentals/` for TLS depth.
7. Restrict network exposure of databases, caches, and administrative ports.
8. Patch components on a defined schedule and track versions.
9. Review logs for secrets and rotate any credential that was logged.
10. Scan the running environment for drift.

> [!warning]+ A secret in a log is a compromised secret
>
> Treat a credential that appeared in a log as exposed. Rotate it even if the log is private. Logs are copied to aggregation systems, backups, and support tickets.

### Common mistakes

- Copying a development configuration file into production.
- Using a wildcard CORS origin with credentials.
- Assuming an endpoint is hidden because it is not documented.
- Leaving a feature flag on after a test.
- Trusting a container image without verifying its base version.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock that can run in a deliberately misconfigured mode and a hardened mode. Expected output is a local startup line, which is illustrative. The two modes are selected by a lab environment variable.

### Checking headers with curl

```bash
curl -s -i "http://127.0.0.1:8000/api/health"
```

The `-i` flag prints response headers. In misconfigured mode the output includes a banner header and a server header. In hardened mode those headers are absent and `Cache-Control: no-store` is present. These are illustrative expectations, not captured output. Record your own lab's headers.

### Checking an error response

```bash
curl -s -i "http://127.0.0.1:8000/api/broken"
```

The vulnerable mode returns a traceback in the body. The hardened mode returns `{"error":"internal_error","request_id":"lab-..."}`. Do not place real credentials in any error message, even in a lab.

### A configuration assertion script

```python
import requests

r = requests.get("http://127.0.0.1:8000/api/health", timeout=5)

forbidden = ["X-Powered-By", "Server"]
required = {"Cache-Control": "no-store"}

for name in forbidden:
    print(name, "present" if name in r.headers else "absent")
for name, value in required.items():
    print(name, r.headers.get(name, "missing"), "expected", value)
```

This script checks the loopback API for forbidden banners and a required caching header. Install `requests` first. A hardened API shows all forbidden headers absent and `no-store` present. Printed lines are expected classes, not captured output. Add similar assertions for CORS, TLS, and debug endpoints in a real pipeline.

### Framework support

FastAPI disables debug mode by default in production but documentation routes can remain enabled. Django has a `DEBUG` setting that must be false and an `ALLOWED_HOSTS` list that must be explicit. Express should disable the `x-powered-by` header and use a generic error handler. Each framework has a different switch, which is why a written baseline is more durable than memory.

## 5. Advanced Topics

### Infrastructure as code and policy as code

A baseline enforced by hand drifts. Store configuration in version-controlled files and validate them with a policy engine before deployment. A rule can reject any environment where debug mode is true, a wildcard CORS origin is combined with credentials, or a security group permits a database port from the internet. The same rules run locally and in the pipeline, so a developer gets feedback before a pull request is merged.

### Secrets in configuration

Configuration and secrets are related but different. A configuration value such as a log level can live in a file. A secret such as an API key should live in a managed store and be injected at runtime. See [[Secrets-Management]]. A deployment that copies secrets into a configuration file often ends with those secrets in a repository, a log, or a debug endpoint.

### Supply chain and patching

An outdated framework version is a configuration problem under API8 when it results from a missed patch. Scan dependencies in the pipeline and track a maximum acceptable age for critical components. See `03-Network-Security/` and the supply chain category in `03-OWASP-Top-10/`.

### Relationship to API9

[[API9-2023-Improper-Inventory-Management]] is about not knowing which APIs exist. API8 is about how a known API is configured. A forgotten staging environment can be both: unknown to the inventory and configured with debug mode on. Reports should name both findings when both controls failed.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Header values depend on the framework version and the lab configuration.

### A practical hardening checklist

A checklist makes the abstract baseline concrete. The following items apply to most API deployments and can be turned into automated assertions.

1. Production uses a separate configuration file from development, generated by the pipeline.
2. Debug mode, interactive consoles, and automatic documentation of internal routes are disabled.
3. Error responses contain a generic message and a correlation id, never a stack trace or file path.
4. Banner headers such as `X-Powered-By` and detailed `Server` values are removed.
5. CORS lists exact origins and methods; it does not combine a wildcard origin with credentials.
6. Every response that carries authenticated data sets `Cache-Control: no-store` unless caching is explicitly designed.
7. TLS uses a current protocol version, and HSTS is set where browsers are clients.
8. Databases, caches, and administrative ports accept connections only from named application workloads.
9. Cloud storage is private by default, with a documented exception for public assets.
10. Dependencies are scanned, and there is a maximum acceptable age for critical patches.
11. Logs are reviewed for secrets, and any secret found is rotated.
12. A runtime scan compares the deployed state with the declared baseline.

Each item needs an owner. A checklist without an owner becomes a document that everybody agrees with and nobody applies.

### How configuration drift happens

Drift rarely starts with malicious intent. An engineer changes a setting during an incident and forgets to revert it. A support request requires an extra origin in the CORS list, and the temporary entry remains. A container is rebuilt from a base image whose maintainer changed a default. A new environment is cloned from staging, which had debug mode enabled. A feature flag is added with a default of on because that was convenient while developing.

The control for drift is to make the declared state authoritative. If a running component differs from the file in version control, the difference is either reverted or the file is changed through review. A runtime scanner reports the difference; a pipeline prevents the next deployment from repeating it. Keeping the loop short matters: a drift alert that arrive weeks after the change is hard to attribute.

### Configuration review versus code review

Code review catches a missing check in a handler. Configuration review catches a secure handler running on an insecure stack. Both are necessary. A practical review asks three questions of every setting: what does this value enable, who is allowed to reach it, and how would we notice if it changed. A setting whose purpose nobody can explain is a candidate for removal. Removing unnecessary features is the most reliable hardening step because a feature that does not exist cannot be misconfigured.

### Transport and caching settings in detail

Transport configuration deserves its own review because it protects every other control. Enforce a current TLS version, prefer cipher suites with forward secrecy, and set HSTS with a long max-age once the domain is confirmed HTTPS only. Redirect plain HTTP to HTTPS before any credential is accepted. Validate certificates on outbound calls; disabling verification to fix a development error is a common misconfiguration that survives into production.

Caching is the other quiet setting. A reverse proxy or CDN that caches a response containing another user's data creates a cross-user disclosure without touching application code. Authenticated responses should carry `Cache-Control: no-store` unless a deliberate caching design exists. Where caching is intentional, the cache key must include the identity or the response must be public. Review the cache rules alongside the authentication design, not separately.

### Environment separation as a control

Separation is a configuration decision with a large effect. Production, staging, and development should use different credentials, different secrets, and distinct network reachability. A staging host that uses a production database credential collapses the separation entirely. Each environment needs its own inventory entry and its own owner. An automated check can assert that a non-production host is not reachable from the public internet and that it does not hold production data. These assertions are inexpensive and catch a class of incidents that otherwise appears only after a leak.

### Keep-alive, timeouts, and connection limits

Network settings are configuration too. A server that allows thousands of idle connections can be exhausted by clients that open connections and never send a request. Set a reasonable keep-alive timeout, a maximum header size, a maximum body size, and a limit on concurrent connections per client. These settings belong at the edge and in the application server. They also affect legitimate clients, so choose them from observed traffic rather than by guesswork.

A related setting is request body size. A framework that accepts an unlimited body allows an attacker to consume memory before any validation runs. Enforce the limit at the proxy and again in the application, because an internal client may bypass the proxy. Return a clear `413 Content Too Large` response and log the source. This control belongs to [[API4-2023-Unrestricted-Resource-Consumption]] as well; configuration is the mechanism in both cases.

### Review cadence and ownership

Configuration security is not a one-time task. Set a review cadence: a monthly automated scan, a quarterly manual review of every baseline item, and an immediate review after any incident involving a setting. Each item has an owner who can explain why the value is what it is. When an owner cannot explain a value, remove it or investigate until the purpose is clear. This habit removes settings that were added years ago for a reason that no longer applies.

## References

- [OWASP API Security Top 10 2023 — API8:2023 Security Misconfiguration](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP Secure Configuration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Securing_Development_Environment_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN — Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) — Mozilla. Accessed 2026-11-26.
- [MDN — Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security) — Mozilla. Accessed 2026-11-26.
- [Django deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/) — Django documentation. Accessed 2026-11-26.
- [CWE-16: Configuration](https://cwe.mitre.org/data/definitions/16.html) — MITRE. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Configuration and Deployment Management Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/) — OWASP. Accessed 2026-11-26.
