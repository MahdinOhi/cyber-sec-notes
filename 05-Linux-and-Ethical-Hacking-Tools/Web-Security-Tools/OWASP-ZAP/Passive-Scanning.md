---
title: ZAP Passive Scanning
aliases:
  - Passive Scanning
  - Passive-Scanning-ZAP
tags:
  - web-security
  - zap
  - scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Passive Scanning

> [!info]+ Key idea
>
> Passive scanning inspects HTTP messages that ZAP has already seen without sending new requests or changing the original exchange. It is safe to leave on permanently, it produces the first alerts in almost every engagement, and it is the best place for a beginner to learn how response headers and cookies reveal security weaknesses.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Definition and purpose

A passive scan is an analysis of evidence already present. In ZAP, every request and response that passes through the proxy, or that is imported from a file, is queued for passive rules. Each rule examines parsed fields of the message and may raise an alert. The scanner never opens a connection to the application and never modifies the message it inspects.

The purpose is twofold. First, it catches a broad class of weaknesses that require no probing: missing security headers, insecure cookie attributes, verbose error messages, disclosure of technology versions, and cacheable sensitive responses. Second, it gives the tester a low-risk view of the application while they are still learning what it does. There is no "attack mode" to forget to turn off.

> [!note]+ The simplest mental model
>
> Passive scanning is reading. Active scanning is asking questions, sometimes awkward ones. Reading is always safe; asking can provoke a reaction. Start with reading.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## What passive rules look for

Passive rules work on parsed fields, so they can make precise judgements. Typical categories include:

Response headers such as `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security`, `Referrer-Policy`, and `Cache-Control`. A rule can tell whether a header is missing, present with a weak value, or duplicated incorrectly.

Cookie flags such as `HttpOnly`, `Secure`, `SameSite`, path, and domain. A session cookie sent over plain HTTP without `Secure` is a concrete, demonstrable finding.

Information disclosure in headers (`Server: Apache/2.4.x`, `X-Powered-By: PHP/7.x`), in response bodies (stack traces, SQL error text, debug output), and in comments in HTML or JavaScript.

Forms and parameters that appear to lack anti-CSRF tokens, or that contain hidden fields with predictable values.

Character-set declarations, MIME types served with `nosniff` absent, and cache headers on pages containing personal data.

Each finding has a risk level and a confidence level, discussed in [[Risk-and-Confidence]]. Passive alerts often have high confidence because the evidence is directly visible: a header is either present or absent. But high confidence in the observation does not guarantee high impact. A missing `X-Frame-Options` header on a page with no sensitive action may be low risk.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## How the passive queue works

The scanner is asynchronous. When a message arrives, a reference is placed on a queue. A pool of rule executions consumes the queue. The result is attached to the message and, if a rule fired, to the Sites Tree node for that URL.

```mermaid
flowchart TD
    MSG["Message enters model from proxy or import"]
    QUEUE["Passive scan queue"]
    RULES["Passive rules header cookie body form"]
    RESULT["Alerts attached to message and node"]
    WAIT["passiveScan-wait job drains queue"]
    REPORT["Report reads alert store"]

    MSG --> QUEUE
    QUEUE --> RULES
    RULES --> RESULT
    RESULT --> WAIT
    WAIT --> REPORT
```

The queue explains a common surprise: you browse a page, open the Alerts tab immediately, and see nothing; a few seconds later alerts appear. Nothing is wrong. The rules are still processing. In automation this is why a `passiveScan-wait` job exists between crawl jobs and report jobs. Without it a report can be generated while the queue is still full.

Queue depth can be inspected through the API, which provides an endpoint returning the number of records left to scan. A large, growing number means browsing is faster than analysis. Slowing down, adding more processing threads where the option exists, or reducing the amount of traffic visiting are practical responses.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Configuration

Passive scanning can be enabled and disabled globally, restricted to in-scope nodes, and tuned per rule. The most important settings are:

Enable or disable the passive scanner. Turning it off is occasionally useful when reprocessing a huge imported log, but it should be on for normal work.

Scan only in scope. This is the safety setting that prevents rules from analysing traffic to unrelated hosts. It should be enabled whenever a [[Contexts|context]] is defined.

