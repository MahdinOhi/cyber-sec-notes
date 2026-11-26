---
title: A02 2025 Security Misconfiguration
aliases:
  - A02 Security Misconfiguration
  - Security Misconfiguration
tags:
  - web-security
  - owasp
  - configuration
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A02:2025 Security Misconfiguration

Security misconfiguration moved from fifth place in 2021 to second place in 2025. OWASP reports 16 Common Weakness Enumerations (CWEs) in this category and about 3.00 percent prevalence in contributed data. The rise reflects a simple trend: more application behavior now comes from configuration. This note explains how misconfiguration happens, which settings matter, how to find mistakes, and how to build repeatable secure defaults.

> [!info]+ Key idea
>
> Software ships with settings, and settings decide how it behaves. Misconfiguration means leaving a dangerous setting in place, such as default credentials, verbose errors, or a wrong permission. It is the second most critical risk in the 2025 list.

## Fundamentals

### What configuration means

Configuration is the set of values that control a system at deployment time rather than in source code. Examples include environment variables, framework settings, web server directives, cloud permissions, container options, and feature flags. Configuration is powerful because one change can alter many services. It is dangerous for the same reason.

A default is a value used when nothing else is specified. Defaults are chosen for convenience, not security. A framework may enable a debug console by default. A database may accept a default password. A cloud bucket may be public by default. Secure configuration means replacing unsafe defaults deliberately.

> [!note]+ Related note
>
> Misconfiguration is different from [[A06-2025-Insecure-Design]]. Design flaws are missing or weak processes in the system itself. Misconfiguration is a correct system set up wrongly. The same product can be safe when configured well and unsafe when configured badly.

### Common misconfiguration classes

- Default credentials left unchanged.
- Debug mode, developer consoles, or sample applications enabled in production.
- Verbose error messages that reveal stack traces, paths, or versions.
- Missing security headers, such as Content Security Policy or HSTS.
- Unnecessary services, ports, and features enabled.
- Over-permissive cloud storage or identity roles.
- Directory listing enabled on a web server.
- Outdated or unnecessary components with known configuration weaknesses.
- Incorrect cross-origin resource sharing (CORS) policy.
- Container running as root with a writable root filesystem.

The OWASP Top 10 2021 category A05 Security Misconfiguration maps to A02:2025 with the same name. Only the rank changed. The full mapping is in [[OWASP-Top-10-2021-to-2025-Comparison]].

### Why it ranks second now

Modern systems are assembled from frameworks, containers, infrastructure as code, and managed cloud services. Each layer has configuration. A development setting that is convenient locally can be copied to production. A single environment variable can disable a check. OWASP notes that software engineering continues to increase the amount of behavior based on configuration, which explains the higher prevalence.

## Technical internals

### Configuration surfaces in a modern stack

The diagram below shows where configuration lives across a typical deployment.

```mermaid
flowchart TD
  Code["Application source"] --> Build["Build pipeline"]
  Build --> Image["Container image"]
  Image --> Env["Environment variables"]
  Env --> App["Framework settings"]
  App --> Web["Web server and reverse proxy"]
  Web --> Cloud["Cloud identity and storage"]
  Cloud --> Runtime["Runtime permissions"]
  Env --> Hdr["Security headers"]
  Cloud --> IAM["Roles and policies"]
  Hdr --> Browser["Browser enforcement"]
```

Each node is a place where a wrong value can weaken security. Environment variables may expose secrets. Framework settings may enable debug mode. Web server directives may allow directory listing. Cloud identity and access management (IAM) roles may grant too much. Runtime permissions may let a process write where it should not. Security headers are response configuration that the browser enforces.

### Framework debug modes

Many frameworks change behavior based on a flag such as `DEBUG` or `ENV`. In debug mode, a framework may show detailed tracebacks, expose an interactive console, or skip certain checks. This is useful during development and dangerous in production. The fix is to make production the default and require an explicit opt-in for development.

Django uses a `DEBUG` setting. When `DEBUG` is true, a stack trace page shows code, settings, and local variables. When false, Django serves a generic error page. Flask has a similar debug flag that enables the Werkzeug debugger, which can allow code execution if exposed. Never run either with debug enabled on a reachable host.

### Security headers as configuration

