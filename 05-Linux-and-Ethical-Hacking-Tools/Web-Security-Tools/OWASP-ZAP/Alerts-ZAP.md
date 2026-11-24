---
title: ZAP Alerts
aliases:
  - ZAP Alerts
  - Alerts-ZAP
tags:
  - web-security
  - zap
  - reporting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Alerts

> [!info]+ Key idea
>
> An alert is ZAP's structured record of a suspected problem: what was found, where, with what evidence, at what risk and confidence. Alerts are leads produced by rules, not verdicts, and learning to read and validate them is the core skill of using any scanner responsibly.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## What an alert contains

Every alert is a data object attached to a URL and usually to a specific parameter and message. The standard fields include:

A short alert name, such as a vulnerability class or a configuration issue.

A risk level: high, medium, low, informational, or false positive.

A confidence level: high, medium, or low.

A description of the issue in plain language.

The URL and, where applicable, the parameter name.

The attack value that was sent, for active scan alerts.

The evidence observed in the response.

A solution or remediation description.

References to external documentation such as OWASP pages.

An alert ID and the ID of the message that produced it.

This structure is what makes alerts sortable, filterable, and exportable. It also makes them easy to misinterpret: a confident observation can still be low impact, and a high-risk issue can be reported with low confidence.

```bash
# Retrieve all alerts from a running lab ZAP instance
curl -s 'http://127.0.0.1:8090/JSON/alert/view/alerts/?apikey=labkey'

# Get a compact summary grouped by risk
curl -s 'http://127.0.0.1:8090/JSON/alert/view/alertsSummary/?apikey=labkey'

# Count alerts
curl -s 'http://127.0.0.1:8090/JSON/alert/view/numberOfAlerts/?apikey=labkey'
```

These read-only calls are the fastest way to confirm what a scan actually produced. Use them before generating a report.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Where alerts come from

Alerts originate from three main places:

Passive rules, which inspect existing messages and emit alerts based on direct evidence such as missing headers or cookie flags. See [[Passive-Scanning]].

Active rules, which send modified requests and compare responses. See [[Active-Scanning]].

Manual additions, where a tester records a finding through the interface or API. This is how business-logic issues that no rule can detect are documented.

A fourth source is import: some tools and formats can bring alerts into a ZAP session. This matters because a report can contain alerts from a previous engagement if a session was reused. Start a fresh session for a clean run.

```mermaid
flowchart TD
    PASSIVE["Passive rule on a message"]
    ACTIVE["Active rule on a parameter"]
    MANUAL["Tester records a business logic finding"]
    ALERT["Alert store with risk confidence evidence"]
    FILTER["Alert filters change risk or status"]
    REVIEW["Manual validation"]
    REPORT["Report generation"]

    PASSIVE --> ALERT
    ACTIVE --> ALERT
    MANUAL --> ALERT
    ALERT --> FILTER
    FILTER --> REVIEW
    REVIEW --> REPORT
```

The diagram places manual validation between filtering and reporting. That is deliberate: filtering should follow validation, never replace it.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reading an alert critically

A beginner often reads the alert name and jumps to a conclusion. A better sequence is:

Read the risk and confidence together. Ask "how bad if true, and how sure are we that it is true?"

Open the underlying message in History. Look at the exact request and response, not a paraphrase.

Find the evidence field. It should contain the text, header, or behaviour that triggered the rule. If you cannot see why the alert was raised, treat it as unverified.

Replay the request manually and change one value at a time. If the same signal appears with a harmless value, the evidence is probably caused by page dynamics.

Decide: confirmed, false positive, or needs more testing. Record the reason.

This process takes a minute per alert and transforms a scan from a number into evidence.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Validation examples in a local lab

Consider three common scenarios.

A missing security header. Send `curl -I` to the local application and confirm the header is absent in all responses, including error pages. If a `Content-Security-Policy` provides the equivalent protection, note that the alternative control exists and adjust the finding accordingly.

A reflected parameter. Replay the exact request from the alert and search the response for the payload. Then send a harmless random string; if it is also reflected, the reflection is a real behaviour but may not be exploitable without HTML context analysis. Check whether the application encodes output.

A time-based signal. Replay twice with different delays and see whether response time follows the payload. If both are equally slow, the delay comes from the application or network, not from the injection.

Each example shows why "the tool said so" is insufficient.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## False positives in detail

A false positive is an alert for a condition that is not actually a vulnerability. Common causes in ZAP include:

Dynamic content such as rotating tokens, timestamps, or personalised greetings that change response length between baseline and payload.

Custom 404 pages returned with status 200, which make forced browsing and some active rules misinterpret existence.

Security controls implemented in a non-standard way, such as CSP frame-ancestors replacing `X-Frame-Options`.

Version strings that are deliberately misleading or that belong to a static asset rather than the application.

