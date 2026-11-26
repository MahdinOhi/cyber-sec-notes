---
title: Security Misconfiguration on the Web
aliases:
  - Web Security Misconfiguration
  - Insecure Defaults
tags:
  - web-security
  - configuration
  - owasp-a02
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Security Misconfiguration on the Web

> [!info]+ Key idea
>
> Security misconfiguration means a system is installed or deployed with unsafe settings. It is OWASP Top 10 2025 A02 and moved up from fifth place in 2021. The fix is hardened baselines, automated configuration checks, and a repeatable deployment process.

## 1. Definition and purpose

A web application depends on many layers: the operating system, web server, framework, database, storage, and cloud services. Each layer has defaults. Misconfiguration means a default or manual setting leaves a security control disabled or weakened.

Common examples include debug mode in production, default credentials, directory listings, missing security headers, overly permissive cloud storage, and unnecessary services.

> [!note+] Version note
>
>In the OWASP Top 10 2021 this category was A05 Security Misconfiguration. In the 2025 release it is A02 Security Misconfiguration, moved up from fifth to second place. This was checked against the official OWASP site on 2026-11-26.

### Why it is common

Modern deployments use many components. Each has configuration that changes between versions. A setting that is safe in development may be unsafe in production. Manual steps are forgotten under release pressure.

## 2. Fundamentals: what configuration controls

Configuration affects several security properties.

- Exposure: which interfaces and files are reachable.
- Authentication: whether defaults and weak passwords remain.
- Headers: whether browser defences are enabled.
- Error handling: whether details are shown.
- Transport: whether HTTPS is enforced.
- Permissions: whether services have more access than needed.
- Updates: whether known vulnerabilities remain.

```mermaid
flowchart TD
  A["Deployment pipeline"] --> B["Apply hardened baseline"]
  B --> C["Automated configuration scan"]
  C --> D{"Checks pass?"}
  D -->|No| E["Block release"]
  D -->|Yes| F["Deploy"]
  F --> G["Continuous monitoring"]
```

The diagram shows that configuration is a process, not a one-time task. A baseline and automated checks prevent drift.

## 3. Technical internals: common misconfigurations

### Debug and development features

Debug mode may show stack traces, allow special parameters, or bypass checks. See [[Information-Disclosure]]. Remove or disable it in production builds.

### Default credentials

Devices, consoles, and sample applications often ship with known passwords. Change them during provisioning and enforce individual accounts.

### Missing security headers

Headers such as Content Security Policy, X-Content-Type-Options, X-Frame-Options, and HTTP Strict Transport Security provide browser defences. Missing headers leave those defences off. See [[Clickjacking]] and `Web-Fundamentals/HSTS.md`.

### Directory listings and public storage

A web root that lists files, or a cloud bucket with public read access, exposes data. Keep sensitive files outside the served tree and audit storage policies.

### Overly broad permissions

An application service account with administrator rights can turn a small flaw into a full compromise. Apply least privilege to databases, queues, and cloud roles.

### Unnecessary services and endpoints

Framework admin consoles, development servers, and unused APIs increase the attack surface. Remove them from production images. See [[Insecure-Administrative-Endpoints]] and [[Forced-Browsing]].

### Outdated components

Unpatched frameworks and servers carry known bugs. This overlaps with A03 Software Supply Chain Failures in 2025. See [[Dependency-and-Supply-Chain-Vulnerabilities]].

### Insecure transport

A site that accepts plain HTTP, mixes content, or lacks HSTS exposes sessions. See [[Session-Hijacking]].

### Verbose banners

Server and framework headers reveal versions. Remove them where possible.

## 4. Root cause and affected components

The root cause is configuration treated as an afterthought. Defaults are accepted, manual steps are skipped, and drift goes unnoticed.

Affected components:

- Web servers and reverse proxies.
- Framework and application settings.
- Cloud services, storage, and identity permissions.
- Deployment scripts and container images.
- Monitoring and error handling.
- Third-party integrations.

## 5. Prerequisites and impact

The attacker needs to find the misconfiguration, often with an automated scan. No account may be required.

Impact varies widely. A missing header may enable a browser attack. A public bucket may expose millions of records. Default credentials may give full control. Because configuration is shared, one mistake can affect an entire deployment.

## 6. Request and response flow

Illustrative verbose response:

