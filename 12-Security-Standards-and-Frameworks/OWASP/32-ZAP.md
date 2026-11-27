---
title: OWASP ZAP (Zed Attack Proxy)
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Intermediate
tags:
  - owasp
  - zap
  - proxy
  - scanning
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.zaproxy.org/
  - https://www.zaproxy.org/docs/
---

# OWASP ZAP (Zed Attack Proxy)

> [!info]+ Key idea
>
> ZAP is an intercepting proxy and web application scanner. It sits between a browser and a target application so that requests can be observed, modified, and tested safely in an authorized lab.

## Introduction

The Zed Attack Proxy (ZAP) is described on its official site as the world's most widely used web application scanner. It is free and open source, and it is a community project that appears among the top thousand projects on GitHub. The site also states that ZAP is an independent open source project.

ZAP has two identities that are useful to understand. First, it is an intercepting proxy. In this role it captures HTTP and HTTPS traffic between a browser and an application. A tester can inspect requests, change parameters, and replay traffic. Second, it is a scanner. In this role it crawls an application and sends test requests to find potential vulnerabilities.

The combination matters. A scanner alone can find patterns but struggles with application logic. A proxy alone gives visibility but depends on the tester's knowledge. ZAP supports both a manual workflow and an automated one.

> [!note]+ Scope of this note
>
> This note explains ZAP architecture, components, and concepts. The detailed baseline scanning procedure is in [[42-ZAP-Baseline-Scanning]]. The lab workflow is in [[Local-Vulnerable-App-Audit-Lab]].

## Project Status and Version

The official ZAP homepage does not present a single version number. Releases are frequent, and add-ons have their own versioning. Verify the current version at the official download page before using any version-specific instruction. This note deliberately does not assert a specific release.

The site states that ZAP is by Checkmarx while also describing the project as independent and open source. Treat the project documentation at zaproxy.org as the authoritative source for current behaviour.

## Architecture and Components

ZAP is built around a proxy core with pluggable components. Understanding the pieces helps you choose the right mode of operation.

```mermaid
flowchart TD
  A["Browser"] --> B["ZAP local proxy"]
  B --> C["Target application in lab"]
  C --> B
  B --> D["Passive scanner"]
  B --> E["Active scanner"]
  D --> F["Alerts"]
  E --> F
  G["Spider crawler"] --> C
  H["Marketplace add-ons"] --> B
  F --> I["Reports and automation"]
```

The diagram shows the main data flows. Browser traffic passes through the local proxy to the target application. The passive scanner observes traffic without sending extra requests. The active scanner sends modified requests. The spider discovers content. Alerts from both scanners feed reports and automation.

### Intercepting Proxy

The proxy listens on a local address and port. The browser is configured to use that address. Requests and responses pass through ZAP, where the tester can pause and edit them. HTTPS traffic requires installing ZAP's local certificate authority certificate in the browser. This is safe only because the certificate is generated locally for your own lab use.

### Passive Scanner

Passive scanning analyzes traffic that already exists. It does not send additional requests to the target. Because it is non-intrusive, it is safe to use on any traffic you are authorized to observe. Passive rules look for missing security headers, insecure cookies, information disclosure in responses, and similar patterns.

### Active Scanner

Active scanning sends new requests containing test values. It can change parameters, inject payloads, and probe for vulnerabilities. It is intrusive. Run it only against a target you own or have explicit permission to test. Configure exclusions for paths that must not be changed, such as logout endpoints or data deletion URLs.

### Spider and Crawler

The spider discovers pages and endpoints by following links and parsing responses. It can be configured with a maximum depth and with constraints on which URLs are in scope. A traditional spider follows HTML links; a browser-based spider can handle applications that render content with JavaScript. Juice Shop, described in [[33-Juice-Shop-and-WebGoat]], is a JavaScript-heavy application and is a good reason to use the browser-based approach.

### Contexts and Scope