Security headers are response headers that instruct the browser to apply protections. They are configuration because they are usually set in the web server or framework. Important examples include:

- Content Security Policy (CSP), which limits script and resource sources.
- HTTP Strict Transport Security (HSTS), which forces HTTPS.
- X-Content-Type-Options, which blocks MIME sniffing.
- X-Frame-Options or CSP frame directives, which reduce clickjacking.
- Referrer-Policy, which limits referrer information.
- Permissions-Policy, which restricts powerful browser features.

A missing header is a common finding in this category. The browser details are in the Browser Security folder; this note treats headers as deployment settings.

### Cloud and container configuration

Cloud misconfiguration often involves identity and storage. An IAM policy with a wildcard action and wildcard resource grants more than intended. A storage bucket set to public read exposes objects. A security group that allows all inbound ports expands the attack surface. Containers add another layer: running as root, mounting the Docker socket, or using a mutable image tag can turn a contained flaw into a host compromise.

Identity and access management is an enterprise topic covered in `11-Identity-and-Access-Management/`. This note summarizes the web-facing consequences and links out rather than repeating that material.

## Security analysis

### Threat model

The attacker may be an unauthenticated scanner looking for exposed consoles, an authenticated user who finds a verbose error, or a malicious insider who exploits over-permissive roles. Prerequisites are usually low. Many misconfigurations are visible through ordinary requests or public metadata.

The attack surface includes every configuration file, environment, deployment template, and default setting. Because configuration is often duplicated across environments, a mistake in one template can affect many systems.

### Impact

- Disclosure of source code, paths, secrets, or stack traces.
- Administrative console access through default credentials.
- Execution of code through a developer console left enabled.
- Data exposure through public storage or directory listing.
- Privilege escalation through over-broad cloud roles.
- Browser-side attacks when security headers are absent.

### Detection

Detection combines external observation and internal review.

1. Inspect response headers from a local server for missing or weak values.
2. Request a nonexistent path and check whether the error reveals internals.
3. Try common default credentials only in your own lab.
4. List environment variables in the deployment pipeline and look for secrets in plain text.
5. Review infrastructure as code for wildcards and public access.
6. Scan container images for unnecessary packages and root execution.
7. Compare production settings with a hardened baseline.

Automated scanners find header and banner issues well. They miss deeper IAM and build-pipeline mistakes. Manual review is required.

> [!warning]+ Safety boundary
>
> Test default credentials only on systems you own. Do not probe public hosts. Use localhost, a local container, or an authorized lab.

### Prevention principles

1. Use secure defaults and make development mode an explicit opt-in.
2. Store secrets in a secret manager, not in code or plain environment files.
3. Apply a reviewed baseline to every environment.
4. Generate configuration from a single source of truth.
5. Enable security headers at the edge so every response includes them.
6. Apply least privilege to cloud roles and storage.
7. Run containers as a non-root user with a read-only filesystem where possible.
8. Add configuration checks to continuous integration so drift fails the build.

## Practical implementation

### Vulnerable and secure Flask configuration

The vulnerable snippet enables debug mode and exposes a traceback. The secure snippet reads settings from the environment and defaults to production behavior.

```python
# Vulnerable illustrative configuration for a local lab only.
from flask import Flask

app = Flask(__name__)
app.config["DEBUG"] = True          # Exposes the debugger.
app.config["SECRET_KEY"] = "dev"    # Weak hard-coded secret.
app.config["PROPAGATE_EXCEPTIONS"] = True
```

```python
# Secure alternative with environment-driven settings.
import os
from flask import Flask

app = Flask(__name__)
app.config["DEBUG"] = os.getenv("FLASK_DEBUG") == "1"
app.config["SECRET_KEY"] = os.environ["APP_SECRET_KEY"]
app.config["PROPAGATE_EXCEPTIONS"] = False
```

Explain the code. The vulnerable version hard-codes a weak secret and enables the debugger. An error page can reveal code, and the debugger can be abused if reachable. The secure version reads the secret from an environment variable supplied by a secret manager, disables exception propagation by default, and requires an explicit `FLASK_DEBUG=1` to enable debug mode. Dependencies are Flask 3.x and a local secret store. Expected output is a generic error page in the secure version. A common error is committing the environment file to source control. Verify by requesting a missing route and confirming no traceback appears.

