---
title: ZAP AJAX Spider
aliases:
  - AJAX Spider
  - SpiderAjax
tags:
  - web-security
  - zap
  - crawling
  - javascript
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP AJAX Spider

> [!info]+ Key idea
>
> The AJAX Spider drives a real headless browser through a web application, clicking elements and watching network traffic, so it can discover URLs that only exist after JavaScript runs. It is slower and heavier than the traditional Spider, but it is the only crawler that can handle modern single-page applications.

## Why a second spider is necessary

The traditional Spider reads raw HTML. A modern web application often delivers a small HTML shell whose content is created by JavaScript after load. Routes may be stored in client-side code, navigation may be produced by a framework, and links may appear only after a click or a scroll. The raw HTML contains almost nothing to follow, so the traditional Spider reports a one-page site.

The AJAX Spider takes a different approach. It launches a real browser (Chrome or Firefox), navigates to the seed URL, and repeatedly interacts with the page: clicking elements that look clickable, filling inputs, scrolling, and waiting for network activity to settle. Because it observes the resulting HTTP traffic through ZAP's proxy, every request the browser makes is added to the [[Sites-Tree|Sites Tree]] exactly as manual traffic would be.

This is why the two spiders are complementary rather than competing. Use the traditional Spider first because it is quick; use the AJAX Spider when the application is client-rendered. See [[Spider]] for the first step.

> [!warning]+ Authorized use only
>
> The AJAX Spider clicks things. In a lab that is fine, but on a real application it could submit a form, trigger a password reset, or place an order. Restrict it to local intentionally vulnerable applications, exclude logout and destructive paths through the [[Contexts|context]], and restore the target snapshot afterwards.

## Architecture of the AJAX Spider

The AJAX Spider add-on has three cooperating parts:

The controller lives inside ZAP. It starts a crawl through the desktop interface, the API, or an Automation Framework job, enforces limits, and feeds discovered URLs back into the model.

The browser is a headless instance of Chrome or Firefox driven through a WebDriver protocol. ZAP's Selenium support provides configuration for browser binaries and driver paths.

The proxy connection ensures that all browser traffic passes through ZAP, so discovery and passive scanning happen on the same messages a human would generate.

```mermaid
flowchart TD
    JOB["Spider job start and seed URL"]
    CONTROL["ZAP AJAX Spider controller"]
    BROWSER["Headless Chrome or Firefox"]
    PAGE["Rendered page DOM"]
    CLICK["Click scroll and input actions"]
    NETWORK["HTTP traffic through ZAP proxy"]
    TREE["Sites Tree nodes"]
    LIMITS["Max depth states duration browsers"]

    JOB --> CONTROL
    CONTROL --> BROWSER
    BROWSER --> PAGE
    PAGE --> CLICK
    CLICK --> NETWORK
    NETWORK --> TREE
    TREE --> CONTROL
    LIMITS --> CONTROL
```

The loop between controller, browser, and tree is the key idea. Each click produces traffic; each new URL can become the next page to explore. The limits box is essential because a rich client application can generate an unbounded number of states.

## Prerequisites and installation

The add-on is included in current ZAP distributions, but the browser and its driver must be present. On Kali Linux and Ubuntu 24.04:

```bash
# Install a supported browser and its driver
sudo apt update
sudo apt install -y chromium chromium-driver

# Confirm the binaries are discoverable
which chromium
which chromedriver
chromium --version
chromedriver --version
```

Important points:

- Browser and driver versions should match closely. A mismatch is the most common startup failure.
- ZAP's Selenium options let you set the browser binary and driver path explicitly if automatic detection fails.
- Firefox and geckodriver can be used instead; configure `browserId` accordingly.
- Headless mode needs no display server, which makes it suitable for CI containers.

In Docker, the official ZAP image does not always include a full browser installation; the packaged scan workflow usually launches a browser from a separate service or uses a build variant configured for it. Check the official Docker documentation for the image you are using rather than assuming a browser is present.

## Key options

The AJAX Spider exposes more tuning than the traditional spider because a browser is expensive to run.

Number of browsers controls parallel crawlers. More browsers cover more paths but consume memory and load the target harder. One is right for a lab.

Maximum crawl depth limits how many navigations away from the seed the crawler goes.

Maximum crawl states limits the total number of page states visited. This is the most effective guard against infinite scroll and calendar widgets.

Maximum duration stops the crawl after a fixed time, for example five minutes.

Event wait and reload wait control how long the crawler waits after an action and after a page load. Too short and it misses asynchronous requests; too long and the crawl becomes slow.

Click default elements and click elements once control which DOM elements are considered and whether an element may be clicked repeatedly.

Random inputs fills form fields with generated values when set. This can explore more paths but also submits forms; use it only in a lab.

Scope check forces the browser to stay inside the defined scope. Keep it enabled.

Logout avoidance tells the crawler to avoid links that look like logout actions. It is a useful second layer after context exclusions.

```bash
# Start an AJAX Spider scan through the API
curl -s -G 'http://127.0.0.1:8090/JSON/ajaxSpider/action/scan/?apikey=labkey' \
  --data-urlencode 'url=http://127.0.0.1/'

# Poll status until it reports finished
curl -s 'http://127.0.0.1:8090/JSON/ajaxSpider/view/status/?apikey=labkey'

# Read the discovered URLs
curl -s 'http://127.0.0.1:8090/JSON/ajaxSpider/view/results/?apikey=labkey'
```

