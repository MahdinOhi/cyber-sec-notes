---
title: ZAP Automation Framework
aliases:
  - Automation Framework ZAP
  - ZAP AF
tags:
  - web-security
  - zap
  - automation
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Automation Framework

> [!info]+ Key idea
>
> The Automation Framework runs a complete ZAP test from one YAML plan: define the environment, configure scanning, crawl, wait, scan, filter, report, and set an exit code. It is the recommended way to automate ZAP for anything more complex than a quick one-shot command, and it is not tied to a particular container technology.

## What the framework is

ZAP offers several automation paths: ZAPit for a quick reconnaissance scan, Quick Start command line options for simple scans, Docker packaged scans for flexible container-based runs, the Automation Framework for general-purpose declarative plans, and the API and daemon mode for full programmatic control. The official "Automate ZAP" page recommends the Automation Framework for most non-trivial work.

The framework is built into recent ZAP releases and the stable Docker image. It is plugin-based: add-ons contribute jobs, so the available job list grows over time. A plan is a YAML document with an `env` section that describes applications and contexts, and a `jobs` list that runs in order. Each job has a `type`, optional `parameters`, and optional `tests` that validate the outcome.

> [!warning]+ Authorized use only
>
> An automation plan can scan every URL it is given. Define the environment narrowly with explicit include and exclude patterns, use dummy credentials injected at runtime, and target only local intentionally vulnerable applications in this textbook. A copied plan with a broad pattern can attack systems the author never intended.

## Plan structure

The minimal shape is:

```yaml
env:
  contexts:
    - name: lab-app
      urls:
        - http://127.0.0.1/
      includePaths:
        - ^http://127\.0\.0\.1/.*$
      excludePaths:
        - .*/logout.*
jobs:
  - type: spider
    parameters:
      context: lab-app
  - type: passiveScan-wait
  - type: report
    parameters:
      template: traditional-html
      reportDir: /tmp/zap-report
```

Explain the pieces:

The `env` section defines one context named `lab-app` with a seed URL and narrow include and exclude patterns. Everything later refers to that context by exact name.

The `spider` job discovers URLs through the context. It runs first so later stages have a model to work with.

The `passiveScan-wait` job blocks until the passive queue is empty, so alerts from discovered pages are complete.

The `report` job writes a report from the current model.

This example illustrates structure. Job parameter names change between releases; verify against the official documentation for the installed ZAP version before using a plan in a pipeline.

## The environment section

The environment defines what the plan is allowed to act on. It can contain:

Contexts with names, seed URLs, include paths, exclude paths, technology flags, authentication, session management, logged-in and logged-out indicators, and users.

A global `failOnWarning` setting that affects whether warnings fail the plan. Note that the framework exits with 2 when there are warnings even if this is false.

Other application definitions such as browser clients for client-side integrations.

Creating the environment first is the single most important safety practice. If the context is created by a later job or through the API after crawling has started, early discovery may already have gone out of scope.

## Job catalogue

The framework supports a large set of jobs. The important ones for this textbook are:

Discovery: `spider`, `spiderAjax`, `spiderClient`, `openapi`, `soap`, `graphql`, `postman`, `import`, `requestor`.

Scanning: `passiveScan-config`, `passiveScan-wait`, `activeScan-config`, `activeScan-policy`, `activeScan`, `sequence-activeScan`.

Authentication support: `authentication` configuration in the environment, `sessionManagement`, and add-on jobs for browser, client script, and OAuth2 authentication.

Result control: `alertFilter`, `prune`, `exitStatus`, `report`, `export`.

Utility: `delay`, `script`, `insights`, `replacer`.

The `addOns` job has been deprecated and no longer does anything. Add-ons are installed instead with ZAP command-line options such as `-addoninstall`, `-addonuninstall`, and `-addonupdate` combined with `-cmd -autorun`.

```bash
# Update add-ons and run a plan in one command
zap.sh -addonupdate \
  -addoninstall example-1 \
  -cmd -autorun /path/to/zap.yaml
```

Replace the example add-on identifier with a real one from the official marketplace. The command shape is verified from the official Automation Framework documentation; specific add-on IDs are not asserted here.

## Job order and dependencies

Order is meaningful. A plan that runs `activeScan` before `spider` will scan only whatever was in the session already. A plan that generates `report` before `passiveScan-wait` may omit alerts still in the queue. A plan that runs `alertFilter` after `report` will produce a report containing alerts the filter was meant to suppress.

A sensible general order is:

1. environment and authentication setup
2. import definitions if available
3. passiveScan-config
4. spider, spiderAjax, or both
5. passiveScan-wait
6. activeScan-config and activeScan
7. passiveScan-wait again if the active scan produced new messages
8. alertFilter
9. exitStatus
10. report

