---
title: ZAP Contexts
aliases:
  - ZAP Context
  - Contexts-ZAP
tags:
  - web-security
  - zap
  - scope
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Contexts

> [!info]+ Key idea
>
> A context is ZAP's definition of a testing boundary: a named set of URLs plus authentication, session management, user, and technology settings. It tells every scanner what is in scope and how to behave there, which is both a safety control and a correctness requirement.

## Why contexts exist

A browser visits many hosts in a single session: the application under test, a content delivery network, an identity provider, analytics, and documentation. A scanner that treated all of them equally would waste time, produce irrelevant alerts, and potentially send attack payloads to systems outside the authorised scope.

ZAP solves this with contexts. A context groups the URLs that belong to one target and attaches the settings that apply to them. Most ZAP features then have an "in scope" option: passive scanning can ignore out-of-scope messages, spiders can stay inside the context, and active scans can be restricted to in-scope nodes. In professional work the context is the formal expression of the rules of engagement. In a lab it is the guardrail that stops an experiment wandering onto the public internet.

> [!warning]+ Authorized use only
>
> Define the context before you browse, not after. If a context includes only `http://127.0.0.1/` and the lab application redirects to `http://192.168.56.10/`, add that address deliberately rather than widening the pattern to `.*`. Broad regular expressions are the most common cause of accidental out-of-scope traffic.

## What a context contains

A context consists of:

- A name, used in reports and automation plans.
- Include patterns: regular expressions that match URLs belonging to the context.
- Exclude patterns: regular expressions that remove URLs from the context even if an include pattern matches.
- A URL structure that records which nodes the context contains.
- Technology flags: a list of technologies the scanner should consider, which influences which rules run.
- An authentication method, such as form-based, script-based, JSON-based, browser-based, OAuth2, or none.
- A session management method, normally cookie-based or header-based.
- A logged-in indicator and a logged-out indicator: regular expressions that let ZAP recognise the current state.
- Users with credentials.
- An optional forced user.

This list shows why contexts are more than filters. They are the unit of authentication configuration, as described in [[Authentication-ZAP]] and [[Session-Management-ZAP]].

## Include and exclude patterns

Patterns are Java regular expressions matched against the URL. A typical lab context for an application on localhost uses a pattern anchored to the host:

```text
http://127\.0\.0\.1:8080/.*
```

A second application on a host-only network might use:

```text
http://192\.168\.56\.10/.*
```

Escaping the dots matters. An unescaped `.` matches any character, so `http://127.0.0.1` would also match strings such as `http://127x0y0z1`. Anchoring and escaping turn a loose guess into an exact boundary.

Exclude patterns solve specific problems. Logout URLs are a classic example: a spider that follows the logout link will destroy the session that the scanners depend on. An exclude pattern for `.*/logout.*` prevents that. Password-change endpoints, file downloads that stream large data, and deliberately slow endpoints are other good candidates.

```text
.*/logout.*
.*/SignOut.*
.*/download/.*
```

The order of reasoning is: include narrowly, then exclude precisely, then verify the resulting node list in the Sites Tree. A context that matches nothing is just as useless as one that matches everything.

> [!note]+ Regular expression basics for contexts
>
> `.*` means any sequence of characters, `\.` means a literal dot, `^` anchors the start, and `$` anchors the end. A pattern such as `^http://127\.0\.0\.1:8080/app/.*$` matches only paths beneath `/app/`. Test patterns with a small tool such as `grep -E` before putting them into a context, because a regex mistake directly changes what gets attacked.

## Creating a context in the desktop interface

The usual sequence is:

1. Browse the target once so the host appears in the Sites Tree.
2. Right-click the host and choose to include it in a new context.
3. Open the context settings and inspect the include pattern ZAP generated.
4. Tighten the pattern if it is broader than intended.
5. Add exclude patterns for dangerous or noisy paths.
6. Set the authentication method and session management method.
7. Add a user with dummy lab credentials.
8. Set the logged-in and logged-out indicators.
9. Verify by scanning as that user later.

Every step should be recorded in a lab notebook. In particular, write down the exact patterns, because a report that says "scope was the application" is not reproducible.

## Managing contexts through the API

The API exposes context operations under the `context` component. The following examples use a daemon with an API key; they are safe to run against a local lab ZAP instance.

```bash
# List existing contexts
curl -s 'http://127.0.0.1:8090/JSON/context/view/contextList/?apikey=labkey'

# Create a context named lab-app
curl -s 'http://127.0.0.1:8090/JSON/context/action/newContext/?apikey=labkey&contextName=lab-app'

# Add an include pattern to that context
curl -s -G 'http://127.0.0.1:8090/JSON/context/action/includeInContext/?apikey=labkey' \
  --data-urlencode 'contextName=lab-app' \
  --data-urlencode 'regex=^http://127\.0\.0\.1:8080/.*$'

# Add an exclude pattern
curl -s -G 'http://127.0.0.1:8090/JSON/context/action/excludeFromContext/?apikey=labkey' \
  --data-urlencode 'contextName=lab-app' \
  --data-urlencode 'regex=.*/logout.*'
```

