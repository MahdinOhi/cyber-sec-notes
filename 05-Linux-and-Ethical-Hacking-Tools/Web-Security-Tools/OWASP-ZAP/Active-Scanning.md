---
title: ZAP Active Scanning
aliases:
  - Active Scanning
  - Active-Scanning-ZAP
tags:
  - web-security
  - zap
  - scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Active Scanning

> [!info]+ Key idea
>
> Active scanning sends deliberately modified requests to a known target and compares responses with a baseline to look for vulnerabilities. It finds far more than passive analysis, but it generates real traffic with real side effects, so it belongs only in an authorised lab and always needs manual confirmation.

## What active scanning actually does

An active scan takes a URL and parameter from the [[Sites-Tree|Sites Tree]] and applies a set of rules. Each rule constructs one or more malicious-looking values, sends them, and examines the response. Examples include appending a single quote to a parameter to provoke a database error, replacing a value with a script tag to see whether it is reflected, inserting a path traversal sequence to test file access, or sending a long string to check for length handling.

The scanner builds a baseline first: it sends a benign request and records the normal status code, response length, and sometimes a hash of the body. Later responses are compared with that baseline. A difference is a signal, not a conclusion. Dynamic pages, personalised content, random tokens, and rate limiting all create differences unrelated to the injected value. This is the root of most false positives, a theme developed further in [[Risk-and-Confidence]] and [[Alerts-ZAP]].

> [!warning]+ Authorized use only
>
> Active scans can create database rows, send emails, delete records, invalidate sessions, or crash a fragile application. Run them only against local intentionally vulnerable applications such as DVWA or OWASP Juice Shop on a private network. Exclude logout, password change, payment, and destructive endpoints from scope. Take a snapshot before scanning so the lab can be restored.

## Prerequisites before the first active scan

An active scan without preparation is a reliable way to waste time. The prerequisites are:

A working proxy and recorded traffic, covered in [[Proxy-ZAP]].

A [[Contexts|context]] that defines narrow scope and excludes dangerous paths.

A populated [[Sites-Tree|Sites Tree]] from browsing and spiders. An empty tree means nothing to scan.

Authentication configured with a lab user and a verified logged-in indicator, covered in [[Authentication-ZAP]].

A passive queue that has drained, so existing results are complete.

A fresh snapshot of the target virtual machine.

## Starting a scan from the desktop interface

The safest first scan is a subtree, not a whole host. Right-click a directory in the Sites tab, choose the active scan option, and accept the default policy. Watch the progress panel: it shows requests sent, alerts raised, and the current rule.

For a beginner, the most instructive exercise is to scan one known vulnerable page, such as DVWA's SQL injection form set to low security, and then read the resulting alert and its evidence in full. Seeing a real payload and the server's error response teaches more than a hundred definitions.

## Starting a scan through the API

The API exposes active scan operations under the `ascan` component. A typical sequence is to confirm the target is in the model, start a scan, poll progress, then retrieve alerts.

```bash
# Show what is currently in the Sites Tree
curl -s 'http://127.0.0.1:8090/JSON/core/view/sites/?apikey=labkey'

# Start an active scan of one local URL
curl -s -G 'http://127.0.0.1:8090/JSON/ascan/action/scan/?apikey=labkey' \
  --data-urlencode 'url=http://127.0.0.1/vulnerabilities/sqli/'

# Poll the scan status; scanId is returned by the previous call
curl -s 'http://127.0.0.1:8090/JSON/ascan/view/status/?apikey=labkey&scanId=1'

# List alerts once the scan has finished
curl -s 'http://127.0.0.1:8090/JSON/alert/view/alerts/?apikey=labkey'
```

Purpose of each call:

- `core/view/sites` verifies the target URL is known to ZAP. If it is missing, add it through browsing or the spider first.
- `ascan/action/scan` queues a scan and returns a scan identifier. The URL must be in the Sites Tree or the call may be rejected.
- `ascan/view/status` reports progress as a percentage; poll rather than sleeping a fixed time.
- `alert/view/alerts` returns the alert store, which can be filtered by URL or risk in a script.

Browser-based automation can start a scan as a configured user using the `scanAsUser` operation. This matters when the application requires authentication; see [[Authentication-ZAP]].

## Scan policies, strength, and threshold

Every active rule belongs to a scan policy. A policy assigns two values to each rule:

Attack strength controls how many payload variations the rule tries. Low sends a small set, medium a moderate set, and high a large set. Higher strength increases coverage and time, and increases the chance of side effects.

Alert threshold controls how convincing the evidence must be before an alert is raised. Low raises alerts on weak signals, high requires strong signals. Lowering the threshold increases both detection and false positives.