A context is a named set of URLs that belong together. Scope rules define which URLs ZAP may include. Keeping scope tight is the most important safety control. A broad scope can send test traffic to a system outside your authorization.

Use an include set for the lab application and an exclude set for unrelated domains. Verify the scope before any active scan.

### ZAP Marketplace

The ZAP Marketplace contains add-ons contributed by the community. Add-ons extend scanning rules, import and export formats, and integrations. Install only add-ons you need, and check their source. An add-on is code running inside your security tool.

### Automation Interfaces

ZAP provides a command-line interface, a REST API, and an automation framework. These let you run scans in a pipeline and export results. [[42-ZAP-Baseline-Scanning]] uses the command-line approach for a fast first pass.

## Alert Model

ZAP reports findings as alerts. Each alert has a name, a risk level, a confidence level, and evidence such as the URL and parameter.

Risk levels describe potential impact. Typical levels are informational, low, medium, high, and critical. Confidence describes how sure the rule is that the finding is real. A high-risk alert with low confidence needs manual confirmation. A low-risk alert with high confidence may still be acceptable in context.

> [!important]+ Alerts are candidates
>
> A scanner alert is not a confirmed vulnerability. Confirm each alert by reproducing it with a controlled request and by reasoning about the application context. [[28-WSTG]] provides the manual procedures for confirmation.

False positives happen when a rule pattern matches harmless behaviour. False negatives happen when the scanner misses an issue, especially in business logic. Both are expected. The value of ZAP is speed and coverage, not perfect judgement.

## Getting Started in a Local Lab

The following workflow uses a deliberately vulnerable application running on localhost. Do not point these steps at any system you do not own.

1. Start the local application. Use Docker or a local process according to the application's documentation.
2. Start ZAP and create a new session.
3. Configure the browser to use the ZAP proxy address and port shown in ZAP.
4. Install the ZAP certificate in the browser if you want to inspect HTTPS traffic.
5. Browse the application once. This populates the sites tree.
6. Right-click the site and set it explicitly in scope.
7. Run a passive scan on the captured traffic and review the alerts.
8. Only then consider an active scan, with exclusions configured.

Expected result format: the sites tree contains the local application, and the alerts tab lists findings with risk and confidence. This note does not print invented alert counts.

> [!warning]+ Keep it local
>
> The local lab must be isolated from shared networks. WebGoat's own project page warns that running the application makes the machine vulnerable and recommends disconnecting from the internet. Use a host-only network or a local container.

## Automation Example

The following YAML is an illustrative automation framework configuration for a local target. Verify field names against the installed ZAP version before use.

```yaml
env:
  contexts:
    - name: local-lab
      urls:
        - http://localhost:3000
  parameters:
    failOnWarning: true
jobs:
  - type: spider
    parameters:
      context: local-lab
      maxDuration: 2
  - type: passiveScan-wait
  - type: activeScan
    parameters:
      context: local-lab
      maxDuration: 5
  - type: report
    parameters:
      template: json
      reportFile: zap-report.json
```

Explanation: the environment defines a context with one local URL. The spider job discovers content. The passive scan wait job lets passive rules finish. The active scan job tests the discovered content. The last job writes a JSON report. `failOnWarning` is a strict gate; use it only when you have a suppression process for accepted findings.

Security considerations: run this configuration only against the local lab URL. Do not add a production domain to the context. Store any credentials in protected environment variables. Limitations: duration limits trade coverage for speed. A short scan is a smoke test, not a full assessment. Code status: NOT_TESTED.

## Practical Use: Parsing a ZAP Report

The following synthetic JSON fragment shows the part of a ZAP alert report that a parser uses.

```json
{
  "site": [
    {
      "@name": "http://localhost:3000",
      "alerts": [
        {
          "alert": "Missing Anti-CSRF Token",
          "riskcode": "2",
          "confidence": "2",
          "url": "http://localhost:3000/profile",
          "param": "email"
        }
      ]
    }
  ]
}
```