Purpose of each call:

- `contextList` returns the names of configured contexts, which is the first thing to check in automation.
- `newContext` creates an empty context; it does not add any URLs.
- `includeInContext` adds a regular expression; it does not immediately add nodes, because nodes are added when traffic is observed.
- `excludeFromContext` adds an exclusion; it affects future matching and can remove previously included nodes from the context view.

A common automation error is creating the context after crawling. The crawler then had no scope information and may have visited out-of-scope links. Always configure the context first, either through the API or through an Automation Framework `environment` section.

## Contexts in the Automation Framework

The Automation Framework describes applications and contexts in the `environment` section of a YAML plan. A simplified plan looks like this:

```yaml
env:
  contexts:
    - name: lab-app
      urls:
        - http://127.0.0.1:8080/
      includePaths:
        - ^http://127\.0\.0\.1:8080/.*$
      excludePaths:
        - .*/logout.*
jobs:
  - type: passiveScan-config
    parameters:
      scanOnlyInScope: true
  - type: spider
    parameters:
      context: lab-app
  - type: passiveScan-wait
  - type: activeScan
    parameters:
      context: lab-app
```

The `urls` list seeds the Sites Tree; the include and exclude paths define the boundary; `scanOnlyInScope` makes the passive scanner honour it. The spider and active scan jobs name the context explicitly. This plan is illustrative and should be checked against the installed ZAP version, because job parameter names can change between releases.

The full framework supports far more jobs, including `spiderAjax`, `openapi`, `authentication`, `sessionManagement`, `alertFilter`, `report`, and `exitStatus`. The authoritative list is in the official Automation Framework documentation.

## Verification techniques

After configuring a context, verify it before scanning:

- Open the context dialog and read the include and exclude patterns character by character.
- Browse one in-scope page and one deliberately out-of-scope page in the lab, then confirm that only the first appears in the context's URL list.
- Run a spider restricted to the context and inspect the Sites Tree for unexpected hosts.
- Check the number of alerts with and without `scanOnlyInScope`; a large difference means the context is doing useful work.
- In automation, print `contextList` and `context` details at the start of the job so the log records what was actually scanned.

These checks take minutes and can prevent hours of meaningless results.

## Technology flags and why they matter

ZAP maintains a technology list per context: for example, HTML, JavaScript, MySQL, Apache, or specific frameworks. Scan rules declare the technologies they apply to, and the scanner can skip rules that do not match. Setting the flags accurately reduces noise and speeds up scans.

Technology detection is based on observed headers and content, so it improves as traffic is collected. Manual adjustment is appropriate when the lab application is known to use a technology that is not advertised, or when a deliberately misleading server header is present. Over-restricting technologies is a subtle way to create false negatives: a rule that would have found a flaw is never run.

## Common mistakes and misconceptions

Believing that the Sites Tree is the scope is a common mistake. The tree is what ZAP has seen; the context is what ZAP is allowed to act on. A URL can be in the tree but out of scope, and in that case an in-scope-only scan will ignore it.

Another misconception is that excluding a URL makes it safe. Exclusion only stops scanning; it does not fix the application and it does not stop a browser from browsing there.

A third mistake is using one context for several applications with different authentication. Users and sessions belong to contexts, so a mixed context tends to use the wrong cookies for half the target.

## Failure scenarios

If no URLs appear in the context, the include pattern does not match the URLs in the tree. Check protocol, host, port, and trailing slash.

If out-of-scope hosts are still scanned, `scanOnlyInScope` is disabled for that scanner, or the context pattern is too broad.

If authentication repeatedly fails, the login URL may have been excluded, or the logged-in indicator may match every page. See [[Authentication-ZAP]].

If a job in an automation plan reports "context not found", the context name in the job does not match the name in the environment section exactly. Names are case-sensitive.

## Defensive considerations

From the blue-team side, a context is a statement of intent. A well-scoped scan produces a small, explainable set of requests in server logs. A badly scoped scan produces a flood and may be mistaken for an attack. Keeping scope tight is therefore both ethically correct and operationally considerate.

Remediation of findings is independent of scope. An alert outside the agreed context should be reported as an observation if it is noticed, but it should not be actively probed without authorisation.

## Summary

Contexts are the safety and correctness boundary of ZAP. Define include patterns narrowly, exclude dangerous paths, attach the right authentication and session settings, verify the resulting URL list, and make every scanner honour scope. A scan without a verified context is a scan whose results you cannot fully trust.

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

- [ZAP Contexts Documentation](https://www.zaproxy.org/docs/desktop/ui/contexts/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Authentication Decision Tree](https://www.zaproxy.org/docs/authentication/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