| Change | Effect on coverage | Effect on time | Effect on false positives |
| --- | --- | --- | --- |
| Higher attack strength | More payloads tried | Longer | Roughly unchanged, more evidence |
| Lower alert threshold | More findings | Slightly longer | Higher |
| Higher alert threshold | Fewer findings | Slightly shorter | Lower |
| More threads | Same rules, faster | Shorter | Unchanged, more target load |

A sensible lab progression is: run with default policy first, then increase strength on the specific rules relevant to the vulnerability you are studying. Changing every rule to high strength at once produces a slow scan and a noisy report.

The policy is also where "insane" or "thorough" presets come from in some releases. Preset names vary; check the installed version rather than relying on a memorised label.

## How rules decide: baselines and oracles

Understanding the decision process makes alerts much easier to judge. A rule generally follows this sequence:

1. Send the original request and record the baseline response.
2. Send a modified request with a payload.
3. Compare status, length, timing, headers, and body content with the baseline.
4. If a predefined condition is met, raise an alert with the payload and the differing response as evidence.

Different vulnerability classes use different conditions. Reflection checks look for the payload in the response body. Error-based checks look for database error strings. Boolean blind checks compare two responses that should differ only if a condition is true. Time-based checks measure elapsed time. Out-of-band checks wait for a callback from the target to a controlled service. These techniques are examined in detail in the SQLMap series, especially [[Detection-Techniques]] and [[Boolean-Based-Blind]].

The comparison is fragile. A page containing a random CSRF token changes length on every request. A search page returns different results for different payload strings. A rate limiter returns a different status after twenty requests. All of these can be mistaken for a vulnerability. This is why active scan results are leads and why manual replay of the exact evidence is mandatory.

## Controlling risk to the target

Several settings reduce the chance of harm:

Exclude dangerous URLs through the context. This is the most important control.

Set a maximum scan duration and maximum rule duration so a stuck scan cannot run forever.

Reduce the number of concurrent threads when the lab application is lightweight. More threads mean more load.

Add a delay between requests if the application or its container becomes unstable.

Use a scan policy with a limited rule set when testing a specific feature, instead of all rules.

Disable rules that perform denial-of-service style tests unless specifically authorised even within the lab.

Snapshots are the final safety net. A vulnerable VM should be restored to its pre-scan state between experiments.

## Interpreting results responsibly

An active alert contains a URL, a parameter, an attack value, and evidence. To validate one:

Open the message in History and confirm the exact request that was sent. Replay it manually with a browser or the requestor. Change one thing at a time and observe whether the signal follows the payload. If the same difference appears with an obviously harmless value, the signal is probably caused by page dynamics, not by the vulnerability.

Record the verdict. A confirmed finding should have a short, reproducible description. A false positive should have a reason, for example "response length changes because of a rotating token". Filter only after recording, as described in [[Alerts-ZAP]].

> [!note+] True positives still need impact analysis
>
> Detecting that a payload changes a response is not the same as demonstrating data access. In a lab you can safely go further, for example by using a dedicated tool on a deliberately vulnerable page. On a real engagement, impact analysis must stay within the agreed rules of engagement.

## False positives and false negatives together

It is tempting to think that lowering thresholds only increases false positives. It also reduces false negatives, which are missed real vulnerabilities. The trade-off is unavoidable:

A false positive is an alert for something that is not actually vulnerable. Causes include dynamic content, unrelated error messages, caching, redirects, and misleading server responses.

A false negative is a real vulnerability the scanner did not report. Causes include uncrawled endpoints, failed authentication, a rule that does not cover the technology in use, a custom encoding the scanner cannot reproduce, and thresholds set too high.

A good tester manages both. Lower thresholds and wider crawling reduce false negatives but increase noise; manual verification and careful filtering remove the noise without losing findings. Never filter an alert you have not examined.

## Defensive considerations

Active scan traffic is detectable. Server logs show bursts of requests with unusual query strings, repeated SQL and script syntax, high request rates from a single client, and many 404 responses. The `User-Agent` often identifies ZAP, though it can be changed. An intrusion detection system may flag the pattern.

For a defender, a scan is a free security assessment if it is authorised and an incident if it is not. The correct response to an unexpected scan is to capture logs, identify the source, confirm authorisation, and then remediate anything the scan exposed. Blocking the scanner without fixing the flaw leaves the application just as vulnerable.

## Common errors

The scan reports "URL not found in Sites Tree" means the target was never discovered. Browse it or add it through an import job.

The scan finishes immediately with no alerts may mean all rules are disabled in the selected policy, the URL is out of scope, or the logged-in indicator is wrong so every request returns the login page.

The application becomes unresponsive usually means too many threads, a destructive rule, or a target that cannot handle the load. Stop the scan, restore the snapshot, and reduce concurrency.

