---
title: A02 2025 Security Misconfiguration
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - top-10
  - configuration
  - hardening
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/
  - https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html
  - https://csrc.nist.gov/publications/detail/sp/800-123/final
---

# A02:2025 Security Misconfiguration

> [!info]+ Key idea
>
> Security misconfiguration is an incorrect or weak setting anywhere in the application stack. It rose from fifth to second in the 2025 Top 10 because more application behavior now comes from configuration.

## Position and Data

A02 moved up from number five in 2021 to number two in 2025. OWASP maps 16 Common Weakness Enumerations (CWEs) to the category. The average incidence rate is 3.00% and the maximum is 27.70%. More than 719,000 occurrences and about 1,375 related common vulnerabilities and exposures (CVEs) appear in the data. Notable CWEs are CWE-16 Configuration and CWE-611 Improper Restriction of XML External Entity Reference.

The rise is not surprising. Modern applications depend on framework settings, cloud permissions, container options, feature flags, and infrastructure as code. Each setting is a decision. A team that does not manage those decisions repeatably will produce gaps.

## Why Configuration Risk Grew

Three trends explain the rise of A02 from fifth to second place. First, applications now run in cloud environments where permissions are expressed as configuration rather than network topology. A single policy statement can expose storage to the internet. Second, frameworks expose many options. A modern web stack has settings for headers, cookies, cross-origin requests, serializers, parsers, and session handling. Each option is a chance to choose badly. Third, infrastructure is described in code, and that code is copied between projects. A weak template propagates a weak setting to many systems.

Configuration is also easy to change and hard to keep changed. A developer may enable a flag to debug an issue and forget to disable it. An operator may open a firewall rule during an incident and leave it open. A framework upgrade may add a new option with an insecure default. Without automated verification, the environment drifts away from the intended baseline.

This is why OWASP calls for a repeatable hardening process rather than a one-time review. The process must be fast enough that teams use it. If creating a secure environment takes weeks, developers will build an insecure shortcut.

## Definition

Security misconfiguration happens when a system, application, or cloud service is set up in a way that creates a security weakness. It is a broad category because configuration exists at every layer.

The weakness may be an absent setting, such as a missing security header. It may be a permissive default, such as cloud storage open to the internet. It may be an enabled feature that should be off, such as a debug console in production. It may be stale software that no longer receives security fixes, though that aspect now also belongs to [[07-A03-2025-Software-Supply-Chain-Failures|A03]].

A key distinction separates misconfiguration from insecure design. A design flaw means no control was created. A misconfiguration means a control exists but is set badly. A framework may support a secure header, and the team fails to enable it. That is A02.

## Root Cause

The root cause is the absence of a repeatable, automated hardening process. Without one, each environment becomes slightly different. Development allows debug output, QA copies that setting, and production inherits it.

Specific causes include the following.

- Default settings are accepted. Many frameworks ship with sample applications, default accounts, and permissive options.
- Documentation, samples, and test endpoints are deployed with the application.
- Permissions are set more broadly than needed, especially in cloud storage and identity services.
- Error handling is not centralized, so stack traces reach users.
- Upgrades disable or ignore new security features for compatibility reasons.
- Security settings in application servers, frameworks, libraries, and databases are left at non-secure values.
- No automated check verifies that settings match the intended baseline.

Backward compatibility deserves mention. Teams often keep an old behavior because a client depends on it. Over time the exception becomes the rule and the insecure setting persists. Each exception needs an owner and an expiry date.

## Attack Surface

The attack surface is the set of configurable elements that an attacker can observe or exploit.

- Web server and reverse proxy settings, including directory listing and version banners.
- HTTP response headers such as Content-Security-Policy, X-Content-Type-Options, and Strict-Transport-Security.
- Cookie attributes including Secure, HttpOnly, and SameSite.
- Framework debug modes, development endpoints, and interactive consoles.
- Cloud storage permissions, network security groups, and identity roles.
- XML parsers that allow external entity references, leading to XML external entity (XXE) attacks.
- Database and message queue accounts with excessive privileges.
- Container settings such as privileged mode, host mounts, and root user execution.
- Default accounts and well-known passwords on administrative interfaces.
- Error pages that reveal versions, paths, or stack traces.
- Cross-domain policy files that allow untrusted origins.

Directory listing is a classic example. An attacker requests a directory rather than a file. The server returns a list of files, including compiled classes or backups. Those files reveal code and sometimes credentials. The fix is one setting, but it must be applied everywhere.

