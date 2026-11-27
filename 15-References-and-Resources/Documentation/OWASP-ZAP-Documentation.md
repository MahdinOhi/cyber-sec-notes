---
title: OWASP ZAP Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - zap
  - web-security
  - proxy
url: https://www.zaproxy.org/docs/
related_modules:
  - "07-Web-Security"
  - "08-Penetration-Testing"
  - "11-Identity-and-Access-Management"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# OWASP ZAP Documentation

> [!info]+ Key idea
>
> The official OWASP ZAP documentation explains the proxy, spiders, active and passive scanning, contexts, API, and add-ons. This note shows how to use it for authorized web security labs.

> [!warning]+ Authorized targets only
>
> Use ZAP against applications you own or have explicit permission to test. Active scanning can change a target. Use local labs or the intentionally vulnerable applications described in OWASP material.

## Introduction

OWASP ZAP is an open-source web application security scanner. It can act as an intercepting proxy, crawl applications, and run passive and active checks. It is maintained by the OWASP ZAP project and documented at `zaproxy.org/docs`, which was fetched successfully on 2026-11-27.

The documentation covers the desktop application, the command-line interface, the daemon mode, the API, contexts, authentication, and the add-on marketplace. A learner can start with the desktop interface and move to automation later.

This note explains the documentation. It does not replace the OWASP ZAP cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.

## Reference record

| Field | Value |
|---|---|
| Official organization | OWASP ZAP project |
| Documentation name | OWASP ZAP documentation |
| Official URL | https://www.zaproxy.org/docs/ |
| Purpose | Document proxy, scanning, crawling, contexts, authentication, API, and add-ons |
| Main sections | Getting started, desktop UI, CLI, daemon, API, contexts, scan policies, add-ons, HUD |
| Important technical topics | Passive scanning, active scanning, spider, AJAX spider, authentication, alerts, script console |
| Version information | ZAP releases have version numbers; use documentation matching your installation |
| Target audience | Web security learners, developers, testers, automation engineers |
| Recommended starting point | Getting started guide and the user interface tour |
| Related vault modules | `07-Web-Security`, `08-Penetration-Testing`, `11-Identity-and-Access-Management`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Scanning can affect targets; results need review; add-ons vary in maturity |
| Last verified | 2026-11-27 |

## Main sections

### Getting started

The getting started material explains installation, launching ZAP, and configuring a browser. It covers the proxy listener and the certificate needed for HTTPS inspection. A learner should complete this first.

### Desktop interface

The desktop documentation explains the main panes: sites tree, history, request and response panels, and the alert list. Understanding the panes makes everything else easier.

### Spiders and scanning

The spider crawls links. The AJAX spider handles applications that rely heavily on client-side scripting. Passive scanning checks traffic without sending extra requests. Active scanning sends crafted requests and must be used only in authorized labs.

### Contexts and authentication

A context defines a set of URLs and rules for a target. Authentication configuration lets ZAP sign in to a lab application. The documentation explains how to define a logged-in indicator.

### API, CLI, and daemon

ZAP can run headless through a command-line interface and daemon. The API documentation describes endpoints for automation. A learner should master the desktop workflow before automating it.

### Add-ons and HUD

The marketplace provides add-ons. The HUD injects controls into the browser for quick testing. The documentation explains installation and limits.

## Important technical topics

### Passive versus active scanning

Passive scanning analyses observed requests and responses. It is safe for a target because it does not send new requests. Active scanning sends tests and can affect application state. The documentation states this clearly. A learner should begin with passive scanning and only enable active scanning in a lab they control.

### Alerts and confidence

ZAP alerts include a risk level and a confidence level. The documentation explains both. A learner should review the evidence attached to an alert and confirm it manually. An automated alert is a lead, not a conclusion.

### Spider scope

Spiders follow links. Without a scope, they can wander outside the intended target. The documentation explains how to set an include and exclude scope. This is a safety control as well as a usability feature.

### Authentication

Authenticated scanning requires a valid login and a way to detect the logged-in state. The documentation explains form-based authentication and session handling. Use a dedicated test account with synthetic data.

### API and automation

The API allows scripted scans. The documentation describes the API endpoints and authentication. A learner should use it only after understanding the desktop workflow, because automation reproduces both good and bad configuration.

```text
https://www.zaproxy.org/docs/
```

The documentation portal is the entry point. Individual pages cover each feature.

