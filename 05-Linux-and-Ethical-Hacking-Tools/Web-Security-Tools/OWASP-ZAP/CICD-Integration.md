---
title: ZAP in CI/CD
aliases:
  - ZAP CI Integration
  - CICD-Integration-ZAP
tags:
  - web-security
  - zap
  - automation
  - devops
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP in CI/CD

> [!info]+ Key idea
>
> Integrating ZAP into a pipeline means running a declarative plan against a local or staging build, publishing the report as an artefact, and using an exit status job to fail the build on findings that meet an agreed threshold. It makes scanning repeatable, but it does not replace manual validation.

## Why put a scanner in a pipeline

A scanner run by hand happens when someone remembers. A scanner in a pipeline happens on every build. That difference turns security testing from an event into a feedback loop: a developer introduces a flaw, the pipeline flags it, and the fix is made while the change is still fresh.

ZAP fits pipelines well because it is free, headless-capable, containerised, and controllable from one YAML file. The official project documents several automation options, and GitHub Marketplace contains packaged scans from verified creators. This note focuses on the general pattern rather than a specific vendor's YAML syntax, because pipeline syntax changes faster than ZAP itself.

> [!warning]+ Authorized use only
>
> A pipeline must target an environment you own: a local build, a staging instance in a private network, or a container started by the job itself. Never point a pipeline at production or at a third-party system. Active scans can change application state; use a disposable database and dummy data.

## What a pipeline needs

A working ZAP CI step has five ingredients:

A target that is reachable from the runner. In Docker-based pipelines this is the hardest part, because `127.0.0.1` inside the ZAP container is the container itself, not the host or a sibling container.

A plan that defines a narrow environment and a job order, as described in [[Automation-Framework]].

Credentials injected at runtime, never hard-coded, as described in [[Authentication-ZAP]].

An artefact location that survives the job, so the report can be inspected after the runner is discarded.

An exit status policy that matches the team's risk tolerance.

## Starting the target and the scanner together

A common pattern is to start the application under test as a service container on a shared Docker network, then run ZAP on the same network.

```bash
# Create a dedicated network for the lab scan
docker network create zap-lab-net

# Start a local intentionally vulnerable application on that network
docker run -d --name juice-shop --network zap-lab-net \
  -p 3000:3000 bkimminich/juice-shop

# Run ZAP on the same network, targeting the application by container name
docker run --rm --network zap-lab-net \
  -v "$PWD/zap.yaml:/zap/wrk/zap.yaml" \
  -v "$PWD/reports:/zap/wrk/reports" \
  ghcr.io/zaproxy/zaproxy:stable \
  zap.sh -cmd -autorun /zap/wrk/zap.yaml
```

In the plan, the target URL becomes `http://juice-shop:3000/` rather than `http://127.0.0.1:3000/`. Container name resolution is the normal fix for the "empty crawl" problem in CI.

Replace the image name with an application you are authorised to run. The example uses a well-known intentionally vulnerable application for learning purposes.

## The plan used by the pipeline

A CI plan should be deterministic and bounded:

```yaml
env:
  contexts:
    - name: staging-lab
      urls:
        - http://juice-shop:3000/
      includePaths:
        - ^http://juice-shop:3000/.*$
      excludePaths:
        - .*/logout.*
jobs:
  - type: passiveScan-config
    parameters:
      scanOnlyInScope: true
  - type: spider
    parameters:
      context: staging-lab
  - type: passiveScan-wait
  - type: activeScan
    parameters:
      context: staging-lab
  - type: passiveScan-wait
  - type: report
    parameters:
      template: traditional-html
      reportDir: /zap/wrk/reports
      reportFile: zap-ci.html
  - type: exitStatus
    parameters:
      threshold: high
```

The `spider` job populates the model, the waits ensure passive results are present, the `activeScan` tests parameters, and the `exitStatus` job sets the exit code from alerts at or above the configured threshold. Verify exact parameter names for `exitStatus` in the installed add-on documentation; releases differ.

Bound the scan with job parameters or a time limit so a slow build cannot hang forever. A CI scan that takes three hours will be disabled by the team within a week.

## Exit codes and gating

ZAP's own command-line exit values are 0 for a clean plan, 1 for an error, and 2 for warnings. The `exitStatus` job overrides this based on scan results, which is what makes a build fail on vulnerabilities.

A practical gating policy for a lab:

Fail on high-risk confirmed alerts.

Warn on medium-risk alerts.

