---
title: ZAP Forced Browsing
aliases:
  - Forced Browsing ZAP
  - ZAP Directory Brute Force
tags:
  - web-security
  - zap
  - discovery
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Forced Browsing

> [!info]+ Key idea
>
> Forced browsing requests paths from a wordlist instead of following links. It finds files and directories that exist but are not linked: backups, administrative panels, configuration files, and forgotten development endpoints. In ZAP this is done with add-ons such as DirBuster or by feeding wordlists through the requestor, and the results become nodes in the Sites Tree.

## What forced browsing means

A spider follows links. Forced browsing ignores links and guesses paths. It sends a request for each word in a list: `/admin/`, `/backup.zip`, `/phpmyadmin/`, `/.git/config`, and thousands of other possibilities. A response that differs from the application's standard "not found" page suggests the path exists.

The technique is also called directory brute forcing or content discovery. It is complementary to crawling because a path can exist without being linked. Developers leave test endpoints in production, backup archives in web roots, and administrative interfaces with predictable names. Forced browsing is how those are found.

> [!warning]+ Authorized use only
>
> Forced browsing generates a large number of requests very quickly. Run it only against a local intentionally vulnerable application on a private network. Never use it against a public site or a third-party system. Exclude paths that trigger expensive operations, and keep request rates modest so a small lab container is not overwhelmed.

## How existence is decided

The core difficulty is not sending requests; it is interpreting responses. Many applications return HTTP 200 with a friendly "page not found" page instead of a 404 status. A naive tool would report every guess as a finding.

ZAP and its discovery add-ons address this with negative-response detection:

Status code matching treats configured codes as "not found". The Nikto series covers a similar idea in its own `-404code` and `-404string` options.

Body matching treats a known string or pattern as "not found". A page containing "The page you requested could not be found" is a negative response even with status 200.

Length and similarity comparison groups responses by size or content fingerprint, so a cluster of similar pages is likely the error template.

Redirect handling decides whether a 302 to the login page means an existing protected path or a generic catch-all rule.

The practical rule is to determine the application's error behaviour first by requesting a path that certainly does not exist, then configure the tool to treat that response as negative. Skipping this step is the main source of meaningless results.

```mermaid
flowchart TD
    WORDLIST["Wordlist of candidate paths"]
    REQUESTS["Send one request per candidate"]
    BASELINE["Baseline request to a nonexistent path"]
    COMPARE["Compare status length body and redirect"]
    POSITIVE["Candidate differs from negative response"]
    TREE["Add to Sites Tree"]
    VERIFY["Manually verify candidate"]

    WORDLIST --> REQUESTS
    BASELINE --> COMPARE
    REQUESTS --> COMPARE
    COMPARE --> POSITIVE
    POSITIVE --> TREE
    TREE --> VERIFY
```

The diagram shows why a baseline is part of the process: without a known negative response, there is nothing to compare against.

## Tools inside the ZAP ecosystem

ZAP's main distribution has historically included a DirBuster-style interface, and the add-on catalogue also contains content-discovery extensions. Availability changes between releases, so check the installed add-ons rather than assuming a particular menu name.

The general workflow is the same regardless of the add-on:

1. Right-click the target in the Sites Tree and choose a forced browse or directory brute force option.
2. Select a wordlist. Small purpose-built lists are better than huge generic lists in a lab.
3. Set the number of threads and a delay if the target is fragile.
4. Define the negative-response rule after testing a nonexistent path.
5. Start the scan and watch for new nodes appearing in the tree.
6. Manually verify each candidate before treating it as a finding.

For a fully scripted approach, the Automation Framework `requestor` job can send a prepared list of requests, and the import add-ons can bring in URL lists. A small Python script using the `requests` library is also acceptable for learning, but it should route through ZAP's proxy so results enter the model.

## Building and using a small lab wordlist

A huge wordlist is not educational. A short list of twenty to fifty paths is enough to demonstrate the technique and keeps the lab fast.

```text
admin
backup
backup.zip
config
config.php
db
dev
.git/HEAD
.htaccess
index.bak
logs
phpmyadmin
private
robots.txt
sitemap.xml
sql
test
uploads
webadmin
```

Save this as a local file. Each candidate is appended to the base URL. For an application at `http://127.0.0.1/`, the tool requests `http://127.0.0.1/admin`, `http://127.0.0.1/backup.zip`, and so on.

A Bash loop can demonstrate the principle without any special tool. It is deliberately slow and is for learning only:

```bash
# Educational demonstration only, against a local lab target
BASE='http://127.0.0.1'
while read -r path; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "$BASE/$path")
  printf '%s %s\n' "$code" "$path"
done < lab-wordlist.txt
```