```http
HTTP/1.1 200 OK
Server: nginx/1.24.0
X-Powered-By: Express
```

Illustrative hardened response:

```http
HTTP/1.1 200 OK
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'
```

These are illustrative lab examples. The exact header set should be chosen for the application.

## 7. Detection

Testing in an authorized lab:

1. Scan response headers for missing or revealing values.
2. Trigger an error and inspect the response for debug detail.
3. Request common admin paths and sensitive files.
4. Check whether plain HTTP redirects to HTTPS.
5. Review cloud storage and service permissions.
6. Compare running configuration against the hardened baseline.
7. Check that unnecessary services are absent.

Illustrative header review:

```bash
curl -s -I http://127.0.0.1:3000/ | head -n 20
```

Review every header. This targets only the lab host.

## 8. Prevention and mitigation

### Prevention

- Build a hardened baseline for each layer and version-control it.
- Disable debug modes and remove sample content in production builds.
- Change all default credentials during provisioning.
- Add security headers by default in one central location.
- Enforce HTTPS and HSTS.
- Disable directory listings and restrict file roots.
- Apply least privilege to service accounts and cloud roles.
- Remove unused services and endpoints.
- Scan configuration in continuous integration and block releases that fail.
- Monitor for drift after deployment.

### Mitigation

If a misconfiguration is found, correct it at the source of truth, redeploy, review exposure logs, and rotate any credentials that may have been exposed.

## 9. Practical implementation

### Vulnerable Express.js setup

```javascript
// VULNERABLE - lab demonstration only.
const express = require("express");
const app = express();
app.use(express.static("."));              // serves the whole project
app.get("/debug", (req, res) => res.json(process.env));  // leaks secrets
```

This setup serves the project root, including configuration files, and exposes environment variables.

### Corrected Express.js setup

```javascript
// CORRECTED - restricted static root and security headers.
const helmet = require("helmet");
const express = require("express");
const app = express();

app.disable("x-powered-by");
app.use(helmet());
app.use("/assets", express.static("public/assets"));

app.use((req, res, next) => {
  res.set("Strict-Transport-Security", "max-age=31536000; includeSubDomains");
  next();
});
```

`helmet` sets several protective headers. The static root is narrowed. Environment variables are never returned. Install with `npm install express helmet`.

### Vulnerable Django settings

```python
# VULNERABLE - lab demonstration only.
DEBUG = True
ALLOWED_HOSTS = ["*"]
SECRET_KEY = "hardcoded-secret-in-source"
```

### Corrected Django settings outline

```python
# CORRECTED - production-oriented settings with environment values.
import os
DEBUG = False
ALLOWED_HOSTS = ["app.example.test"]
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000
X_FRAME_OPTIONS = "DENY"
```

Run `python manage.py check --deploy` to find common production issues. The command reads settings and prints warnings. Execute it only in your lab or deployment pipeline.

### Configuration scan example

```bash
# Illustrative local check.
python manage.py check --deploy 2>&1 | head -n 20
```

This prints Django's deployment warnings for the current environment. The output depends on the project.

## 10. Testing method

1. Start the app in production-like configuration on `127.0.0.1`.
2. Inspect headers and confirm the expected set is present.
3. Trigger an error and confirm no debug detail appears.
4. Request a configuration file path from the static root and confirm denial.
5. Confirm HTTP redirects to HTTPS.
6. Run the framework deployment check and resolve warnings.
7. Review service permissions in the lab environment.

