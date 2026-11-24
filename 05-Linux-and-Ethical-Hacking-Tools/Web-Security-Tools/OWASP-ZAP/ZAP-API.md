---
title: ZAP API
aliases:
  - ZAP API
  - ZAP Daemon API
tags:
  - web-security
  - zap
  - automation
  - api
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP API

> [!info]+ Key idea
>
> ZAP's API is an HTTP interface that exposes almost every operation available in the desktop interface. Calls are made to a local port with an API key, and responses are normally JSON. It is the foundation of daemon mode, custom orchestration scripts, and CI integrations.

## What the API exposes

The API is organised into components, each with operations. The components encountered most often are:

`core` for sessions, sites, messages, alerts, modes, and reports.

`context` for contexts, include and exclude patterns, and technologies.

`authentication`, `sessionManagement`, `httpSessions`, and `forcedUser` for identity handling.

`spider`, `ajaxSpider`, and `openapi` for discovery.

`pscan` for passive scan configuration and queue inspection.

`ascan` for active scan policies, rules, and scan control.

`alert` and `alertFilter` for results and suppression.

`reports` for report templates and generation.

`automation` for running plans and inspecting progress.

`break` for intercept mode, `script` for scripts, and `network` for proxy and certificate settings.

The official API catalogue lists every component and operation with its parameters. It is the authoritative reference and should be consulted whenever a script is written, because operation names and allowed parameter values are version-specific.

> [!warning]+ Authorized use only
>
> A ZAP daemon with an exposed API can be commanded by anyone who can reach its port. Bind it to `127.0.0.1` in a lab, set an API key, and restrict the client address allow-list. Never expose port 8090 to a public interface.

## Starting a daemon and authenticating

```bash
# Start ZAP headless with loopback-only API and a lab API key
zaproxy -daemon -host 127.0.0.1 -port 8090 -config api.key=labkey

# Verify the API is reachable and read the ZAP version
curl -s 'http://127.0.0.1:8090/JSON/core/view/version/?apikey=labkey'
```

Points to note:

- `-daemon` starts without a user interface but keeps the API server running.
- `-host` and `-port` control the API listener. The default port is often 8090.
- `-config api.key=labkey` sets the key. Use a lab-only value.
- The URL pattern is `/JSON/<component>/<view|action|other>/<operation>/`.
- `view` operations read state, `action` operations change it, and `other` operations return files or perform special tasks.

If the call is rejected with a message about the client address, the address allow-list must be configured with `api.addrs.addr.name` and `api.addrs.addr.regex`. Only relax this in an isolated lab.

## Response formats and parsing

JSON is the default and the easiest to parse. XML and HTML variants exist by substituting the format segment of the URL. A Python script using only the standard library can call the API and parse results:

```python
import json
import urllib.parse
import urllib.request

API = 'http://127.0.0.1:8090'
KEY = 'labkey'

def call(path, **params):
    params['apikey'] = KEY
    url = f'{API}/JSON/{path}/?{urllib.parse.urlencode(params)}'
    with urllib.request.urlopen(url, timeout=30) as response:
        return json.loads(response.read().decode())

version = call('core/view/version')
print('ZAP version:', version.get('version'))

alerts = call('alert/view/alerts')
print('alert count:', len(alerts.get('alerts', [])))
```

Explanation:

- `urllib.parse.urlencode` safely encodes parameter values, including special characters.
- `urllib.request.urlopen` performs the HTTP GET; the timeout prevents a hung script.
- The `JSON` response is decoded with `json.loads`.
- `call` is a tiny helper rather than a framework; it keeps the example readable.
- The example works with the standard library, so it needs no installation in a lab.

For larger scripts the `requests` library is more convenient and is already listed as a lab dependency in the learning plan.

## A complete scripted workflow

The following Bash sequence shows how the API composes a small scan. It assumes a local application and a context already configured through the desktop interface.

```bash
KEY=labkey
API=http://127.0.0.1:8090/JSON

# 1. Confirm the application is in the Sites Tree
curl -s "$API/core/view/sites/?apikey=$KEY"

# 2. Run the traditional spider
curl -s -G "$API/spider/action/scan/?apikey=$KEY" \
  --data-urlencode 'url=http://127.0.0.1/'

# 3. Poll until spider status is 100
for i in $(seq 1 60); do
  status=$(curl -s "$API/spider/view/status/?apikey=$KEY" | \
    grep -o '"status":"[0-9]*"' | grep -o '[0-9]*')
  [ "$status" = "100" ] && break
  sleep 2
done

# 4. Wait for passive analysis to finish
for i in $(seq 1 60); do
  left=$(curl -s "$API/pscan/view/recordsToScan/?apikey=$KEY" | \
    grep -o '"recordsToScan":"[0-9]*"' | grep -o '[0-9]*')
  [ "$left" = "0" ] && break
  sleep 2
done

# 5. Start an active scan and poll its status
curl -s -G "$API/ascan/action/scan/?apikey=$KEY" \
  --data-urlencode 'url=http://127.0.0.1/'

# 6. Retrieve alerts
curl -s "$API/alert/view/alerts/?apikey=$KEY" > alerts.json
```