```python
import json
from pathlib import Path

RISK = {"0": "informational", "1": "low", "2": "medium", "3": "high"}

def summarize(path: Path) -> None:
    data = json.loads(path.read_text(encoding="utf-8"))
    for site in data.get("site", []):
        for alert in site.get("alerts", []):
            risk = RISK.get(str(alert.get("riskcode", "0")), "unknown")
            print(f"{risk:>13}: {alert.get('alert', '?')} at {alert.get('url', '?')}")

if __name__ == "__main__":
    summarize(Path("zap-report.json"))
```

Explanation: the script reads a local JSON report and prints one line per alert with a human-readable risk label. The synthetic identifiers are examples only. Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.

Expected output format: lines such as `medium: Missing Anti-CSRF Token at http://localhost:3000/profile`. This note does not claim execution. Error handling: invalid JSON raises `json.JSONDecodeError`. Limitations: the script ignores confidence and does not deduplicate repeated alerts. Code status: NOT_TESTED in this environment.

Testing method: save the synthetic JSON above and confirm that the script prints one line with a `medium` label. See [[43-Security-Testing-Script]] for a broader testing script.

## Defensive Use

ZAP is not only an offensive tool. Defensive teams can use it to verify their own applications before release and to produce evidence for control checks.

- Run a passive scan to confirm that security headers are present. See [[39-Security-Headers-and-CSP]].
- Run a baseline scan on every deployment to a test environment.
- Track alert counts over time to detect regressions.
- Use the API export to feed a dashboard.

This supports [[27-ASVS]] verification and [[28-WSTG]] test evidence. It also supports [[30-SAMM]] by making security testing repeatable.

## Limitations and Common Mistakes

ZAP has limits that matter in professional use.

- Scanners find patterns, not business logic flaws. A price manipulation bug will usually be missed.
- JavaScript-heavy applications need a browser-based spider for good coverage.
- Authentication can be difficult. Configure a context and, where supported, provide a login script. Never hardcode real credentials.
- Active scans can change data. Use exclusions and a disposable lab database.
- Alerts need confirmation. Reporting raw scanner output as findings damages credibility.

Common mistakes include scanning without a defined scope, running active scans on shared systems, ignoring confidence levels, installing unnecessary add-ons, and treating a clean scan as proof of security.

## Session Management and Authentication in ZAP

Many applications require a login before any interesting behaviour is visible. A scanner that is not authenticated will only see the login page, and its report will be nearly empty. ZAP addresses this with contexts and session handling.

A context defines a boundary for a set of URLs and can hold authentication configuration. The tester records the login URL, the form fields, and a way to detect whether login succeeded. ZAP can then maintain a session while scanning. Some setups use a supplied session cookie from a local login; others use a script that performs the login steps.

Three cautions apply. First, never store a real production credential in ZAP configuration. Use a dedicated lab account with a synthetic password supplied through an environment variable. Second, verify that the session is actually authenticated before an active scan. Check that the sites tree contains post-login pages. Third, remember that logout and password change endpoints can break a session mid-scan. Exclude them from active scanning.

> [!tip]+ Check the session before you scan
>
> Browse one authenticated page through the proxy and inspect the request headers. If the session cookie is present and the response contains user-specific content, the session is working. If not, fix the context before spending time on a scan.

## Scan Configuration in Detail

A useful scan is a configured scan. The following settings deserve attention in every lab run.

- Target URL. Use the exact local address of the application. Confirm that it resolves to your lab.
- Context and scope. Include only the lab host. Exclude third-party domains and authentication providers.
- Spider depth and duration. Limit both so that the scan stays on the intended application.
- Active scan strength and threshold. Higher strength sends more variations and takes longer. In a lab, a moderate setting gives useful coverage without excessive time.
- Exclusions. Do not test endpoints that delete data, send email, or change configuration.
- Request headers. If the application expects a specific header, configure it so that requests are meaningful.
- Report format. JSON supports automation; HTML supports human review.