Purpose and limitations:

- `curl -s -o /dev/null -w '%{http_code}'` prints only the status code, discarding the body.
- The loop reads one path per line from `lab-wordlist.txt`.
- This does not detect soft 404s, does not follow redirects intelligently, and does not enter results into ZAP. It exists to show what forced browsing does at its core. Use ZAP's add-on for real work.

## Verifying candidates

A positive response is a lead, not proof. Verification steps:

Open the URL manually in the lab browser through the proxy and confirm the content is what the path name suggests.

Check whether the response is the error template with a different status code; compare its body with the baseline.

Check whether the path requires authentication. A redirect to login means it is protected, which is still useful information about the attack surface.

If a file is found, determine whether it contains sensitive data. A `backup.zip` in a web root is a finding; a harmless `robots.txt` is not.

Record the exact path, status code, response length, and a short description. Avoid guessing what a file contains; download it in the lab and inspect it.

## Common findings and their meaning

Backups and source archives indicate a deployment hygiene problem. They may contain credentials, configuration, or source code.

Administrative panels that are reachable without authentication indicate an access-control problem.

Version-controlled metadata such as `.git/` or `.svn/` directories can expose entire repository history.

Configuration and log files may reveal internal hostnames, paths, or credentials.

Upload directories with directory listings enabled may expose user files.

Development and test endpoints may have weaker security than production code.

Each of these needs a remediation entry: remove the file, restrict access, fix deployment pipelines, or add authentication.

## False positives

Forced browsing is unusually prone to false positives because applications love custom error pages. Typical causes:

A catch-all route returns 200 with the site's home page for every unknown path.

A single-page application serves the same HTML shell for all paths, so every guess looks successful.

A proxy or WAF returns a generic block page with a distinct status for all unknown paths.

A wildcard DNS record points unknown subdomains at the same server.

Case-insensitive filesystems or URL rewriting make similar names resolve to the same resource.

The mitigation is always the same: establish the negative response first, compare bodies and lengths rather than status alone, and verify manually. A report that lists every guessed path as a vulnerability is worse than no report, because it destroys credibility.

## False negatives

A wordlist can only find names it contains. Uncommon paths, random names, and paths requiring a specific HTTP method will be missed. Forced browsing also cannot discover endpoints that are not directly reachable by a guessed path, such as API operations behind a single route. Definition imports and spiders cover different parts of the surface.

Coverage should therefore be described honestly in a report: state the wordlist used, the number of requests, and the fact that the result is not exhaustive.

## Performance and safety controls

Use a small list in a lab before a larger one.

Limit threads to a modest number; high concurrency can exhaust a small container's connection handling.

Add a delay when the target becomes slow.

Stop the scan if error rates spike; a fragile application may need a snapshot restore.

Exclude paths that trigger state changes if the tool supports attaching a query string or form to requests. Forced browsing normally uses GET, but a framework may map a GET path to a state-changing action.

## Defensive considerations

From the defender's side, forced browsing is easy to see: a long sequence of 404s from one source, often in lexicographic order, with a consistent user agent. Rate limiting and logging help, but the real fix is to ensure that guessed paths do not expose anything. Remove unused files from the web root, deny directory listings, protect administrative interfaces, and keep deployment metadata out of public directories.

A useful defensive exercise is to run forced browsing against your own local application, then harden it and rerun the same wordlist. The comparison demonstrates remediation directly.

## Common errors

Every candidate is reported as found means the negative response was not configured; the application uses soft 404s.

No candidate is found even though a known file exists means the wordlist is wrong, the base path is wrong, or the tool is following a redirect to a common error page that matches the negative rule.

The target stops responding means too many threads or a fragile server; reduce concurrency and restore the snapshot.

Results do not appear in the Sites Tree means the requests did not pass through ZAP's proxy; check the browser or tool proxy settings.

Alerts appear for paths that were never found means stale alerts from a previous session remain. Clear alerts before a clean run.

## Summary

Forced browsing fills the gap left by spiders: it discovers paths nobody linked. Its value depends entirely on a good wordlist and a correctly identified negative response. Keep it inside a narrow local scope, verify every positive manually, and record the limits of the wordlist in the report.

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

- [OWASP Web Security Testing Guide: Testing Web Server Scanning](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [ZAP Add-on Documentation](https://www.zaproxy.org/docs/desktop/addons/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Sites Tree and Import/Export](https://www.zaproxy.org/docs/desktop/addons/import-export/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [Nikto Dangerous Files Documentation](https://github.com/sullo/nikto/wiki) — Sullo and contributors, current. Accessed 2026-11-25.
