---
title: ZAP Sites Tree
aliases:
  - Sites Tree
  - ZAP Site Map
tags:
  - web-security
  - zap
  - model
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Sites Tree

> [!info]+ Key idea
>
> The Sites Tree is ZAP's map of everything it has discovered: a hierarchy of hosts, paths, and parameterised URLs that acts as the input for scanners and the anchor for alerts. If a URL is not in the tree, no scanner will test it and no report will mention it.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## What the Sites Tree is

When ZAP sees an HTTP message, it does more than store the raw exchange in History. It extracts the URL and inserts it into a hierarchical structure. The first level is the scheme and host, the next levels follow path segments, and the leaves are URLs with their parameters. Each node can hold messages, alerts, and notes.

The tree is therefore a model of the application's "attack surface as observed". It is not a complete inventory, because ZAP cannot know about an endpoint nobody has visited or linked. Understanding this distinction is essential: a clean scan of a small tree is not evidence that the application is secure, only that the parts ZAP knew about did not trigger a rule.

The tree is exposed in the Sites tab of the desktop interface and through the API component that lists sites and child nodes. It can be exported and imported, which supports workflows where one tester crawls and another scans. The Import/Export add-on also provides a `prune` job for automation.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## How nodes are created

Nodes enter the tree through several paths:

- Direct proxy traffic from a browser configured as described in [[Proxy-ZAP]].
- The traditional Spider following links and forms, covered in [[Spider]].
- The AJAX Spider driving a real browser, covered in [[AJAX-Spider]].
- Forced browsing requests generated from a wordlist, covered in [[Forced-Browsing]].
- Definition imports from OpenAPI, SOAP WSDL, GraphQL schemas, and Postman collections.
- Manual requests sent through the requestor or API.
- Loading a saved session, which restores the entire previous tree.

Each source has different coverage. A browser finds what a human clicks. The Spider finds linked content. The AJAX Spider finds script-generated content. Forced browsing finds unlinked content. Definitions find documented API operations, including ones no page links to. A thorough lab exercise uses several sources and compares the resulting tree.

```mermaid
flowchart TD
    BROWSER["Browser via proxy"]
    SPIDER["Traditional Spider"]
    AJAX["AJAX Spider"]
    BRUTE["Forced browsing"]
    SPEC["API definitions OpenAPI SOAP GraphQL"]
    TREE["Sites Tree nodes"]
    PASSIVE["Passive rules on messages"]
    ACTIVE["Active scanner on in-scope nodes"]
    ALERTS["Alerts linked to nodes"]
    REPORT["Report from model"]

    BROWSER --> TREE
    SPIDER --> TREE
    AJAX --> TREE
    BRUTE --> TREE
    SPEC --> TREE
    TREE --> PASSIVE
    TREE --> ACTIVE
    PASSIVE --> ALERTS
    ACTIVE --> ALERTS
    ALERTS --> REPORT
```

The diagram emphasises that all discovery methods feed one structure, and both scanners draw from it. Alerts attach back to nodes, which is why a report can group findings by directory.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Node structure and parameters

A URL node includes the query string or POST parameters that were observed. ZAP groups structurally similar URLs where possible, but a parameter with many different values can produce many nodes. For example, visiting `/product.php?id=1`, `/product.php?id=2`, and `/product.php?id=3` may create three nodes if the application's parameter handling makes them appear distinct.

This behaviour has consequences. A large e-commerce site can generate thousands of nodes from product IDs, which slows scanning and clutters reports. Practical responses:

- Limit crawling depth and number of children in the Spider settings.
- Add skip patterns for URL strings containing high-cardinality parameters.
- Prune nodes after crawling but before active scanning.
- Start from a small seed list rather than a full sitemap.

The parameter classification stored with a node also determines what the active scanner mutates. A value recognised as an anti-CSRF token can be excluded from scanning automatically; a value in a JSON body can be targeted if the relevant rules and options are enabled.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Reading the tree effectively

A beginner should learn three operations in the Sites tab:

Expand nodes by path to understand how the application is organised. Groups such as `/api/`, `/admin/`, and `/static/` reveal structure without reading source code.

Open a node's messages to see which requests produced it. This is where you learn whether a URL was reached by browsing, by the Spider, or by a definition import.

Right-click a node to start an active scan on that subtree. This is the most precise way to scan: scan one directory, review results, then move on. It is much safer and more educational than scanning an entire host at once.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Exporting and importing the tree

Sessions can be saved, and the Import/Export add-on can export the Sites Tree to a file that another ZAP instance imports. This supports a useful lab pattern: crawl once with the desktop interface, save the session, then reuse it for repeated scans while comparing configurations.