Each setting trades coverage against time and risk. There is no universally correct value. Write down the settings you used so that a scan can be reproduced later.

## Working with HTTP Sessions and Contexts

A context also helps with a subtle problem: the same application can behave differently for different users. An administrator sees endpoints that a normal user does not. A scanner authenticated as a normal user cannot test administrative functions, and a scanner authenticated as an administrator may test functions that normal users can never reach.

Run separate scans for separate roles. Keep separate contexts or separate sessions, and label reports with the role used. This produces a more accurate picture of authorization. It also makes it easier to test object-level authorization, where a normal user attempts to access another user's records. See [[40-API-Authorization-and-Rate-Limiting]].

Session identifiers in reports must be redacted. A captured request in an alert can contain a live cookie. Even a lab token is a bad habit to carry into a report template.

## Interpreting a Report

A report organizes alerts by site, URL, and parameter. Read it in a deliberate order.

| Step | What to do | Why |
|---|---|---|
| 1 | Check scan metadata and target URL | Confirm the report describes the intended lab application |
| 2 | Sort by risk, then by confidence | Focus on high impact and reliable findings first |
| 3 | Group repeated alerts by parameter | One weak input pattern often explains many alerts |
| 4 | Reproduce each high-risk alert manually | Confirm that the behaviour is real |
| 5 | Record context-specific impact | A scanner cannot know your data sensitivity |
| 6 | Decide remediate, mitigate, or accept | Produce an action, not just a label |

Notice that step four uses manual testing from [[28-WSTG]]. The scanner identifies candidates; the tester confirms them. This division of labour is the efficient way to use both.

Informational alerts often contain useful facts, such as server technology and cookie attributes. They are not all defects. Treat them as observations that may support other findings.

## Integrating ZAP into a Team Workflow

A scanner creates value when its output enters the normal development process. A workable pattern has four rules.

1. Run a fast scan on every test deployment. Keep it short so that developers wait for it.
2. Run a deeper scan on a schedule. This catches issues that a fast scan misses.
3. Track alerts as defects with owners and due dates. An alert with no owner will never be fixed.
4. Suppress only with a written reason and a review date. This prevents silent acceptance.

The fast scan is described in [[42-ZAP-Baseline-Scanning]]. The scheduled deep scan can use the automation framework example shown earlier. Together they support the continuous monitoring ideas in `NIST/37-Continuous-Monitoring-Plan.md`; use path text for that cross-domain reference.

> [!note]+ Do not gate on raw alert counts
>
> A raw count changes when rules change, not only when security changes. Gate on confirmed high-risk findings with an agreed remediation window. Track raw counts as a trend, not as a pass condition.

## Installing and Configuring the Local Certificate

HTTPS traffic cannot be inspected by a proxy unless the browser trusts the proxy's certificate. ZAP generates a local certificate authority certificate for this purpose. The tester installs that certificate in the browser used for the lab.

The steps are intentionally local. Generate or export the certificate from ZAP, import it into the browser's certificate store as a trusted authority, and confirm that browsing an HTTPS site through the proxy does not produce a warning. If a warning appears, the certificate is not trusted or the site does not match the certificate name.

This is safe only because the certificate exists on your machine and is used for your own lab traffic. Never install a proxy certificate on a machine used for normal personal browsing without understanding the consequence: the proxy can then read and modify encrypted traffic. Use a separate browser profile for security testing.

> [!warning]+ Certificate scope
>
> A trusted proxy certificate affects all HTTPS traffic from that browser profile, not only the lab application. After the engagement, remove the certificate or retire the profile. This is part of lab cleanup.

## Passive Rules and Security Headers

Passive scanning is the safest place to start. It looks at responses that the browser already received. Among the useful checks are the presence and correctness of security headers. See [[39-Security-Headers-and-CSP]] for the meaning of each header.

A typical passive pass can observe the following.