## Technical Mechanism

Configuration becomes a vulnerability when a setting changes how the application handles trust. The diagram below shows two deployment paths from the same code.

```mermaid
flowchart TD
  CODE["Application code"] --> DEV["Development environment"]
  CODE --> PROD["Production environment"]
  DEV --> DBG["Debug mode enabled"]
  DBG --> TRACE["Stack traces returned to users"]
  PROD --> BASE["Hardened baseline applied"]
  BASE --> HEAD["Security headers present"]
  BASE --> LOCK["Cloud storage private"]
  TRACE --> LEAK["Information disclosure"]
  HEAD --> SAFE["Browser protections active"]
  LOCK --> SAFE
  VERIFY["Automated configuration check"] --> BASE
```

Both paths start with the same code. The development path keeps debug mode, which returns stack traces to users and causes information disclosure. The production path applies a hardened baseline. Security headers are present and cloud storage is private. An automated check verifies the baseline. The lesson is that code alone does not determine security.

Centralized error handling is a related mechanism. A single configuration should intercept all uncaught exceptions and return a generic page. Details go to the server log, not to the user. Without central handling, each developer may add a different error path, and one of them will leak data.

## Security Headers in Detail

Security headers are directives sent in an HTTP response. They tell the browser how to behave and reduce the impact of several weaknesses.

Content-Security-Policy (CSP) restricts which sources may load scripts, styles, images, and other resources. A well-tuned policy makes cross-site scripting harder to exploit because injected script cannot execute. The policy in the secure example uses `default-src 'self'`, which allows resources from the same origin only. Real applications often need exceptions, and each exception must be justified.

X-Content-Type-Options with the value nosniff stops the browser from guessing a content type. Without it, a file uploaded as text might be interpreted as script.

Strict-Transport-Security tells the browser to use HTTPS for a defined period. The max-age value is in seconds; 31,536,000 is one year. The includeSubDomains directive extends the rule to subdomains. HSTS only takes effect after a successful HTTPS response, so the application must also redirect HTTP traffic.

X-Frame-Options or a CSP frame-ancestors directive prevents clickjacking, where an attacker embeds the application in a hidden frame. Referrer-Policy limits information sent in the Referer header. Permissions-Policy restricts browser features such as camera and geolocation.

Headers help but do not replace server-side controls. CSP is defense in depth for cross-site scripting; the primary fix is output encoding. HSTS enforces transport security; it does not fix a weak cipher suite.

## Cloud Permissions and Identity

Cloud misconfiguration is a common source of serious incidents. Storage buckets, databases, and queues often start with broad defaults. A policy that allows public read access can expose millions of records without any application flaw.

The secure approach uses least privilege at every layer. An application role should have access only to the specific resources it needs. Administrative roles should be separate from runtime roles. Credentials should be short-lived or federated, so there is no static key to leak. Cloud providers offer workload identity features that issue temporary credentials to a running service; these are preferable to long-lived keys in configuration files.

Permission review should be automated. A policy scanner can flag public buckets, wildcard actions, and roles with more permissions than their usage suggests. Review cloud storage permissions whenever the application changes, because new features often need new resources.

## A Repeatable Hardening Process in Practice

A hardening process is a sequence of steps that turns a base installation into a secure environment. The first step is to define the base. Choose a minimal operating system image or a minimal container image. Remove packages that the application does not need. Fewer packages mean fewer patches and fewer services that can be reached.

The second step is to write the baseline as code. Use a configuration management tool or a container definition. The baseline should include users, permissions, network rules, installed packages, and application settings. Store it in version control so changes are reviewed. A baseline that exists only in an operator's memory cannot be audited.

The third step is to apply the baseline automatically. Automation removes the variation that appears when people repeat manual steps. Development, testing, and production should use the same baseline, with different credentials. The credential difference is important: a developer should not use production secrets in a local environment.

The fourth step is to verify. Run a check after deployment that reads the actual settings and compares them with the baseline. The check should produce a machine-readable result. A failed check should block promotion or raise an alert. This is the automated verification that OWASP recommends.

The fifth step is to handle exceptions. Sometimes a setting cannot match the baseline. The exception should record the reason, the owner, and an expiry date. An exception without an owner becomes permanent. Review exceptions regularly and remove them when the underlying need disappears.

## Real Local Scenarios

Three scenarios show how configuration failures appear in ordinary work.