Illustrative command:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3000/.env
```

Expect `404` or `403`. The file must not be in the served tree.

## 11. Advanced considerations

Infrastructure as code makes configuration repeatable. Store baselines in version control and apply them through the deployment pipeline. Manual changes in production create drift that is hard to track.

Containers change the problem. Base images carry defaults, and environment variables often hold secrets. Scan images for known issues, run containers as non-root users, and mount secrets rather than baking them into images.

Configuration scanning finds known bad settings, but it cannot judge intent. Pair it with threat modelling and periodic review. A setting that is safe for one application may be unsafe for another.

> [!important]+ Key takeaway
>
>Configuration is a security control. Use hardened baselines, automate checks, remove defaults, and monitor for drift. A02 moved from fifth to second place in the 2025 Top 10 for good reason: small settings mistakes cause large breaches.

## 12. Summary

Security misconfiguration leaves unsafe defaults in deployed systems. It is OWASP Top 10 2025 A02, previously A05 in 2021. Causes include debug mode, default credentials, missing headers, public storage, excess permissions, and outdated components. Detect with header checks and deployment scans. Prevent with hardened baselines and automated gates. Fix at the source of truth and rotate exposed credentials.

## Background and the 2025 ranking shift

Security Misconfiguration was A05 in the OWASP Top 10 2021 and moved to A02 in the 2025 release. The change reflects how often simple configuration mistakes lead to serious exposure. This was checked against the official OWASP site on 2026-11-26.

Modern deployments involve many configurable layers. An operating system image, a web server, an application framework, a database, a cache, a storage service, and an identity provider all carry defaults. A safe default in one layer does not compensate for an unsafe setting in another.

Configuration drift is a major source of incidents. A setting changed during an investigation may never be reverted. A manual step in a deployment may be skipped under pressure. Automation and version-controlled baselines are the practical answer.

## Worked example in a local lab

A lab application runs with debug mode enabled, serves the project root as static files, and returns a framework header. A student requests a configuration file and retrieves it. After applying a hardened baseline, debug mode is off, the static root is narrowed, the header is removed, and security headers are present by default.

The student runs the framework deployment check and resolves each warning. A final scan confirms the expected header set.

Illustrative hardened settings:

```python
# CORRECTED - production-oriented Django settings.
DEBUG = False
ALLOWED_HOSTS = ["app.example.test"]
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
X_FRAME_OPTIONS = "DENY"
```

Run `python manage.py check --deploy` to see the remaining warnings for the lab project.

## Baselines and automation

A hardened baseline should be version controlled and applied to every environment. Include the web server, framework, database, and container image. Review it when versions change, because defaults evolve.

Automated checks in continuous integration block releases that drift from the baseline. A simple header check and a framework deployment check catch many issues. More thorough scanners can inspect container images and cloud configuration.

Containers need special attention. Base images carry defaults, environment variables often hold secrets, and a container running as root has more power than needed. Scan images, run as a non-root user, and mount secrets rather than baking them into layers.

## Least privilege and exposure

A service account should have only the permissions it needs. An application that can read every table becomes a high-impact target. Scope database roles, cloud roles, and queue permissions to the resources actually used.

Remove unnecessary services. A framework console, a development server, or an unused API increases the attack surface. See [[Insecure-Administrative-Endpoints]] and [[Forced-Browsing]] for the exposure angle.

## Comparison with related categories

| Area | Focus | Example |
|---|---|---|
| A02 Misconfiguration | Unsafe settings | Debug mode in production |
| A03 Supply chain | Third-party code | Vulnerable package |
| A04 Crypto failures | Weak protection | Fast password hash |
| A01 Access control | Permissions | Missing role check |

The categories overlap in practice. A misconfiguration can expose a weak cryptographic setting. Classify by the root cause when writing a report.

## Common mistakes and misconceptions

- Keeping development settings in production.
- Accepting default credentials.
- Serving the whole project directory as static files.
- Leaving directory listings enabled.
- Ignoring framework deployment warnings.
- Treating headers as cosmetic.

## Defence in depth checklist

1. Maintain a version-controlled hardened baseline.
2. Disable debug features in production.
3. Change all default credentials.
4. Apply security headers centrally.
5. Enforce HTTPS and HSTS.
6. Disable directory listings and narrow static roots.
7. Apply least privilege to services and cloud roles.
8. Scan configuration in continuous integration and monitor drift.

## Deployment and operational notes

Maintain a version-controlled baseline for every layer. Apply it in development, testing, and production so differences are visible. Review it when component versions change because defaults evolve.

Automated checks should block a release that drifts. A header check and a framework deployment check catch many issues. Container image scanning adds coverage.

Containers need specific attention. Run as a non-root user, mount secrets, and scan base images. A vulnerable base layer affects every service built from it.

## Trade-offs and residual risk

Strict configuration can break integrations that relied on a permissive default. Migrate deliberately and document exceptions. An undocumented exception becomes drift.

Configuration scanning finds known bad settings but cannot judge intent. Pair it with threat modelling and periodic review.

## Worked observation

Deploy the lab app in production-like mode. Trigger an error and inspect headers and static file access. After applying the baseline, debug detail is gone, headers are clean, and sensitive files are unreachable. Run the framework deployment check and resolve warnings.

## Review checklist

1. Maintain a version-controlled baseline.
2. Disable debug features in production.
3. Change default credentials.
4. Apply security headers centrally.
5. Enforce HTTPS and HSTS.
6. Disable directory listings.
7. Apply least privilege to services.
8. Scan configuration in continuous integration.

## Detailed review notes

Security misconfiguration is a setting that leaves a control disabled or weakened. It is OWASP Top 10 2025 A02, moved up from fifth place in 2021. The change reflects how often a simple setting causes serious exposure. This was checked against the official OWASP site on 2026-11-26.

Modern deployments have many configurable layers. An operating system image, a web server, a framework, a database, a cache, a storage service, and an identity provider all carry defaults. A safe default in one layer does not compensate for an unsafe setting in another. Every layer needs a hardened baseline.

Debug mode is the classic mistake. It shows stack traces and may enable special parameters. Remove it from production builds. Default credentials are equally dangerous in consoles and sample applications. Change them during provisioning and require individual accounts.

Security headers are often treated as optional. They provide browser defences against framing, content sniffing, and script injection. Set them centrally so every response inherits them. Enforce HTTPS and HSTS. See Clickjacking for the framing-specific header.

File exposure comes from broad static roots and directory listings. A web root should contain only files meant for delivery. Backups, environment files, and repository metadata must live elsewhere. Disable directory listings so a request to a folder does not reveal its contents.

Least privilege limits the damage of a flaw. A service account with administrator rights turns a small bug into a full compromise. Scope database roles, cloud roles, and queue permissions. Remove unnecessary services and endpoints from production images.

Containers add another layer. Base images carry defaults, environment variables often hold secrets, and a container running as root has more power than needed. Scan images, run as a non-root user, and mount secrets rather than baking them into layers.

Automation prevents drift. Version-control the baseline, apply it to every environment, and block releases that fail configuration checks. A header check and a framework deployment check catch many issues. Monitor production for changes that deviate from the baseline.

## Detailed final review

Security misconfiguration is an unsafe setting in any layer of a deployment. It is OWASP Top 10 2025 A02, up from A05 in 2021. This was checked on 2026-11-26. The rise reflects how often a small setting causes broad exposure.

A hardened baseline should exist for every layer: operating system image, web server, framework, database, cache, storage, and identity service. Keep the baseline in version control and apply it to all environments. Review it when versions change, because defaults evolve between releases.

Debug mode and default credentials remain common findings. Debug pages expose stack traces and sometimes special parameters. Sample applications and consoles ship with known passwords. Remove development features from production artifacts and change every default during provisioning.

Security headers are part of the baseline. Content Security Policy, frame-ancestors, X-Content-Type-Options, and HSTS provide browser defences. Set them centrally so a new route inherits them. Remove banner headers that reveal software versions.

File exposure comes from broad roots and directory listings. A web root should contain only deliverable files. Backups, environment files, and repository metadata belong outside it. Disable directory listings so a folder without an index does not reveal its contents.

Least privilege limits impact. Scope database roles, cloud roles, and queue permissions to the resources actually used. Remove unused services and endpoints. A framework console or development server in a production image increases attack surface for no benefit.

Containers need specific rules. Scan base images, run as a non-root user, and mount secrets rather than baking them into layers. A vulnerable base layer affects every service built from it.

Automation prevents drift. Run configuration checks in the build and block releases that fail. A header check and a framework deployment check catch many issues. Monitor production for changes that deviate from the baseline, because manual fixes in production are rarely recorded.

Record the baseline version in the release notes. When an incident occurs, the team can then tell which settings were intended.

Rerun the deployment check after the final configuration change.

## References

- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10 2021: A05 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/) — OWASP. 2021. Accessed 2026-11-26.
- [Django deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Helmet.js documentation](https://helmetjs.github.io/) — Helmet project. Accessed 2026-11-26.
- [Express.js security best practices](https://expressjs.com/en/advanced/best-practice-security.html) — Express.js project. Accessed 2026-11-26.
- [CIS Controls](https://www.cisecurity.org/controls) — Center for Internet Security. Accessed 2026-11-26.
- [OWASP Secure Configuration Guide](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