Alert threshold per rule. Passive rules also have thresholds: low, medium, or high. A low threshold raises alerts on weak evidence; a high threshold suppresses borderline cases. Lower thresholds increase both coverage and false positives.

Maximum alerts per rule. This caps repetition when the same issue appears on hundreds of pages.

Rule enablement. Individual rules can be disabled from the passive scan configuration panel or through the API. Disable a rule only after confirming that its alerts are false positives in your specific application, and record the decision.

```bash
# Check passive scanner state and queue depth
curl -s 'http://127.0.0.1:8090/JSON/pscan/view/recordsToScan/?apikey=labkey'
curl -s 'http://127.0.0.1:8090/JSON/pscan/view/scanners/?apikey=labkey'

# Restrict passive scanning to in-scope messages
curl -s 'http://127.0.0.1:8090/JSON/pscan/action/setScanOnlyInScope/?apikey=labkey&enabled=true'

# List passive rules so thresholds can be reviewed
curl -s 'http://127.0.0.1:8090/JSON/pscan/view/scanners/?apikey=labkey'
```

The exact parameter names for threshold changes can vary by release; consult the installed API catalogue rather than guessing. The two `view` calls above are safe read-only checks and work as a verification step before a scan.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Automation Framework configuration

A plan typically configures passive scanning near the beginning, then waits before reporting:

```yaml
jobs:
  - type: passiveScan-config
    parameters:
      scanOnlyInScope: true
      maxAlertsPerRule: 10
  - type: spider
    parameters:
      context: lab-app
  - type: passiveScan-wait
    parameters:
      maxDuration: 5
  - type: report
    parameters:
      template: traditional-html
      reportDir: /zap/reports
```

The `passiveScan-config` job sets global behaviour, `passiveScan-wait` blocks until the queue is empty or its limit is reached, and `report` exports the model. Job parameter names should be verified against the official Automation Framework documentation for the installed ZAP version. This example is illustrative of structure, not a guarantee of exact syntax in every release.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Passive versus active in practice

The distinction can be summarised in one table, but the reasoning behind it matters more than the table.

| Question | Passive scanning | Active scanning |
| --- | --- | --- |
| Does it send requests? | No | Yes |
| Can it prove a parameter is injectable? | No | It can provide strong evidence, still needs confirmation |
| Can it find a missing header? | Yes | Not its purpose |
| Can it disrupt the application? | No | Yes |
| When should it run? | Always | Only in authorised lab after crawling |

Passive scanning has blind spots that active scanning cannot fill: it cannot test parameters that are never exercised, and it cannot determine whether a value is processed unsafely on the server. Conversely, active scanning rarely checks header hygiene because it concentrates on parameters. The two are complementary, and a good report uses both.

A specific example makes this clear. Suppose a response contains `Server: Apache/2.4.62`. A passive rule can flag version disclosure. It cannot determine whether that version has a known vulnerability; that requires a version-aware server scanner such as [[Nikto-Overview|Nikto]]. Suppose a URL has `?id=1`. Passive scanning sees a numeric parameter but says nothing about SQL injection. Only an active scan or a dedicated tool such as [[SQLMap-Overview|SQLMap]] can investigate that.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## False positives in passive scanning

It is a common misconception that passive alerts are always correct. They are observations, and observations can be misinterpreted.

A missing `Strict-Transport-Security` header may be intentional on an internal HTTP-only lab host. A `Server` header showing a version may be a deliberately misleading value set by a hardened server. An absent `X-Frame-Options` may be replaced by a `Content-Security-Policy` frame-ancestors directive, which modern browsers prefer; a naive rule that only checks the older header would over-report. A form without a visible token may rely on a cookie-based double-submit token that the rule does not recognise.

These are not tool bugs in the strict sense. They are the inevitable result of applying general rules to specific applications. Minimising false positives requires:

- Reading the evidence field of each alert, not just its title.
- Checking the actual request and response in the History tab.
- Understanding current browser security behaviour, including the precedence of CSP over older headers.
- Recording confirmed false positives with the reason, then filtering them explicitly.

The same discipline applies to the active scanner and to Nikto and SQLMap. A scanner's job is to raise suspicion efficiently; a human's job is to decide.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Practical lab workflow