Important points:

- Polling is better than a fixed sleep because it reacts to actual progress.
- The `grep` expressions assume a particular JSON field layout; check one response before relying on them. A Python parser as in the previous example is more robust.
- The loops have a fixed maximum iteration count so a stuck scan cannot hang the script forever.
- `alerts.json` is an artefact that can be parsed into a report with a short Python script.

Note that `scan` operations return a scan identifier. For a single scan the status endpoints are unambiguous; for concurrent scans always use the identifier-specific variants.

## Session management through the API

The `core` component can create, load, save, and snapshot sessions:

```bash
# Start a fresh session
curl -s 'http://127.0.0.1:8090/JSON/core/action/newSession/?apikey=labkey&name=lab-run'

# Save the current session to the ZAP session directory
curl -s -G 'http://127.0.0.1:8090/JSON/core/action/saveSession/?apikey=labkey' \
  --data-urlencode 'name=lab-run-before-fix'
```

Check parameter names in the installed API catalogue. Session files can contain cookies and request bodies, so protect them accordingly.

## Reports through the API

The `reports` component lists templates and generates reports; the `core` component also exposes legacy report endpoints returning HTML, JSON, XML, and Markdown.

```bash
# List available report templates
curl -s 'http://127.0.0.1:8090/JSON/reports/view/templates/?apikey=labkey'

# Generate an HTML report into a directory
curl -s -G 'http://127.0.0.1:8090/JSON/reports/action/generate/?apikey=labkey' \
  --data-urlencode 'template=traditional-html' \
  --data-urlencode 'reportDir=/tmp/zap-report'
```

Template names differ by release and installed add-ons, so always list them first. See [[Report-Generation]].

## Shutting down cleanly

A script that leaves a daemon running wastes resources and keeps an API port open. Shut it down at the end:

```bash
curl -s 'http://127.0.0.1:8090/JSON/core/action/shutdown/?apikey=labkey'
```

In Docker, `--rm` removes the container, but an explicit shutdown still produces a clean log.

## Security configuration

Three settings matter:

The API key prevents unauthorised commands. Set it with `-config api.key=...`.

The client address allow-list restricts which source addresses may call the API. By default ZAP is conservative about remote clients.

TLS can be enabled for the API in environments where the management connection crosses a network; in a lab loopback with a key is normally sufficient.

Never pass an API key in a URL that will be logged in a shared place if a more secure mechanism is available, and never use a real production key in a lab script.

## Common errors

Connection refused means the daemon is not running, the port is different, or the host binding excludes your client.

Rejection mentioning client address means the allow-list needs configuring; widen it only inside an isolated lab.

Rejection mentioning API key means the key is wrong or missing.

Operation not found means the component name, operation name, or method (`view` versus `action`) is wrong, or the add-on providing it is not installed.

Empty alerts after a scan means the passive queue was not drained, authentication failed, or the report was generated from a different session.

Unexpected results from multiple concurrent scans mean a status endpoint without a scan identifier was used. Use the identifier-specific endpoint.

## Limitations

The API is broad but not infinitely flexible. Some desktop-only interactions, particularly complex browser-based authentication flows, need an add-on or a script. Some operations require add-ons that are not installed by default. Parameter names evolve between releases, which is why scripts should query the catalogue and fail clearly on mismatch.

The API does not perform validation for you. It will happily start a scan of an out-of-scope URL if that URL is in the model and scope checks are not enforced. Scope discipline remains the caller's responsibility.

## Summary

The ZAP API turns every feature into a programmatic call. Start a loopback-only daemon with an API key, use `view` operations to verify state, use `action` operations to drive scans, poll rather than sleep, generate reports from the final model, and shut the daemon down. Keep the authoritative catalogue open while scripting because exact names are version-specific.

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

- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) â€” ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Catalogue](https://www.zaproxy.org/docs/api/#api-catalogue) â€” ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Docker Documentation](https://www.zaproxy.org/docs/docker/) â€” ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) â€” ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
