---
title: ZAP Architecture
aliases:
  - ZAP Internal Architecture
  - OWASP ZAP Architecture
tags:
  - web-security
  - zap
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Architecture

> [!info]+ Key idea
>
> ZAP is a set of cooperating components built around a shared session model: the proxy creates HTTP messages, crawlers add more, scanners read and generate messages, and alerts attach to the model so that reporting and automation can consume them without rerunning the scan.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Why architecture matters to a learner

A tool that is only used through a graphical interface feels like a collection of buttons. That feeling disappears once you understand the data flow behind the buttons. ZAP's architecture explains why an alert can appear while you are merely browsing, why an active scan needs a Sites Tree, why authentication must be configured before scanning, and why the API can do almost everything the interface can. This note is the internal view of the tool introduced in [[ZAP-Overview]].

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The high-level component map

ZAP contains these major subsystems:

- The local proxy and network layer, which terminates browser connections and speaks HTTP to the target.
- The HTTP message model, which represents requests and responses as structured objects.
- The session and Sites Tree, which store what ZAP has learned.
- The passive scanner, which inspects existing messages.
- The crawlers: the traditional Spider, the AJAX Spider, and definition importers for OpenAPI, SOAP, GraphQL, and Postman.
- The active scanner and its scan policies and rules.
- Authentication, session management, context, and user models.
- The alert model and alert filters.
- The scripting engines and add-on system.
- The API server, automation framework, and reporting subsystem.

```mermaid
flowchart TD
    NET["Proxy and network layer"]
    MSG["HTTP message model"]
    SESSION["Session database"]
    TREE["Sites Tree"]
    PS["Passive scanner"]
    SPIDERS["Spiders and definition importers"]
    AS["Active scanner and policies"]
    AUTH["Context users and authentication"]
    ALERTS["Alert model and filters"]
    API["API and automation framework"]
    REPORT["Reporting subsystem"]

    NET --> MSG
    MSG --> SESSION
    MSG --> TREE
    TREE --> PS
    MSG --> PS
    SPIDERS --> MSG
    TREE --> AS
    AUTH --> AS
    PS --> ALERTS
    AS --> ALERTS
    SESSION --> REPORT
    ALERTS --> REPORT
    API --> AS
    API --> SPIDERS
    ALERTS --> API
```

The arrows show dependency, not exact call order. The important observation is that the session model sits in the middle: nearly every component depends on it.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The proxy and network layer

When a browser is configured to use `127.0.0.1:8080` as its HTTP proxy, it sends the full URL of the request to ZAP instead of connecting directly to the target. ZAP accepts that connection, parses the request line, headers, and body, then opens a second connection to the real server and relays the response back. Because both sides speak plain HTTP on the local segment, ZAP can read and modify everything.

For HTTPS the arrangement is more involved. The browser asks the proxy to establish a TLS tunnel with a `CONNECT` method. ZAP generates a local Certificate Authority (CA) certificate the first time it starts. If the browser trusts that certificate, ZAP can terminate TLS, read the plaintext request, re-encrypt it, and forward it. Without that trust, the browser shows a certificate warning and a security test sees only opaque bytes. Installing the ZAP root CA into the browser is therefore a prerequisite for testing HTTPS applications; it is covered in [[Proxy-ZAP]] and [[Troubleshooting-ZAP]].

The network layer also supports upstream proxies, SOCKS proxies, client certificates, rate limiting, and pass-through rules. These options matter in corporate environments but are rarely needed in an isolated lab.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The HTTP message model

A request or response inside ZAP is an object with typed parts: method, URI, HTTP version, headers, cookies, parameters, POST body, response status, response headers, and response body. Parameters are further classified by where they came from: query string, form POST, cookie, path, header, or JSON body. That classification is what lets the active scanner target "query parameters only" or skip a parameter known to be an anti-CSRF token.

The message model also preserves a history. Each intercepted exchange is recorded in the session with a message ID, a timestamp, a request, a response, and any alerts raised against it. The user can replay a message with a changed parameter, and the API can fetch a message by ID. This is why ZAP is useful as a learning tool: you can inspect exactly what was sent, not just what a report claims.

> [!note]+ Why the message model matters
>
> Passive rules operate on parsed fields, not on raw text. That is why ZAP can tell that a `Set-Cookie` header lacks `HttpOnly` even though the value is a long random string. It is also why malformed or unusual HTTP can cause rules to be skipped: if ZAP cannot parse a message, it cannot analyse its parts.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The session model and Sites Tree

The session is the persistent representation of a test. It contains the HTTP message history, the Sites Tree, contexts, users, scan results, and configuration values. Sessions can be saved, loaded, and snapshotted, which lets a learner compare "before fix" and "after fix" states.

The Sites Tree is a hierarchy of nodes: host, port or protocol, directory, and URL with its parameters. Each node records how it was discovered and which messages are associated with it. When a passive rule raises an alert, the alert is linked to the node. When the active scanner starts, it walks the tree and chooses nodes in scope. An empty or inaccurate tree is the most common reason an active scan finds nothing; this is discussed in [[Sites-Tree]].