A local server is set up for a workshop. The presenter enables directory listing so attendees can see sample files. After the workshop, the server is left running on the same network. A colleague requests the parent directory and finds a backup of the application configuration. The backup contains database credentials. No application code changed; only a setting persisted.

A team upgrades a web framework. The new version adds strict cookie defaults, but an old client breaks. An engineer disables the new option to restore compatibility and notes it in a chat message. Six months later no one remembers the exception. The application continues to send cookies without protective attributes. This is the backward compatibility problem in practice.

A cloud storage bucket is created for a temporary export. The engineer chooses a public policy to avoid configuring credentials. The export finishes but the bucket remains. A search engine indexes the files. Again, the application itself is correct; the setting is wrong.

Each scenario has the same remedy shape: define the secure value, apply it automatically, verify it, and review exceptions. A team that learns this pattern handles new technologies more safely than a team that memorizes product settings.

## Audit and Evidence

An auditor will ask for evidence that configuration is managed. Useful evidence includes the version-controlled baseline, the automation that applies it, the verification results, and the exception register. Screenshots of a settings page are weak evidence because they show one moment and one environment.

Evidence should answer four questions. What is the intended state? How is it applied? How do you know it is applied now? What happens when it is not? A mature team can answer all four with records produced by its normal workflow.

Configuration review should be periodic as well as continuous. Automated checks catch drift daily. A deeper review, perhaps annually, asks whether the baseline itself is still appropriate. A setting that was secure three years ago may not be secure today. New header directives and new cloud options appear over time.

## Vulnerable Local Configuration

The following YAML file models a local application configuration with several insecure settings. It is illustrative configuration, not a runnable service.

Purpose: show common misconfiguration settings in one place. Prerequisites: a text editor. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` because it is illustrative.

```yaml
server:
  debug: true
  directory_listing: true
  send_server_header: true
security_headers:
  Content-Security-Policy: ""
  X-Content-Type-Options: ""
cookie:
  secure: false
  httponly: false
  samesite: ""
cloud_storage:
  bucket_policy: "public-read"
xml_parser:
  external_entities: true
```

Debug mode returns detailed errors. Directory listing exposes files. The server header reveals software versions. Two security headers are present as empty strings, which means they do nothing. Cookies lack all three protective attributes. The bucket policy allows public reads. The XML parser resolves external entities, enabling XXE.

Expected output is not printed text but a set of observable behaviors: verbose error pages, a directory index, and publicly readable objects. Error handling is not applicable to configuration. Security considerations: never copy this file into a real deployment. Limitations: products use different key names. Testing method: compare the file against the secure version below and list each changed setting.

## Secure Local Configuration

The corrected file applies a minimal, hardened baseline.

```yaml
server:
  debug: false
  directory_listing: false
  send_server_header: false
security_headers:
  Content-Security-Policy: "default-src 'self'"
  X-Content-Type-Options: "nosniff"
  Strict-Transport-Security: "max-age=31536000; includeSubDomains"
cookie:
  secure: true
  httponly: true
  samesite: "Lax"
cloud_storage:
  bucket_policy: "private"
xml_parser:
  external_entities: false