The API also exposes setters for each option and a `scanAsUser` operation for authenticated crawling. Check the installed API catalogue for exact parameters; names are stable but availability of individual options changes with releases.

## Automation Framework job

A typical plan runs the traditional spider first, then the AJAX Spider, then drains the passive queue:

```yaml
jobs:
  - type: spider
    parameters:
      context: lab-app
      maxDepth: 3
  - type: spiderAjax
    parameters:
      context: lab-app
      maxCrawlDepth: 3
      maxCrawlStates: 100
      maxDuration: 5
      numberOfBrowsers: 1
      clickElemsOnce: true
  - type: passiveScan-wait
```

Verify parameter names against the official `spiderAjax` job documentation for the installed ZAP version. The values above are pedagogically sensible, not universal defaults.

The order matters. Running the traditional spider first populates the tree cheaply. The AJAX Spider then adds client-side routes. Draining the passive queue afterwards makes alerts from both crawls available to a later report job.

## Interpreting the results

The most useful comparison is tree before versus tree after. The AJAX Spider's value is the new branches it adds. Ask:

Did it find routes that the traditional spider missed? If yes, the application is client-rendered and the AJAX Spider is required in every future scan.

Did it submit forms and change application state? Check the local database or UI for new records, then clean up.

Did it follow a logout link and lose the session? Add an exclusion and a logged-out indicator check.

Did it leave the scope? Check the API results for unexpected hosts; if present, tighten scope checking.

Did it stall on a page with animated content? Reduce maximum states and duration, then exclude that page.

A useful lab exercise is to run both spiders against a local intentionally vulnerable JavaScript application, count nodes after each, and write a short comparison. That concretely demonstrates why crawling strategy affects scan coverage.

## Coverage, false negatives, and limits

The AJAX Spider is not omniscient. It cannot:

Discover endpoints that no client-side code references.

Guess unlinked administrative paths; that is the role of [[Forced-Browsing]].

Understand business logic that requires a specific sequence of actions.

Discover APIs described only in a specification; that is the role of definition imports.

Reliably click elements hidden behind complex gestures, iframes, or shadow DOM in every release.

It can also create false negatives indirectly: if the browser fails to start, the job may finish quickly with no results and still exit successfully unless a job test or `exitStatus` job checks the outcome. Always verify the result count rather than trusting an exit code alone.

## False positives and noisy states

Client-side crawling often generates similar URLs with different random tokens, timestamps, or tracking parameters. These multiply nodes and can cause active scan alerts against meaningless variants. Remediation:

Exclude noisy URL strings in the spider configuration.

Prune the Sites Tree before active scanning.

Set `clickElemsOnce` to reduce repeated actions.

Cap the number of states and duration.

The same alert repeated across dozens of near-identical nodes is a sign of a noisy tree, not of dozens of distinct vulnerabilities.

## Performance and resource management

A headless browser uses hundreds of megabytes of memory. In a CI container this can be the limiting factor. Practical controls:

Run one browser at a time unless the machine has ample memory.

Limit states and duration strictly in pipelines.

Remove the browser and driver from images that never run AJAX crawls.

Collect the crawl output as an artefact so a failed job can be diagnosed without rerunning it.

Set explicit timeouts on the job so a stuck page cannot block a build forever.

## Detection and defence

AJAX Spider traffic differs from human traffic: interactions are systematic, timing is regular, and many elements are clicked in quick succession. Server-side logs show a burst of navigations and API calls. A defender can detect this, but again the correct response is to confirm authorisation and then fix exposed issues.

A defensive improvement prompted by AJAX crawling is to remove undocumented routes from client-side bundles and to require authorisation on every API endpoint. If a route appears in a JavaScript bundle, assume an attacker will find it.

## Common errors

Browser fails to start usually means driver and browser versions differ, or a required library is missing. Check versions and run the browser manually in headless mode.

Status stays at zero means the seed URL is unreachable from the browser's network namespace, a frequent problem in Docker when the target is on the host.

No new URLs means the application may not actually require JavaScript, or scope checking blocked every discovered link.

The crawl ends the session means logout was clicked; add exclusions and enable logout avoidance.

Memory exhaustion means too many browsers or an unbounded state count. Reduce both.

The container has no browser installed. Add one in the image or use a separate browser service, following official Docker guidance.

## Summary

The AJAX Spider trades speed for realism. It drives a browser, so it sees client-rendered routes and form-driven navigation that raw HTML parsing misses. Bound it carefully, verify the URLs it adds, and combine it with the traditional spider, forced browsing, and definition imports for a complete picture of a local application's attack surface.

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

- [ZAP AJAX Spider Add-on Documentation](https://www.zaproxy.org/docs/desktop/addons/ajax-spider/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework spiderAjax Job](https://www.zaproxy.org/docs/desktop/addons/ajax-spider/automation/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Selenium Support Documentation](https://www.zaproxy.org/docs/desktop/addons/selenium/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Docker Documentation](https://www.zaproxy.org/docs/docker/) — ZAP Dev Team, current. Accessed 2026-11-25.