Alerts appear only for the login page means authentication failed. Verify by opening a scanned message and checking whether it contains session cookies and application content.

The same alert appears hundreds of times means maximum alerts per rule is too high or the tree has many similar nodes. Prune the tree and aggregate in the report.

## Summary

Active scanning is powerful because it tests behaviour rather than appearance. It requires a prepared model, a narrow scope, working authentication, and a policy chosen for the task. Its output is evidence to be checked, not a verdict. Run it first against a deliberately vulnerable local app, learn to read the evidence, and only then widen the scope of your experiments.

## Verification and evidence for ZAP work

Every ZAP activity, from proxying a single page to running a full automation plan, should be accompanied by a short verification record. The reason is structural: ZAP's features all read from and write to one shared model, and a failure early in the flow produces a plausible-looking but empty result at the end. A scan can complete, exit with code zero, and generate a report that says nothing about the application, simply because traffic never reached the model or a context excluded every URL.

The first verification step is to confirm that messages arrived. Open the History tab, or call the core API endpoint that lists messages, and check that the requests you expected are present with the expected method, URL, and status. If they are absent, no amount of tuning will help. The second step is to confirm that the Sites Tree contains the nodes you intend to test and that those nodes are inside the defined context. A URL can be visible in the tree and still be excluded from an in-scope-only scan. The third step is to confirm the passive queue has drained before reading alerts or generating a report, because passive rules are asynchronous.

The fourth step applies when authentication is involved. Open one scanned message and check that it contains the session cookie or token and that the response shows authenticated content rather than a login form. A scan of the login page is the most common source of a misleading clean result. The fifth step is to validate alerts manually: open the underlying message, read the evidence field, replay the request with a harmless value, and decide whether the signal follows the condition or comes from page dynamics. ZAP separates risk from confidence precisely because a finding can be high impact and weakly evidenced, or trivially confirmed and unimportant.

The sixth step is to write down the settings that produced the result: the ZAP and add-on versions, the context patterns, the scan policy and thresholds, the user identity, the spiders and techniques used, and whether a fresh session was started. Without these details a result cannot be reproduced. The seventh step is to state limitations explicitly, naming the endpoints not discovered, the areas that required authentication that failed, and the checks that were not run.

These seven steps are quick once learned and they apply equally to manual browsing, passive analysis, active scanning, automation plans, and API-driven pipelines. They turn a tool that produces many alerts into an instrument whose output you can defend. They also make remediation verifiable: after a fix, repeat the identical steps with a fresh session and confirm that the specific evidence you recorded is gone.

Keep the evidence in a protected local directory. ZAP sessions and reports can contain cookies, captured request bodies, internal URLs, and error text. Redact before sharing, and delete the artefacts during lab cleanup along with any temporary browser profile that trusts the ZAP root certificate.
## Putting the feature in context

It is easy to learn ZAP as a set of unrelated screens: a proxy tab, a sites tree, a scan dialog, an alerts list, a report wizard. The model described at the start of this series makes those screens into one system. Traffic enters through the proxy or an import, becomes a message, is inserted into the sites tree, is analysed by passive rules, and becomes a candidate for crawling and active scanning. Alerts attach to messages and nodes, and reports read from that same store. Automation and the API simply drive the same components without the graphical interface.

Seen this way, every feature has a clear input and output, and every failure has a location. If a report is empty, ask whether the model was empty. If the model is empty, ask whether traffic arrived. If traffic arrived but nothing is in scope, inspect the context patterns. If scanning produced no alerts, inspect the policy and the logged-in indicator. This is faster and more reliable than randomly changing settings.

The same perspective explains why the recommended lab sequence matters. Start with manual browsing to understand the application and to populate the model. Add crawling to extend coverage. Run passive analysis continuously, then active scanning in the lab. Validate alerts by hand. Only then automate the sequence so that a pipeline repeats a process you already understand. Automating an misunderstood process merely produces wrong results faster.

For the beginner, the most valuable habit is to look at the actual request and response behind every claim. ZAP makes this unusually easy: the History tab stores the raw exchange, the request editor can replay it with a single change, and the API can retrieve a message by identifier. A student who reads real messages will understand HTTP, security headers, cookies, and injection far better than one who only reads alert titles.

The ethical boundary stays constant throughout. All of this work belongs on local intentionally vulnerable applications and private lab networks. Never widen a context to include a public host to see what happens. Never use real credentials. Clean up sessions, browser profiles, certificates, reports, and containers when the exercise ends.
## References

- [ZAP Active Scan Documentation](https://www.zaproxy.org/docs/desktop/addons/active-scan/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Alert Details](https://www.zaproxy.org/docs/alerts/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [OWASP ZAP Test Scans](https://www.zaproxy.org/docs/scans/) — ZAP Dev Team, current. Accessed 2026-11-25.