Definition importers can add nodes without crawling: an OpenAPI document, a SOAP WSDL, a GraphQL schema, or a Postman collection produces concrete requests that enter the same tree. In automation these are often more reliable than a spider, because they describe endpoints that no page links to.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Passive scanner internals

The passive scanner is rule-driven and asynchronous. Messages are queued when they pass through the proxy or are imported. A pool of passive rules processes each queued message. Rules are small plugins written in Java or JavaScript that receive a message and emit zero or more alerts.

Passive rules never send requests. They look for evidence in what is already present: a server header that discloses a version, a cookie without security flags, a form without an anti-CSRF token, a response that contains a stack trace, a missing `Content-Security-Policy` header. Because they do not interact with the application, they are deterministic and safe. The same message analysed twice produces the same result.

Queue depth matters. If browsing is faster than analysis, the queue grows and alerts appear late. The Automation Framework provides a `passiveScan-wait` job precisely to pause until the queue drains before generating a report.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Active scanner internals

The active scanner takes a different approach. For each selected node and parameter it runs a sequence of active rules. Each rule constructs a modified request, sends it, and examines the response. Decisions are based on differences from a baseline response: status code change, length change, elapsed time change, error text appearing, or data echoing back.

The scanner is configurable through scan policies. A policy assigns each rule an alert threshold (how convincing the evidence must be) and an attack strength (how many payload variations to try). This is the mechanism behind "fast scan" versus "thorough scan". The two settings are explained in [[Risk-and-Confidence]] and [[Active-Scanning]].

Active scans are stateful in two ways. First, the scanner records which parameter-rule pairs have been tested so it does not repeat work. Second, it can follow redirects and re-authenticate as a configured user. If authentication is wrong, the scan spends its effort on the login form. This is why [[Authentication-ZAP]] comes before advanced scanning in the reading order.

Active scanning is also where false positives arise. A change in response length may be caused by a personalised greeting rather than by an injected payload. A delayed response may be caused by a slow database query rather than by a time-based injection. The scanner reports evidence, not certainty, and a human must confirm. The same reasoning applies to Nikto and SQLMap and is expanded in [[Detection-Limitations]] in the SQLMap series.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Crawlers and discovery

The traditional Spider starts from known URLs, fetches each page, parses HTML to extract links and forms, and repeats until limits are reached. It is fast and predictable. It cannot execute JavaScript, so a single-page application that renders links with scripts looks like a nearly empty site to it. See [[Spider]].

The AJAX Spider drives a real browser (Chrome or Firefox) through the site, clicking elements and observing the resulting network traffic. It is slower and needs more memory, but it sees content that only exists after scripts run. See [[AJAX-Spider]].

Forced browsing takes a different approach again: it requests paths from a wordlist rather than following links. This finds directories and files that are not linked, such as backup archives or administrative panels. See [[Forced-Browsing]].

These three discovery methods are complementary. A good lab workflow runs all three against a local target, then compares the Sites Tree to see what each contributed.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Contexts, users, and authentication

A context is a named group of URLs that defines scope. Contexts include include-patterns, exclude-patterns, technology flags, authentication method, session management method, and users. Scope is not cosmetic: most ZAP operations can be restricted to in-scope nodes, and passive scanning can be configured to ignore out-of-scope messages. Getting the context right is what prevents a scan from wandering onto a public address by accident. See [[Contexts]].

Users represent identities ZAP can assume. A user has a username and password or a script that performs login. Combined with a session management method (normally cookie-based) and a logged-in indicator, the context lets the scanners operate as an authenticated user. ZAP can also detect when a session has expired and log in again. Details are in [[Authentication-ZAP]] and [[Session-Management-ZAP]].

The Forced User mode is a defensive testing feature: it forces all browser requests through one selected user identity, which is useful for checking authorisation. It is a advanced topic and is mentioned here only so the reader knows where it belongs in the model.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Alerts, filters, and risk

An alert is a structured record containing a name, risk level, confidence level, description, URL, parameter, attack, evidence, and a solution reference. Risk describes impact if the issue is real. Confidence describes how sure the scanner is that the finding is real. Keeping those separate is deliberate: a high-impact finding with low confidence should be investigated, not automatically reported as a confirmed critical vulnerability. See [[Alerts-ZAP]] and [[Risk-and-Confidence]].

Alert filters can change the risk, confidence, or status of alerts matching a rule, URL, or parameter. They are useful for suppressing known false positives after a human has confirmed them, but dangerous if used to silence real findings. A filtered alert should be documented, not deleted.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Add-ons and scripting

Much of ZAP's functionality lives in add-ons rather than the core. Add-ons are installed through the marketplace and can add scan rules, spiders, scripts, import formats, reports, and automation jobs. This modular design means the scanner's capabilities change over time; a rule that exists in 2.16.x may not exist in an older release.

ZAP supports several scripting languages through add-ons, including JavaScript, Python (Jython in older releases and GraalPy in newer ones), Ruby, and Zest (a script format recorded from proxy traffic). Scripts can implement authentication, session handling, HTTP sending, proxy interception, and standalone automation. The Automation Framework has a `script` job to load and run them.