### Setting security headers with Node and Express

```javascript
// Secure header configuration for a local Express lab.
const express = require("express");
const app = express();

app.use((req, res, next) => {
  res.setHeader("Content-Security-Policy", "default-src 'self'");
  res.setHeader("X-Content-Type-Options", "nosniff");
  res.setHeader("Referrer-Policy", "no-referrer");
  res.setHeader("Strict-Transport-Security", "max-age=31536000");
  next();
});

app.get("/", (req, res) => res.send("local lab home"));
app.listen(3000, "127.0.0.1");
```

Purpose: the middleware sets four headers on every response. `default-src 'self'` allows resources only from the same origin. `nosniff` prevents MIME sniffing. `no-referrer` removes referrer data. The HSTS value uses a long duration; test with a short value first in a lab. Dependencies are Node.js 20 and Express 4 or 5. Expected output is a 200 response with the headers present. Security implication: headers are enforced by the browser, so they must be present on every response, including errors. A common error is setting them only on the home route. Verify with the curl command below.

```bash
curl -sS -I http://127.0.0.1:3000/
```

Purpose: `-I` requests headers only. Prerequisites are the local Express server above. Expected output is a status line and the four headers. Keep the host as `127.0.0.1`. Verify each header name appears exactly once.

### Reviewing cloud policy text

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::lab-public-assets/*"
    }
  ]
}
```

Explain the policy. It allows a single action on a single bucket path. It avoids wildcards in both `Action` and `Resource`. This is the preferred pattern. A dangerous variant would use `"Action": "*"` and `"Resource": "*"`. Use dummy bucket names in a lab. The security implication is that least privilege limits the blast radius of a compromised identity. Verify by listing the effective permissions in your own test account.

## Advanced topics

### Configuration as code and drift

Infrastructure as code tools such as Terraform define desired state in files. That makes review possible. The risk is drift, where a manual change in production diverges from the files. Continuous compliance checks compare live settings to the declared state. Failing the build on drift keeps the environment reproducible.

Secrets deserve separate handling. Store them in a dedicated secret manager, inject them at runtime, and rotate them. Never place them in container images or logs. Scan repositories for accidentally committed keys.

### Secure defaults and the development-production gap

A strong pattern is to make production the default mode in the framework configuration. Developers then set a development flag locally. This reverses the common but unsafe habit of starting in development mode and hardening at release. Combine this with a release checklist that verifies debug consoles, error pages, headers, and permissions.

### Container hardening

Run containers as a non-root user. Use a minimal base image. Mount no Docker socket unless the workload truly needs it. Set a read-only root filesystem and writable temporary directories where needed. Pin image digests rather than mutable tags. These choices reduce the chance that an application flaw becomes a host compromise.

### Relationship to other categories

Misconfiguration overlaps with A01 when a wrong setting exposes an admin route, with A03 when a build pipeline is compromised, and with A05 when a template interprets input. Map to A02 when the root cause is a setting that could be corrected without changing code or design. Detailed HTTP header behavior is in the Browser Security folder, and cloud identity depth is in `11-Identity-and-Access-Management/`.

## Summary

A02:2025 Security Misconfiguration covers unsafe defaults, debug modes, verbose errors, missing headers, over-permissive cloud roles, and loose container settings. It rose to second place because configuration now drives more behavior. The durable fix is secure defaults, centralized reviewed configuration, least privilege, security headers on every response, and automated checks that catch drift.


## Review questions with worked answers

Question one. Why did misconfiguration move from fifth to second? OWASP reports that more application behavior now comes from configuration, and contributed data shows higher prevalence.

Question two. How many CWEs are in the category? Sixteen, with about 3.00 percent prevalence in the data used for the 2025 release.

Question three. Is a missing security header a misconfiguration? Usually yes, when the header is normally set by server or framework configuration. It can also be a design issue if no policy was ever defined.

Question four. Why is debug mode dangerous in production? It can expose tracebacks, an interactive console, internal paths, and framework versions. Some debug consoles permit code execution.

Question five. What does Vary have to do with configuration? Incorrect cache headers can serve one origin's response to another. This is a configuration weakness with a confidentiality impact.

Question six. Why run containers as non-root? To limit what an application compromise can do to the host and to other containers.

## Extended scenario: a deployment review

A team deploys a new service. Review the configuration in layers. Check that the framework runs in production mode and that debug flags are false. Check that secrets come from a secret manager rather than environment files committed to source. Check that error pages are generic. Check that security headers are present on every response, including errors. Check that cloud roles grant only the actions the service needs. Check that storage is not public. Check that the container runs as a non-root user with a read-only root filesystem where practical.

Record the baseline in a file that is reviewed with code changes. A configuration value that is not in the baseline is a drift signal. Continuous checks should fail the build when a protected setting changes.

```yaml
# Illustrative production baseline for a local lab.
settings:
  debug: false
  error_page: generic
  headers:
    Content-Security-Policy: "default-src 'self'"
    X-Content-Type-Options: nosniff
    Referrer-Policy: no-referrer
  secrets_source: secret-manager
  container_user: non-root
```

Explain the file. It states the expected values in one place. Dependencies are a local configuration management tool. Expected output is a pass or a drift warning. Security implication: a single baseline is easier to audit than settings scattered across environments. A common error is letting development overrides leak into production. Verify by changing one value in the lab and confirming the check fails.

## Extended scenario: tracing a verbose error

A tester requests a nonexistent path and receives a traceback with file paths and a framework version. The root cause is a development setting left enabled. The finding maps to A02:2025 Security Misconfiguration. The fix is to set the framework to production mode and to install a central error handler that logs details internally and returns a generic response.

Add a test that requests an invalid path and asserts that the body does not contain words such as traceback, file, or version. Run it in continuous integration. The test guards against a future change that re-enables debug output for troubleshooting.

## Extended scenario: cloud permissions

A service account has a policy with wildcard action and wildcard resource. The developer chose it to unblock a deployment. The service only needs to read one bucket. Replace the policy with a single action on a single resource. Document the reason for each permission. Review the policy when the service changes.

A compromised service with broad permissions can read or delete far more than its function requires. Least privilege limits the blast radius. Map this control to the enterprise identity domain for deeper treatment; this note only covers the web consequence.

## Extended scenario: comparing with design failures

A hidden admin route is exposed because a reverse proxy routes all paths to the application. That is a configuration problem. An admin route that exists but has no authorization check is an access control problem. An admin workflow that lets any caller skip approval is a design problem. The three can look similar in a report, so identify the root cause before choosing a category.

## Final notes

Configuration is a security surface. Use secure defaults, one reviewed baseline, least privilege, security headers on every response, and automated drift detection. Correct the setting rather than adding code to compensate for it.


## Closing review points

Misconfiguration is a deployment problem with security consequences. Keep a written baseline, review it with every change, and fail the build on drift. Check debug flags, error pages, headers, secrets, cloud permissions, and container settings in one pass. When a finding maps here, name the exact setting and the change required. Do not describe the fix as a code change when it is a configuration change.

The boundary with A01 matters. An exposed admin route caused by a proxy rule is configuration. A route with no authorization check is access control. A workflow that lets a caller skip approval is design. Choose the category from the root cause and state the reasoning in the report. Cite the verified 2025 names from the official OWASP introduction.


## Final verification note

When you close this note, remember the single question that matters: which setting could an attacker change or exploit? A misconfiguration finding must name that setting and the secure value. If you cannot name it, the finding belongs in another category. Cite the verified 2025 name A02 Security Misconfiguration and record the access date for the OWASP source.

## References

- [OWASP Top 10:2025 A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Cheat Sheet: Security Configuration](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Deployment Checklist](https://docs.djangoproject.com/en/5.1/howto/deployment/checklist/) — Django Software Foundation. Accessed 2026-11-26.
- [Flask Configuration Handling](https://flask.palletsprojects.com/en/stable/config/) — Pallets. Accessed 2026-11-26.
- [Express Security Best Practices](https://expressjs.com/en/advanced/best-practice-security.html) — OpenJS Foundation. Accessed 2026-11-26.
- [MDN: Security response headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla. Accessed 2026-11-26.
- [CWE-16: Configuration](https://cwe.mitre.org/data/definitions/16.html) — MITRE. Accessed 2026-11-26.
