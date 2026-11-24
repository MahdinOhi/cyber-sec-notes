---
title: ZAP Report Generation
aliases:
  - ZAP Reports
  - Report-Generation-ZAP
tags:
  - web-security
  - zap
  - reporting
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Report Generation

> [!info]+ Key idea
>
> ZAP reports are exported views of the session model, not new scans. Generation reads stored messages, sites, and alerts, which means a report is only as trustworthy as the model: drain the passive queue, verify alerts, then export in the format the audience needs.

## What a report actually contains

A ZAP report normally includes:

An executive summary with counts of alerts by risk level.

A scope statement describing which URLs were in the context and which were excluded.

A methodology section naming the tool version, scan policy, spiders, and dates.

Detailed findings, each with a name, risk, confidence, URL, parameter, description, attack, evidence, and solution.

An appendix listing filtered or suppressed alerts and the reasons.

Optionally, the full list of messages or the Sites Tree.

The report is assembled from the alert store and message history. It does not rerun any rule, so generating a report is fast and repeatable. It also means that generating a report from an empty session produces a clean-looking but meaningless document.

> [!warning]+ Authorized use only
>
> Reports can contain captured credentials, session tokens, internal URLs, and database error text. Treat them as sensitive documents. Redact secrets before sharing, store them in a protected location, and delete lab reports during cleanup according to the lab policy.

## Available formats and templates

ZAP supports several output routes:

The Report Generation add-on provides templates such as a traditional HTML report, a more modern HTML report, JSON, XML, and Markdown, and supports custom templates. Template names change as add-ons evolve.

The core API exposes endpoints that return HTML, JSON, XML, and Markdown reports. These are useful when a build script needs a quick artefact without installing extra templates.

The Import/Export add-on can export messages as HAR files and export or import the Sites Tree, which is useful as an evidence appendix rather than a human-readable report.

| Format | Best used for | Caution |
| --- | --- | --- |
| HTML | Human readers and management summaries | May include request bodies with secrets |
| JSON | Machine processing and dashboards | Needs a schema check before parsing |
| XML | Integration with older tooling | More verbose than JSON |
| Markdown | Version-controlled documentation | Large reports become hard to read |
| HAR | Full traffic evidence | Very large, contains all headers and cookies |

## Generating a report in the desktop interface

The usual steps are to open the report generation dialog, select a template, choose the output directory and filename, decide whether to include all alerts or only those in scope, and generate. The interface normally offers a preview of the template configuration.

Before generating:

Confirm the passive queue is empty; the interface usually shows the number of records left to scan.

Confirm alerts have been validated, as described in [[Alerts-ZAP]].

Confirm the session contains the expected URLs; a quick look at the Sites tab is enough.

Redact any credential-bearing request if the template includes message bodies.

## Generating a report through the API

Always list templates first, because names depend on installed add-ons:

```bash
# List available report templates
curl -s 'http://127.0.0.1:8090/JSON/reports/view/templates/?apikey=labkey'

# Inspect one template's configuration options
curl -s -G 'http://127.0.0.1:8090/JSON/reports/view/templateDetails/?apikey=labkey' \
  --data-urlencode 'template=traditional-html'

# Generate the report
curl -s -G 'http://127.0.0.1:8090/JSON/reports/action/generate/?apikey=labkey' \
  --data-urlencode 'template=traditional-html' \
  --data-urlencode 'reportDir=/tmp/zap-report' \
  --data-urlencode 'reportFile=zap-lab-report.html'
```

Purpose of the calls:

- `templates` returns identifiers and names, so a script does not hard-code a possibly missing template.
- `templateDetails` shows which parameters the template accepts, such as whether to include a description or which sections to show.
- `generate` writes the file into `reportDir` with the given name. The directory must exist and be writable by the ZAP process, which in Docker means it must be mounted.

The legacy core endpoints provide a simpler alternative:

```bash
# Legacy endpoints returning a complete report in a chosen format
curl -s 'http://127.0.0.1:8090/OTHER/core/other/htmlreport/?apikey=labkey' -o report.html
curl -s 'http://127.0.0.1:8090/OTHER/core/other/jsonreport/?apikey=labkey' -o report.json
```

These are convenient for a quick artefact but offer less control over sections and branding.

## Report generation in the Automation Framework

A plan usually ends with a report job, sometimes preceded by an alert filter and an exit status job:

```yaml
jobs:
  - type: passiveScan-wait
  - type: activeScan
    parameters:
      context: lab-app
  - type: passiveScan-wait
  - type: alertFilter
    parameters:
      context: lab-app
  - type: report
    parameters:
      template: traditional-html
      reportDir: /zap/wrk/reports
      reportFile: lab-scan.html
  - type: exitStatus
    parameters:
      threshold: high
```