- Whether `Strict-Transport-Security` is present on HTTPS responses.
- Whether `X-Content-Type-Options` is set to `nosniff`.
- Whether a content security policy is present and whether it contains broad allowances.
- Whether session cookies carry `Secure`, `HttpOnly`, and `SameSite`.
- Whether error pages disclose framework versions or stack traces.

Each observation is cheap because no extra requests are sent. If a header is missing, the fix is usually a configuration change in the web server or application framework. Retest by capturing a fresh response. The lab in [[Security-Headers-Lab]] practises exactly this loop.

## Trade-offs and Failure Modes

Every scanning approach has failure modes. Recognising them prevents false confidence.

- A spider that stops early produces incomplete coverage. Check the sites tree against the application's known pages.
- A scan against an unauthenticated session misses protected functions. Check that post-login pages were discovered.
- An active scan with default exclusions may skip important endpoints. Review the exclusion list.
- A scanner rule may produce the same alert on many parameters. Group alerts before reporting.
- A target with rate limiting may slow or block the scan. Respect the limit and reduce scan strength rather than bypassing the control.
- A report produced after a data or add-on update may differ from an earlier report. Record tool and add-on versions with the result.

The general trade-off is time versus coverage. A longer scan finds more candidates but takes longer to review. In a learning lab, start short and expand deliberately. In a professional engagement, define coverage expectations in the scope document.

## Relationship to Other OWASP Projects

ZAP is one component in a wider toolchain. [[27-ASVS]] defines what the application must do. [[28-WSTG]] defines how to test it manually. [[29-Cheat-Sheet-Series]] shows how to implement controls. [[31-Dependency-Check]] covers known vulnerabilities in libraries, which ZAP does not. [[33-Juice-Shop-and-WebGoat]] provides safe targets. [[30-SAMM]] measures whether scanning is a repeatable capability.

```mermaid
flowchart LR
  A["ASVS requirements"] --> B["Cheat Sheet implementation"]
  B --> C["WSTG manual tests"]
  C --> D["ZAP automated checks"]
  D --> E["Evidence and metrics"]
```

The diagram shows ZAP in context. Automated checks sit next to manual tests, not instead of them. Evidence from both feeds the measurement of program maturity.

## Keeping Scans Reproducible

A scan that cannot be reproduced is hard to trust. Record the target URL, the context definition, the exclusion list, the scanner version, and the enabled add-ons with every report. If two scans produce different results, these records let you find out whether the application changed or the tool changed.

Keep a golden report from a known lab application. Run your toolchain against that target after an upgrade to check that rules still fire as expected. This is a simple form of calibration for a security tool.

Store reports with a consistent naming scheme that includes the date and the application version. A report named `final-v2.html` is not useful six months later.

## Learning Path

A new tester can use ZAP in three stages. First, browse a local application through the proxy and read the traffic. Second, run a passive scan and read the alerts. Third, configure a context and run a controlled active scan. Each stage builds on the previous one.

Do not start with the active scanner. It generates many requests and produces alerts that are hard to interpret without knowing the application. The browsing stage teaches you what normal traffic looks like, which makes unusual responses easier to notice later.

## Summary

ZAP combines a proxy and a scanner in one tool. Its strength is repeatable visibility into web traffic and common weaknesses. Use it in a local lab, keep scope tight, confirm alerts manually, and connect its output to the wider verification process.

## References

- [OWASP ZAP](https://www.zaproxy.org/) — ZAP Dev Team. Accessed 2026-11-27.
- [ZAP Documentation](https://www.zaproxy.org/docs/) — ZAP Dev Team. Accessed 2026-11-27.
- [ZAP GitHub Repository](https://github.com/zaproxy/zaproxy) — ZAP Dev Team. Accessed 2026-11-27.
- [ZAP Marketplace](https://www.zaproxy.org/addons/) — ZAP Dev Team. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — OWASP. Accessed 2026-11-27.
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/) — OWASP. Accessed 2026-11-27.