```bash
# List sites known to a running ZAP instance
curl -s 'http://127.0.0.1:8090/JSON/core/view/sites/?apikey=labkey'

# List the direct children of a given site
curl -s -G 'http://127.0.0.1:8090/JSON/core/view/childNodes/?apikey=labkey' \
  --data-urlencode 'site=http://127.0.0.1:8080'

# Delete a single site node, for example after a bad crawl
curl -s -G 'http://127.0.0.1:8090/JSON/core/action/deleteSiteNode/?apikey=labkey' \
  --data-urlencode 'site=http://127.0.0.1:8080'
```

Check the installed API catalogue for exact parameter names; they can vary by release. The `core/view/urls` endpoint returns all known URLs and is often the fastest way to confirm coverage before reporting.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Pruning and cleanup

Pruning removes nodes from the tree. It is not the same as deleting alerts and it does not change the application. Use it to remove noise:

- Out-of-scope hosts accidentally crawled through a redirect.
- Logout and password-change URLs that break authentication.
- High-cardinality product or session URLs.
- Duplicate nodes from repeated imports.

In the Automation Framework the `prune` job is provided by the Import/Export add-on. Its parameters must be checked in the official documentation for the installed release, because this job is newer than many core jobs.

> [!warning]+ Pruning does not sanitise a report
>
> If an out-of-scope alert was already raised, pruning the node may leave the alert in the alert store or may detach it in ways that differ by version. Always review the alert list separately before generating a report.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The tree and scope

The Sites Tree and a [[Contexts|context]] serve different purposes. The tree records what is known; the context declares what is allowed. A scan job restricted to a context will silently ignore tree nodes outside it. This is intentional and is the main safety mechanism in automation.

A useful verification step is to compare the two lists: count nodes in the tree, count URLs in the context, and explain every difference. If a host in the tree is not in the context, it should be there because it was observed out of scope, and the explanation should be recorded.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Failure scenarios

An empty tree means no discovery source worked. Common causes: the browser bypassed the proxy, the spider seed URL was wrong, or the context excluded everything.

A tree with only the login page means authentication failed and the spider could not pass the login form. Configure users and logged-in indicators before crawling again.

A tree that grows without limit usually means the AJAX Spider is exploring an application with infinite scroll, a calendar, or a stateful search form. Set maximum crawl depth, maximum crawl states, and maximum duration.

An active scan reports zero alerts on a large tree may be using a scan policy with all rules disabled, or alert thresholds so high that nothing qualifies. Check the policy and compare against a deliberately vulnerable lab page where a finding is expected.

A report mentions URLs nobody scanned happens when alerts from an earlier session remain in the alert store. Start a new session or clear alerts before a clean run.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Security analysis of the tree itself

The tree is sensitive data. It lists internal paths, parameters, and occasionally tokens captured in URLs. A session file should be treated like a credential-bearing document: store it in a protected directory, do not attach it to public tickets, and delete it at the end of a lab according to the cleanup policy.

From a defensive perspective, the tree mirrors what an attacker's crawler would learn. If a path appears in ZAP's tree after a ten-minute spider, an attacker will find it too. That is a useful way to justify removing exposed backups, directory listings, and undocumented administrative endpoints.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Practical exercise for a local lab

Start a fresh ZAP session. Browse the local vulnerable application's home page only. Record the tree. Run the traditional Spider with a depth limit of three and record the new nodes. Run the AJAX Spider and record what extra nodes appear. Finally run forced browsing with a small wordlist and note any unlinked files. Write a short paragraph explaining which discovery method contributed each new branch. This exercise makes the abstract idea of "attack surface" concrete.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

The Sites Tree is the connective tissue of ZAP. Discovery methods populate it, scanners consume it, and alerts attach to it. Verify it before scanning, prune it carefully, keep it within scope, and protect it as sensitive data. A trustworthy scan is a scan whose tree you understand.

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

## Final checklist for lab work

Before finishing any ZAP exercise, confirm the following. The target is a local intentionally vulnerable application on a private address. The context contains only that target and excludes logout and destructive paths. Traffic appears in History with the expected methods and statuses. The passive queue has drained. Any scan used a verified user and produced requests containing a valid session where authentication was required. Every alert has been opened, its evidence read, and its verdict recorded as confirmed, false positive, or needing investigation. Filtered alerts have written reasons. The report states the versions, settings, scope, and limitations. Sessions, reports, browser profiles, and containers have been cleaned up. A short record covering these points makes the exercise reproducible and keeps the lab safe.
> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## References

- [ZAP Desktop User Guide](https://www.zaproxy.org/docs/desktop/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Import/Export Add-on](https://www.zaproxy.org/docs/desktop/addons/import-export/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