Verify parameter names against the installed add-on documentation. The `report` job reads from the model exactly as the API call does, and the `exitStatus` job sets the process exit code from the remaining alerts.

A common ordering mistake is placing `report` before the second `passiveScan-wait`. Active scans generate new messages, which generate new passive alerts; without the second wait, those alerts may be missing.

## Writing a concise lab report

A scanner report is evidence, not a conclusion. A good lab write-up adds a short human section at the top:

The scope: one local application at a specific address, with exclusions listed.

The method: ZAP version, context, users, spiders run, active policy, and date.

The controls: a known-vulnerable page used as a positive control.

The results: number of alerts by risk and confidence, with validated findings listed separately from unconfirmed ones.

The limitations: endpoints not discovered, areas requiring authentication that failed, and techniques not used.

The remediation: specific changes and a verification step that replays the evidence after the fix.

This structure makes the difference between a file full of alerts and a document another person can act on.

## Redaction and sensitive data

Reports can expose:

Session cookies and bearer tokens in request headers.

Passwords in login request bodies.

Database error messages with internal paths and hostnames.

Personal data returned by the application.

A pre-sharing checklist:

Open the generated HTML in a browser and search for the lab password and token value.

Check whether request bodies are included; if so, decide whether they are necessary.

Remove or mask secrets rather than merely deleting the visible line in an editor, because the same value may appear in several places.

Store the unredacted evidence separately if needed for remediation, with restricted access.

## Verification steps

To verify a report is complete:

Count alerts in the API before generation and compare with the report summary.

Check that the scope statement matches the context used during the scan.

Check that the report contains the positive-control alert; if it does not, the configuration was broken.

Open three random findings and confirm the evidence matches the corresponding message in History.

Check that filtered alerts appear only in the appendix and have reasons.

Check that the file opens correctly in its intended viewer.

## Common errors

The report is empty means the session had no alerts, the context excluded everything, or the report was generated from a different session instance.

Alerts appear in the API but not in the report means the template filters them, the alert filter was applied, or the report was generated before the queue drained.

The file cannot be written means the output directory does not exist or the ZAP process lacks permission; in Docker this means the directory was not mounted.

Template not found means the add-on is missing or the name is misspelled. List templates first.

A generated report contains a password means the template includes request bodies. Change the template or redact the output before sharing.

A JSON report cannot be parsed means the output is actually an error page from the API, often caused by a missing key or wrong path. Inspect the first lines.

## Defensive considerations

A report is the handover point between testing and remediation. If it is vague, the application stays vulnerable. If it is overly alarming, readers stop trusting it. Precise risk language, clear evidence, and honest limitations serve defence better than a large number.

From an operational perspective, reports are also artefacts that an attacker would value: they list exact vulnerable paths and payloads. Store and share them accordingly.

## Summary

Report generation exports the model. Drain the passive queue, validate alerts, choose an appropriate template, generate from the same session that was scanned, verify counts and scope, redact secrets, and accompany the file with a short human explanation of what was and was not tested. A report is a communication tool, not a trophy.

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
## Final checklist for lab work

Before finishing any ZAP exercise, confirm the following. The target is a local intentionally vulnerable application on a private address. The context contains only that target and excludes logout and destructive paths. Traffic appears in History with the expected methods and statuses. The passive queue has drained. Any scan used a verified user and produced requests containing a valid session where authentication was required. Every alert has been opened, its evidence read, and its verdict recorded as confirmed, false positive, or needing investigation. Filtered alerts have written reasons. The report states the versions, settings, scope, and limitations. Sessions, reports, browser profiles, and containers have been cleaned up. A short record covering these points makes the exercise reproducible and keeps the lab safe.
## Closing reminder

A report is a communication artefact, and its value comes from the accuracy of its scope statement and the honesty of its limitations as much as from its finding list. Generate it from the same session that was scanned, verify the counts against the API, redact secrets, and keep the unredacted evidence in a protected lab location. The same discipline applies to API-driven runs: confirm state with a view call before an action call, poll for completion, publish the artefacts, and shut the daemon down cleanly.
## References

- [ZAP Report Generation Add-on](https://www.zaproxy.org/docs/desktop/addons/report-generation/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework report Job](https://www.zaproxy.org/docs/desktop/addons/report-generation/automation/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP HAR and Import/Export Documentation](https://www.zaproxy.org/docs/desktop/addons/import-export/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Reporting](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