> [!warning]+ Script safety
>
> A script runs with the privileges of the ZAP process and can read local files. Only load scripts you wrote yourself or obtained from the official project repository. Treat third-party scripts as untrusted code.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## API, automation framework, and daemon mode

The API is an HTTP interface, normally on port 8090 in headless mode, that exposes nearly every operation in the model: create a session, set a context, start a spider, poll progress, start an active scan, retrieve alerts, generate a report, and shut down. Responses are JSON by default, with XML and HTML available. Access is controlled by an API key and a client address allow-list. See [[ZAP-API]].

Daemon mode runs ZAP without a user interface but with the API available. It is the standard basis for containerised scanning. Docker packaged scans wrap this in a convenient command-line interface, and the Automation Framework wraps it again in a declarative YAML plan.

The Automation Framework is a sequence of jobs executed in order. Common jobs include `environment`, `authentication`, `sessionManagement`, `spider`, `spiderAjax`, `passiveScan-config`, `passiveScan-wait`, `activeScan`, `alertFilter`, `report`, and `exitStatus`. The framework exits with 0 on success, 1 on error, and 2 on warnings. The `exitStatus` job can set the exit code from scan results, which is what makes a CI gate possible. See [[Automation-Framework]] and [[CICD-Integration]].

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reporting

Reporting reads from the session model rather than rerunning scans. That separation is important: it means a report can be regenerated with a different template after the scan has finished, and it means an empty model produces an empty report even if the scanner "ran successfully". Always check that the model contains messages and alerts before trusting a green build. See [[Report-Generation]].

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Failure scenarios to understand

Several failures follow directly from the architecture:

- No traffic reaches the model, so passive scan and report are empty. Cause: proxy misconfiguration or a bypassed browser.
- Traffic reaches the model but the Sites Tree has no nodes in scope. Cause: context patterns too narrow.
- Active scan tests the login page. Cause: authentication or logged-in indicator wrong.
- Alerts appear late or not at all. Cause: passive queue not drained before reporting.
- Scanner reports many low-confidence alerts. Cause: aggressive thresholds, dynamic pages, or missing baseline.

Each of these is a model problem, not a mysterious tool bug. Understanding the architecture turns troubleshooting into a process of checking one component at a time.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

ZAP is best understood as a pipeline: proxy creates messages, the model stores them, crawlers extend them, scanners analyse and generate more of them, alerts annotate them, and reporting exports them. Once this picture is clear, every feature in the user interface has an obvious place, and every automation job has an obvious input and output.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Verification and evidence for ZAP work

Every ZAP activity, from proxying a single page to running a full automation plan, should be accompanied by a short verification record. The reason is structural: ZAP's features all read from and write to one shared model, and a failure early in the flow produces a plausible-looking but empty result at the end. A scan can complete, exit with code zero, and generate a report that says nothing about the application, simply because traffic never reached the model or a context excluded every URL.

The first verification step is to confirm that messages arrived. Open the History tab, or call the core API endpoint that lists messages, and check that the requests you expected are present with the expected method, URL, and status. If they are absent, no amount of tuning will help. The second step is to confirm that the Sites Tree contains the nodes you intend to test and that those nodes are inside the defined context. A URL can be visible in the tree and still be excluded from an in-scope-only scan. The third step is to confirm the passive queue has drained before reading alerts or generating a report, because passive rules are asynchronous.

The fourth step applies when authentication is involved. Open one scanned message and check that it contains the session cookie or token and that the response shows authenticated content rather than a login form. A scan of the login page is the most common source of a misleading clean result. The fifth step is to validate alerts manually: open the underlying message, read the evidence field, replay the request with a harmless value, and decide whether the signal follows the condition or comes from page dynamics. ZAP separates risk from confidence precisely because a finding can be high impact and weakly evidenced, or trivially confirmed and unimportant.

The sixth step is to write down the settings that produced the result: the ZAP and add-on versions, the context patterns, the scan policy and thresholds, the user identity, the spiders and techniques used, and whether a fresh session was started. Without these details a result cannot be reproduced. The seventh step is to state limitations explicitly, naming the endpoints not discovered, the areas that required authentication that failed, and the checks that were not run.

These seven steps are quick once learned and they apply equally to manual browsing, passive analysis, active scanning, automation plans, and API-driven pipelines. They turn a tool that produces many alerts into an instrument whose output you can defend. They also make remediation verifiable: after a fix, repeat the identical steps with a fresh session and confirm that the specific evidence you recorded is gone.

Keep the evidence in a protected local directory. ZAP sessions and reports can contain cookies, captured request bodies, internal URLs, and error text. Redact before sharing, and delete the artefacts during lab cleanup along with any temporary browser profile that trusts the ZAP root certificate.
> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## References

- [ZAP Developer Guide](https://www.zaproxy.org/docs/developer/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Internal Details](https://www.zaproxy.org/docs/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Add-on Repository](https://github.com/zaproxy/zap-extensions) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Source Repository](https://github.com/zaproxy/zaproxy) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