## Navigating the documentation

The following diagram shows a safe workflow from setup to review.

```mermaid
flowchart TD
  A["Lab web application"] --> B["Configure the browser proxy"]
  B --> C["Define a narrow context"]
  C --> D["Browse and review history"]
  D --> E["Run passive scanning"]
  E --> F{"Active scan authorized"}
  F -->|Yes| G["Run active scan in the lab"]
  F -->|No| H["Stop at passive results"]
  G --> I["Review alerts manually"]
  H --> I
  I --> J["Record findings"]
```

The authorization decision is a branch in the diagram. That is deliberate. Passive and active scanning are not equivalent, and the learner must make an explicit choice.

A practical sequence for a first lab looks like this. Open the documentation. Configure the browser proxy. Define a narrow context for the lab application. Browse two pages. Review the history. Run passive scanning. Open one alert and inspect its evidence. Record the result.

```text
1. Configure the proxy
2. Define a narrow context
3. Browse the lab application
4. Run passive scanning
5. Review one alert
6. Record the observation
```

No alert details are fabricated. The result depends on your lab application and ZAP version.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Documentation home | All sections | Starting a search |
| Getting started | Installation and proxy setup | First session |
| User interface guide | Panes and views | Understanding the tool |
| Spider documentation | Crawling configuration | Finding pages |
| Passive scanning | Safe checks | First analysis pass |
| Active scanning | Intrusive checks | Authorized labs only |
| Contexts | Scope and authentication | Defining a target |
| API documentation | Automation endpoints | Scripted scans |

> [!warning]+ Scope matters
>
> Set a narrow context before scanning. A broad scope can send test requests to systems outside your lab. Stop the scan if the target is unexpected.

## Practical example

A learner wants to review one passive alert. Set up the lab browser and proxy. Define a narrow context. Browse one page. Run passive scanning. Open an alert and read its evidence. Compare the finding with the relevant OWASP cheat sheet. Record whether the finding is confirmed or a false positive.

```text
1. Set a narrow context
2. Browse one lab page
3. Run passive scanning
4. Open one alert
5. Compare with OWASP guidance
6. Record the conclusion
```

The documentation explains the tool. OWASP material explains the risk. The lab supplies the evidence.

## Target audience and prerequisites

ZAP documentation suits learners with basic HTTP knowledge. The getting started material is beginner friendly. Automation and add-on development suit advanced learners. A learner should read `[[OWASP-Documentation]]` before interpreting findings.

## Reliability and limitations

The ZAP documentation is a primary source maintained by the project. It matches the release it describes. Add-ons are maintained separately and may have their own documentation.

Automated scanning is not a substitute for understanding. Alerts need review. A scanner can miss logic flaws entirely. The documentation states these limits. A learner should use ZAP to support analysis, not replace it.

## Recommended starting point

Read the getting started guide and set up a lab browser profile. Browse one page and review the history. Run passive scanning and inspect one alert. Record the observation. Only then read the active scanning documentation and decide whether your lab permits it.

For a commercial alternative, read `[[Burp-Suite-Documentation]]`. For the risk vocabulary, read `[[OWASP-Documentation]]`.

## Related vault notes