1. Start a fresh session and confirm the browser proxy works.
2. Enable scan-only-in-scope and verify the context covers only the lab host.
3. Browse the application normally, including a login with dummy credentials.
4. Open the Alerts tab and sort by risk.
5. For each alert, open the underlying message and read the exact header or body text.
6. Manually verify one finding by changing browser behaviour, for example checking whether a cookie is sent over HTTP after clearing `Secure`.
7. Record which alerts were confirmed, which were false positives, and why.
8. Wait for the passive queue to drain, then generate a report.

The manual verification in step 6 is the habit that separates a student from a scanner operator.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Detection and defence

A defender can reproduce passive-style analysis without an intercepting proxy by issuing a single `curl -I` request and reading headers. That is a useful remediation check: after adding a security header, confirm it appears in every response, including error pages.

```bash
# Inspect response headers the way a passive rule does
curl -sSI http://127.0.0.1:8080/ | grep -iE '^(server|x-powered-by|content-security-policy|x-frame-options|set-cookie|cache-control):'
```

Purpose: `curl -I` sends a HEAD request; `-sS` silences progress but keeps errors; the `grep` filters for headers of interest. A hardened application should show security headers and should avoid revealing framework versions.

Passive scanning traffic looks like normal browsing, so it is essentially undetectable at the network layer. That is a feature for legitimate testers and a reminder that attackers can perform the same reading without sending a single suspicious payload. Security must not rely on the assumption that nobody is watching.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Common errors

Empty alerts after browsing usually mean the messages never reached the model. Check the proxy.

Alerts about hosts you did not intend to test mean scan-only-in-scope is off or the context is too broad.

Alerts appearing after a report was generated mean the queue was not drained. Add a wait step.

The same alert repeated hundreds of times means maximum alerts per rule is unset or the tree contains many similar nodes.

A rule that seems to have stopped working may have been disabled in a previous session and the setting persisted. Review rule configuration.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

Passive scanning is safe, continuous, and evidence-based. It finds configuration and disclosure issues by reading traffic, it queues work asynchronously, and it must be allowed to drain before reporting. Its alerts are leads supported by direct observation but still subject to misinterpretation. Master passive scanning before enabling active scans, because the ability to read a message accurately is the foundation of everything else.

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

## Putting the feature in context

It is easy to learn ZAP as a set of unrelated screens: a proxy tab, a sites tree, a scan dialog, an alerts list, a report wizard. The model described at the start of this series makes those screens into one system. Traffic enters through the proxy or an import, becomes a message, is inserted into the sites tree, is analysed by passive rules, and becomes a candidate for crawling and active scanning. Alerts attach to messages and nodes, and reports read from that same store. Automation and the API simply drive the same components without the graphical interface.

Seen this way, every feature has a clear input and output, and every failure has a location. If a report is empty, ask whether the model was empty. If the model is empty, ask whether traffic arrived. If traffic arrived but nothing is in scope, inspect the context patterns. If scanning produced no alerts, inspect the policy and the logged-in indicator. This is faster and more reliable than randomly changing settings.

The same perspective explains why the recommended lab sequence matters. Start with manual browsing to understand the application and to populate the model. Add crawling to extend coverage. Run passive analysis continuously, then active scanning in the lab. Validate alerts by hand. Only then automate the sequence so that a pipeline repeats a process you already understand. Automating an misunderstood process merely produces wrong results faster.

For the beginner, the most valuable habit is to look at the actual request and response behind every claim. ZAP makes this unusually easy: the History tab stores the raw exchange, the request editor can replay it with a single change, and the API can retrieve a message by identifier. A student who reads real messages will understand HTTP, security headers, cookies, and injection far better than one who only reads alert titles.

The ethical boundary stays constant throughout. All of this work belongs on local intentionally vulnerable applications and private lab networks. Never widen a context to include a public host to see what happens. Never use real credentials. Clean up sessions, browser profiles, certificates, reports, and containers when the exercise ends.
> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## References

- [ZAP Passive Scan Documentation](https://www.zaproxy.org/docs/desktop/addons/passive-scan/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Alert Details](https://www.zaproxy.org/docs/alerts/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [MDN Web Docs HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla, current. Accessed 2026-11-25.