```

Each setting now takes a secure value. HSTS is meaningful only over HTTPS, so a real deployment must also enforce TLS. The cookie SameSite value of Lax blocks many cross-site request forgery cases while preserving normal navigation. Disabling external entities prevents XXE.

Expected output format: a local scanner should report the three headers as present and the cookie attributes as set. Limitations: a header's presence does not prove its policy is correct. Content-Security-Policy needs tuning to the application. Testing method: load a local page and inspect response headers and cookies in the browser developer tools.

## Detection

Detection combines configuration review, automated scanning, and monitoring.

Start with an inventory of every configurable layer. For each layer, define the secure value. Compare the running configuration with the baseline. This is configuration drift detection: a difference between intended and actual settings. A drift alert should be generated when a value changes.

Automated checks can send a request to a local application and inspect response headers. They can parse a cloud account for public buckets and broad roles. They can read container definitions for privileged mode. [[43-Security-Testing-Script|The security testing script]] note shows a small Python approach to header checks.

Manual review looks for less visible issues. Check whether sample applications are installed. Check whether default accounts still work. Check whether backup files sit under the web root. Check whether error messages reveal versions. Check whether old feature flags remain enabled.

Monitoring adds a runtime view. Repeated requests for nonexistent paths may be force browsing. Requests that trigger detailed errors may be reconnaissance. These events connect A02 to [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]].

## Testing in a Local Lab

Use a local intentionally vulnerable application or a local server you control.

1. Request a directory path and confirm whether a listing appears.
2. Trigger a deliberate error and inspect the response body for a stack trace.
3. Inspect response headers with a local client and compare them to the baseline.
4. Inspect cookie attributes in the browser.
5. Send an XML document with an external entity to a local parser and confirm whether it resolves.
6. Check cloud storage permissions in a local emulator or a test account.
7. Attempt to log in with a documented default account on a local service.
8. Confirm that an unauthenticated user cannot reach a debug console.

Record each result with the setting name, expected value, and actual value. A template makes repeat testing possible. Keep all tests inside the local environment.

## Mitigation and Controls

OWASP recommends a repeatable hardening process.

- Automate environment setup so development, QA, and production are configured identically except for credentials.
- Use a minimal platform. Remove unused features, components, documentation, samples, and frameworks.
- Review and update configurations as part of patch management. Review cloud storage permissions.
- Segment the application architecture with containers, security groups, or access control lists.
- Send security directives to clients through security headers.
- Automate verification of settings in all environments. If automation is not possible, verify manually at least annually.
- Add central error handling that intercepts excessive error messages.
- Use identity federation, short-lived credentials, or role-based access instead of embedding static keys in code or pipelines.

A hardened baseline should be version controlled. Infrastructure as code makes review possible. A manual console change should trigger drift detection and an explanation.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-16 | Configuration | Hardened baseline and automated verification |
| CWE-489 | Active debug code | Disable debug in production builds |
| CWE-611 | Improper restriction of XML external entity | Disable external entity resolution |
| CWE-614 | Sensitive cookie without Secure attribute | Set Secure on HTTPS cookies |
| CWE-776 | Recursive entity expansion | Disable DTD processing and limit depth |
| CWE-942 | Permissive cross-domain policy | Restrict allowed origins |
| CWE-1004 | Sensitive cookie without HttpOnly | Set HttpOnly on session cookies |
| CWE-1174 | Improper model validation | Enable framework validation |

These weaknesses map to ASVS V13 Configuration; see [[27-ASVS|ASVS]]. CIS Benchmarks provide detailed hardening guidance for specific products.

## Error Handling and Information Leakage

Verbose errors are one of the most common configuration findings. A framework in development mode returns a stack trace with file paths, library versions, and sometimes query text. To an attacker, that is a map of the system. It enables version-specific exploits and reveals internal structure.

The correct configuration separates two audiences. The user receives a generic message and a reference identifier. The server log receives the full detail, including the exception and stack trace. The reference identifier lets an operator find the corresponding log entry without exposing internals. This is central error handling, and it belongs in configuration because it must apply to every path.

A related setting is the server version banner. Some web servers advertise their exact software version in a response header. Removing the banner does not fix a vulnerability, but it raises the cost of reconnaissance. Treat it as a small layer of defense, not a primary control.

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, security misconfiguration is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of security misconfiguration commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[24-API8-Security-Misconfiguration|API8]], [[07-A03-2025-Software-Supply-Chain-Failures|A03]].

## Common Mistakes

- Hardening one environment and forgetting the others.
- Leaving sample applications and documentation on a production server.
- Assuming a header's presence proves its value is safe.
- Keeping debug mode because it helps troubleshooting, then shipping it.
- Using broad cloud permissions for convenience.
- Treating configuration review as a one-time task rather than drift detection.
- Embedding static keys in configuration files; see [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]].

## Relationship to Other Notes

A02 overlaps with [[07-A03-2025-Software-Supply-Chain-Failures|A03]] because component configuration and patching are related. It overlaps with [[24-API8-Security-Misconfiguration|API8]] at the API layer. It connects to [[11-A07-2025-Authentication-Failures|A07]] through cookie attributes and to [[09-A05-2025-Injection|A05]] through XML parser settings.

## Summary

Security misconfiguration rose to second place because configuration now controls much of an application's behavior. The remedy is a version-controlled hardened baseline, automated deployment, automated verification, and central error handling. A local configuration example shows how small setting changes produce large security differences.

## References

- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide: Configuration Management](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard V13 Configuration](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST Special Publication 800-123 Guide to General Server Hardening](https://csrc.nist.gov/publications/detail/sp/800-123/final) — NIST. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/) — Center for Internet Security. Accessed 2026-11-27.
- [CWE-611 Improper Restriction of XML External Entity Reference](https://cwe.mitre.org/data/definitions/611.html) — MITRE. Accessed 2026-11-27.