- [[Burp-Suite-Documentation]] — an alternative web testing platform.
- [[OWASP-Documentation]] — risk categories used to interpret alerts.
- [[Python-Documentation]] — used for custom automation with the ZAP API.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `07-Web-Security/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Is ZAP free? The project publishes ZAP as open source. Check the official site for current details and add-on terms.

What is the difference between passive and active scanning? Passive scanning observes traffic. Active scanning sends crafted requests. Only use active scanning with authorization.

Why did a scan produce many alerts? A broad scope or a noisy application can produce many results. Narrow the context and review each alert.

## Common mistakes

The first mistake is running active scanning outside a narrow context. A broad context can lead to requests sent to unintended hosts. The documentation explains how to define include and exclude rules. Set them before scanning.

The second mistake is treating an alert as a confirmed vulnerability. Alerts include evidence and confidence. A learner should review the request and response and confirm the behaviour. OWASP cheat sheets help with interpretation.

The third mistake is automating a scan before understanding the desktop workflow. Automation reproduces configuration, including mistakes. Learn the interface first. Then read the API and command-line documentation.

The fourth mistake is using a personal browser profile. ZAP installs a certificate to inspect HTTPS. Use a dedicated lab profile and remove it afterwards.

## Practice plan

A learner can follow a clear order. Configure the proxy. Define a narrow context. Browse one application page. Review the history. Run passive scanning. Open one alert and inspect the evidence. Record whether the alert is confirmed.

For deeper study, move from passive scanning to the spider, then to Repeater-style manual requests if the tool provides them in your version. Read the current documentation for feature names, because the interface changes between releases.

Pair the work with `[[OWASP-Documentation]]`. Each alert category has an OWASP counterpart. Reading both sources teaches what the tool found and what the risk means.

Compare the workflow with `[[Burp-Suite-Documentation]]`. The two tools share concepts but differ in interface and configuration. Knowing both makes a learner more adaptable.

Keep lab applications local. Stop the scan if the target changes unexpectedly. Record the ZAP version with every result.

## Deep dive: four areas of the tool

### Contexts

A context defines a set of URLs and the rules for a target. The documentation explains include and exclude patterns. A learner should create one context per lab application. This keeps scope narrow and results organized.

Authentication configuration belongs in a context. A learner should use a dedicated test account. The logged-in indicator tells ZAP whether a session is valid.

### Spiders

The spider follows links to discover pages. The AJAX spider handles applications that generate content through client-side scripting. The documentation explains when each is useful. A learner should run a spider only inside a narrow context.

Record the number of pages discovered. A small result may mean the spider stopped early. The documentation explains the settings that control depth.

### Alerts and evidence

An alert contains a request, a response, a risk level, and a confidence level. The documentation explains these fields. A learner should read the evidence and confirm the behaviour manually. A finding without evidence is not useful in a report.

Pair each alert with an OWASP cheat sheet. The tool tells you what it saw. OWASP tells you why it matters.

### Automation

The command-line, daemon, and API documentation describes how to run ZAP without the desktop interface. A learner should master the desktop workflow first. Automation reproduces configuration, including mistakes.

Keep automation scripts in a lab directory. Use synthetic targets and remove results when the exercise ends.

## Verification record and scope

The official documentation address was reached on 2026-11-27. It is recorded in the references. Verification here means the address was reached. It does not mean every feature page was rechecked.

No ZAP version is asserted in this note. The tool changes often, and feature names can move between releases. A learner should check the installed version before relying on a specific interface description.

The documentation describes the tool. It does not grant permission to scan. Use a local lab application and keep a written scope. Set a narrow context before any active scan.

The documentation also does not define web vulnerabilities. Use `[[OWASP-Documentation]]` for risk categories and the cheat sheets for prevention guidance. A scanner alert is a lead that must be understood in context.

Add-ons are maintained separately. A learner should read the add-on description before installing one, because an add-on can see intercepted traffic. Remove it when the lab ends.

## Scope and limitations

The documentation describes the tool. It does not grant permission. A narrow context is both a usability setting and a safety control. Set it before browsing or scanning.

Alerts are leads. A learner should read the request and response evidence, then confirm the behaviour. `[[OWASP-Documentation]]` explains the risk categories. Without that context, an alert is just a label.

The spider discovers pages. It does not understand business logic. A low page count may mean the spider stopped early. Read the documented settings before concluding that an application is small.

Automation reproduces configuration. A learner should master the desktop workflow first. Scripts should use synthetic targets and should be removed when the lab ends.

Add-ons can read intercepted traffic. Review an add-on before installing it. Remove it when the exercise finishes. Keep the browser profile separate from personal accounts.

## Final note on study order

Begin with the desktop workflow. Configure the proxy, define a context, and browse one page. Read the history before running any scan. A learner who understands the requests can interpret the alerts.

Move next to passive scanning, which does not send extra requests. Then use the spider to discover more of the application. Active scanning comes last and only inside a narrow context with authorization.

Keep a short record for each alert. Write the request, the evidence, your conclusion, and the OWASP category. State whether the finding was confirmed or rejected. That record turns a scan into a learning exercise.

## Closing note

ZAP is maintained as an open-source project. Its documentation reflects the current release. A learner should check the installed version before following an interface description from an older guide. Feature names and menu paths change between releases, so record the version alongside every note.

Keep scan results in the lab only. They may contain sensitive responses from the test application. Delete them when the exercise is complete and the report has been written.

## References

- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP ZAP project. Accessed 2026-11-27.