Some plans place `report` before `exitStatus`; either order works as long as the report reflects the final alert set. Tests on jobs can validate intermediate results, for example that a spider found more than zero URLs.

## Running a plan

From a desktop ZAP installation:

```bash
# Run a plan and close ZAP when it finishes
zaproxy -cmd -autorun /path/to/zap.yaml
```

From the official Docker image, mounting the plan and an output directory:

```bash
docker run --rm \
  -v "$PWD/zap.yaml:/zap/wrk/zap.yaml" \
  -v "$PWD/reports:/zap/wrk/reports" \
  ghcr.io/zaproxy/zaproxy:stable \
  zap.sh -cmd -autorun /zap/wrk/zap.yaml
```

Important points:

- `-cmd` runs headlessly and exits when the plan completes.
- `-autorun` names the YAML file.
- The container's working directory is normally `/zap/wrk`, so the plan and outputs should be mounted there.
- A target running on the host may not be reachable from the container by `127.0.0.1`; use the host gateway or a shared Docker network. This is a very common source of empty crawls.

Exit values from a command-line plan are 0 for success, 1 for an error, and 2 for warnings. The `exitStatus` job can override this based on alerts, which is how CI gating works.

## Job tests

Jobs can include tests that check their own outcome. A test might assert that the number of discovered URLs exceeds a threshold, that a scan completed, or that an alert count is below a limit. This turns a plan from "do these steps" into "do these steps and prove they worked".

Tests matter because a plan can exit successfully while doing nothing: a spider with a wrong seed URL finds zero pages, an active scan with all rules disabled raises zero alerts, and a report with an empty model is still produced. Without tests, a pipeline looks green and the scan was meaningless.

A useful beginner plan includes at least one test on the spider result and one on the alert result. Exact test syntax is documented in the official Job Tests page and should be checked for the installed release.

## Exposing credentials safely

Automation plans often need login credentials. Three approaches, from worst to best:

Hard-coded passwords in the YAML file. This is unacceptable outside a throwaway lab and risky even there because plans are frequently copied into repositories.

Environment variables referenced through the framework's substitution mechanism. This keeps secrets out of the file. Check the official documentation for the exact substitution syntax in the installed version.

A secret manager that injects values at runtime through a wrapper script. This is the professional approach.

Regardless of method, redact credentials from logs and reports. ZAP records login requests in the message history, so a report template that includes request bodies may expose a password. Review a sample report before sharing it.

## Debugging a plan

Practical techniques:

Run with verbose logging to see which job started and what parameters it received.

Check the ZAP home directory for log files; the desktop interface shows the location, and the API exposes it.

Add a `requestor` or `spider` test early so a broken environment fails fast.

Confirm the context contains URLs before the scan with a read-only API call from a parallel script, or with a job test.

Check add-on availability: a job whose add-on is missing is skipped or errors, depending on version.

Watch for warnings in the exit code: 2 means warnings, which are easy to miss if a CI step only checks for non-zero.

## Comparing automation options

| Option | Best for | Complexity | Container tied |
| --- | --- | --- | --- |
| ZAPit | Quick reconnaissance | Very low | No |
| Quick Start CLI | Simple one-URL passive scan | Low | No |
| Docker packaged scans | Fast container-based scans | Low to medium | Yes |
| Automation Framework | Most serious automation | Medium | No |
| API and daemon | Custom orchestration and integration | High | No |

The framework is the middle ground: declarative, portable, and flexible without requiring a custom controller script.

## Security limitations

The framework cannot add understanding. It cannot decide that a business-logic finding is important, it cannot verify that a low-confidence alert is real, and it cannot scan endpoints nobody discovered. It automates a process, not judgement.

It also inherits the correctness of its configuration. A wrong context, a missing user, or a stale session file produces a plausible-looking but useless run. This is why tests and verification are part of the plan, not optional extras.

Finally, a plan is code. Store it under version control, review changes to scope patterns, and treat a change to `includePaths` with the same care as a change to firewall rules.

## Summary

The Automation Framework turns ZAP into a repeatable pipeline: define a narrow environment, run discovery, drain the passive queue, scan, filter with reasons, report, and gate on results. Keep jobs in a defensible order, add tests so a silent no-op cannot pass, inject credentials safely, and remember that automation accelerates a process but does not replace validation.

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

- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework Add-on Help](https://www.zaproxy.org/docs/desktop/addons/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automate Overview](https://www.zaproxy.org/docs/automate/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Docker Documentation](https://www.zaproxy.org/docs/docker/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