Error messages triggered by malformed input that the application handles safely.

Redirect chains that make the final page differ from the one the rule expected.

Passive alerts can be false positives too. High confidence in an observation does not guarantee relevance.

Handling a false positive: record it with the evidence that disproves it, then use an alert filter to silence that exact combination of rule, URL, and parameter. Never silence a whole rule globally because of one false positive; that hides genuine findings elsewhere.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## False negatives in detail

A false negative is a vulnerability the scanner did not report. Causes include:

Endpoints never discovered because crawling was incomplete.

Authenticated areas never scanned because authentication or session management failed.

Rules disabled or thresholds set too high.

Payload encodings the application uses but the scanner does not reproduce.

Business-logic flaws that no signature can express, such as an insecure price calculation.

Vulnerabilities requiring several requests in a specific order.

False negatives are dangerous because a clean report is reassuring. Defences against them are coverage verification from the Sites Tree, a deliberately vulnerable control page that must produce a known alert, and a documented list of what was not tested.

> [!note+] A useful calibration trick
>
> Keep one known-vulnerable local page in the lab and scan it with the same policy before every real exercise. If the expected alert does not appear, the configuration is broken. This is a positive control and is the same idea used in laboratory science.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Alert filters

Alert filters change the risk, confidence, or status of alerts matching a rule, URL, or parameter. They are provided by an add-on and are available in the Automation Framework through the `alertFilter` job.

Use them for three purposes only:

Mark a confirmed false positive with a recorded reason.

Reduce the risk of an issue whose impact is lower in your specific application, again with a recorded reason.

Exclude a known and accepted behaviour from a report while keeping it in the session.

A filter that silently deletes an alert without a note is a governance problem. Reports should include an appendix listing filtered alerts and why.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Status and workflow

Many teams assign alerts a workflow status such as open, confirmed, false positive, or remediated. ZAP itself does not implement a full ticketing system, so this status is usually maintained in the report or an external tracker. What matters is that the status of each alert is traceable to a person and a decision.

A simple lab table works well:

| Alert | Risk | Confidence | Verdict | Evidence checked |
| --- | --- | --- | --- | --- |
| Missing header | Low | High | Confirmed | `curl -I` on five responses |
| SQL injection hint | High | Low | Investigating | Replay showed dynamic length |
| Version disclosure | Info | High | Accepted | Static asset only |

This kind of table forces the tester to make a decision rather than copying a scanner summary.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reporting alerts

Reports derive from the alert store and the message model. They should include:

A summary of counts by risk and confidence.

A scope statement naming the context and excluded paths.

A list of confirmed findings with reproduction steps.

A separate list of unconfirmed or filtered alerts with reasons.

The tool version, scan policy, and date.

A clear statement that automated alerts were manually validated, or that they were not.

See [[Report-Generation]] for the mechanics and [[Risk-and-Confidence]] for the rating logic.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Advanced topics

Deduplication matters when the same issue appears on hundreds of nodes. ZAP has options to merge related alerts and to cap alerts per rule. Use them to keep a report readable, but record how many occurrences were merged.

Retesting after a fix can be done by saving the session and rerunning only the relevant scanner. The API exposes a retest operation in current releases. Compare before and after with the same policy so the result is meaningful.

Automation can set an exit status based on alerts, which is how a pipeline fails a build on high-risk findings. See [[CICD-Integration]].

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Common errors

An alert with no evidence field usually comes from a rule that could only infer the issue. Treat it as low-confidence.

Hundreds of identical alerts indicate a noisy tree or an uncapped rule. Prune and cap, then re-report.

Alerts for out-of-scope URLs mean scan-only-in-scope is off or a session was reused. Check the context and start fresh.

A filtered alert still appears in a report because the filter was applied after generation, or the report template does not honour filters. Review the raw list.

"No alerts" on a known vulnerable app means the wrong user, a disabled policy, or a passive queue that never drained. Work through the verification checklist.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Defensive considerations

Alert validation is itself a defensive skill. The evidence fields teach what real attack traffic looks like: SQL metacharacters in query strings, script tags in form fields, path traversal sequences, and long repeated characters. A defender who recognises these in logs can triage quickly.

Remediation should always be tied to a confirmed alert, and the fix should be verified by replaying the exact evidence after the change. Filtering an alert is not remediation.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

Alerts are structured suspicions with evidence, risk, and confidence. Read all fields, validate against real messages, record verdicts, filter only with a reason, and never confuse a scanner count with a security verdict. The discipline of validating alerts is what turns automated scanning into trustworthy testing.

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

- [ZAP Alert Details](https://www.zaproxy.org/docs/alerts/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Alert Filters Add-on](https://www.zaproxy.org/docs/desktop/addons/alert-filters/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology) — OWASP, current. Accessed 2026-11-25.