Report low-risk and informational alerts without failing.

This policy should be written down, because a gate that fails on every informational alert will be bypassed. A gate is a social contract as much as a technical setting.

> [!note+] Automated alerts are not confirmed alerts
>
> CI cannot validate findings. An `exitStatus` job sees risk levels, not human verdicts. A mature pipeline either scans a stable target where thresholds have been tuned, or treats failures as investigation tickets rather than proof of a vulnerability.

## Publishing artefacts

A report that nobody opens has no value. Pipeline configuration should:

Publish the HTML report as a downloadable artefact.

Publish the JSON report for dashboards and trend tracking.

Keep the scan log for diagnosing false negatives.

Record the ZAP version, add-on versions, and plan file hash with the artefact so results are reproducible.

Retain artefacts according to the organisation's policy; lab artefacts should be deleted during cleanup.

## Handling flaky scans

CI scans are more fragile than local ones. Common sources of flakiness:

The application container starts slowly and the spider hits a connection refused page. Add a health check or a `delay` job.

The application has a random landing page and the baseline for comparison changes each run. Seed deterministic data.

Authentication tokens expire during the scan. Verify re-authentication and use a stable lab user.

AJAX crawling depends on a headless browser that is missing or incompatible. Pin browser and driver versions.

The target resets between jobs, so alerts from a previous run persist in a reused session. Start a fresh session every time.

A plan that fails intermittently is worse than one that is slow: it trains the team to ignore failures. Prefer a smaller, stable scan over a broad, flaky one.

## Performance in a pipeline

Pipelines have time budgets. Practical controls:

Limit spider depth and children.

Use definition imports such as OpenAPI instead of crawling when a specification is available.

Keep the AJAX Spider optional or run it on a nightly schedule rather than every commit.

Restrict the active scan policy to rules relevant to the application's technology, using context technology flags.

Run one browser and a modest thread count.

Store the session as an artefact if a later job needs to continue the scan.

A useful split is a fast passive-only scan on every commit and a full active scan on a nightly schedule. This keeps feedback quick while still getting deeper coverage regularly.

## Authentication in a pipeline

Credentials must be injected at runtime. Whichever mechanism the framework supports in the installed version, the rule is the same: the plan in version control contains a reference, not a secret.

A lab wrapper can export a variable and rely on substitution:

```bash
export ZAP_LAB_PASSWORD='lab-only-password'
zap.sh -cmd -autorun /zap/wrk/zap.yaml
```

The plan then refers to the variable using the substitution syntax documented for the installed ZAP release. Do not copy a syntax from an old blog post without checking it, because this area has changed.

Also remember that login requests are recorded in the session and may appear in reports. Redact before publishing artefacts.

## Security considerations

A pipeline that scans automatically can itself be attacked. Risks include:

A pull request changing the plan's include patterns to point at an external host, turning the pipeline into a distributed scanner. Review changes to plans like any other security-sensitive code.

A malicious branch changing the target URL. Pin the target in a protected configuration rather than in branch-controlled files.

Credentials leaking into logs. Mask variables in the CI system and review artefact contents.

Running the scanner with excessive privileges. Give the container only the network access it needs.

These are good reasons to keep the scan configuration in a protected file, separate from ordinary application code.

## Verification checklist

Before trusting a CI scan:

Confirm the target URL resolves from inside the ZAP container.

Confirm the context includes only the intended host.

Confirm a known-vulnerable control page produces its expected alert.

Confirm the report artefact contains alerts and a scope statement.

Confirm the exit code changes when the threshold is crossed.

Confirm no secrets appear in the published artefacts.

## Comparison with alternatives

ZAPit and Quick Start are simpler but offer little control over scope or gating. Docker packaged scans are convenient and flexible but tie the process to containers. Native CI actions from the marketplace are easy to add but hide details. The Automation Framework is the most portable option and the one whose behaviour can be fully reviewed in a text file.

## Summary

CI integration is the Automation Framework plus packaging: a reachable target, a bounded plan, injected credentials, published artefacts, and an exit status policy. Prefer stability over breadth, keep plan changes under review, verify with a positive control, and treat automated alerts as leads that still need human confirmation.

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
## References

- [Automate ZAP](https://www.zaproxy.org/docs/automate/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Docker Documentation](https://www.zaproxy.org/docs/docker/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP GitHub Actions Marketplace](https://github.com/marketplace?query=zap&verification=verified_creator) — GitHub, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
