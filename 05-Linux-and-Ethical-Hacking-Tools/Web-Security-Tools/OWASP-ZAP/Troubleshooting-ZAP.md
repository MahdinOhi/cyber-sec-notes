---
title: Troubleshooting ZAP
aliases:
  - ZAP Troubleshooting
  - Troubleshooting-ZAP
tags:
  - web-security
  - zap
  - troubleshooting
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting ZAP

> [!info]+ Key idea
>
> Most ZAP problems are model problems: traffic did not arrive, scope excluded it, authentication failed, the passive queue was not drained, or an add-on was missing. Check those five causes in order and the apparent mystery usually disappears.

## A diagnostic method

When something does not work, do not change settings at random. Work through the data flow introduced in [[ZAP-Architecture]]:

1. Did a message arrive? Check the History tab.
2. Did it enter the model in scope? Check the Sites Tree and the context URL list.
3. Did passive analysis run? Check the queue count and the Alerts tab.
4. Did the scanner select the right node and user? Check the scan log and a scanned message.
5. Did reporting read the final model? Check alert counts before and after generation.

Each question has a concrete check, which turns troubleshooting into a short deterministic procedure. Record what you checked and what you found; that record becomes the troubleshooting section of a lab report.

> [!warning]+ Authorized use only
>
> Troubleshooting must not become an excuse to widen scope. If a scan finds nothing, the fix is to verify proxy, context, and authentication against the local lab target. Do not "test" by scanning an unrelated public host to see whether ZAP still works.

## Startup and Java problems

Symptoms: ZAP does not start, shows a Java error, or exits immediately.

Checks and fixes:

Confirm Java is installed and recent enough with `java -version`. Modern ZAP releases require Java 11 or newer; Java 17 is a safe choice. Older Java 8 installations are a common cause of failure.

Check whether another ZAP instance is already running and holding the session lock. Close it or start with a separate user directory.

Check the ZAP home directory for a log file with the stack trace. The desktop interface displays the location under its about or help screen.

If launched from a terminal, read the standard error output; Java exceptions often appear there before a window opens.

```bash
java -version
zaproxy -version
ls -la ~/.ZAP 2>/dev/null || ls -la ~/.zap 2>/dev/null
```

The exact home directory name depends on the platform and release. Use the path ZAP reports rather than assuming one of these.

## Port conflicts and listener problems

Symptoms: the browser shows a proxy error, the API call is refused, or ZAP reports that a port is in use.

The proxy and API use different ports. The proxy is commonly 8080 and the API commonly 8090. Confusing them is the most frequent beginner error.

```bash
# Show listening sockets and owning processes
ss -ltnp | grep -E ':(8080|8090)\b'

# On Windows, the equivalent check
netstat -ano | findstr ":8080 :8090"
```

Fixes:

Stop the other process or choose a different port with `-config proxy.port=` and `-port`.

Bind to the address the browser can reach. A browser inside a virtual machine cannot reach a ZAP proxy bound only to `127.0.0.1` on the host; use the host-only address such as `192.168.56.10`.

When using Docker, remember that the container's loopback is not the host's. Use a shared network and the container name or a host-gateway address.

## Proxy and browser problems

Symptoms: pages load but History is empty, or the browser says the proxy refused a connection.

Checks:

Confirm the browser's HTTP and HTTPS proxy settings point at the ZAP listener.

Check the "No proxy for" or bypass list. If `127.0.0.1` is in the bypass list, a local application will bypass ZAP entirely, which is a frequent surprise in lab work. The bypass list should contain the proxy address only if the browser is connecting to ZAP itself, not the target.

Check for a second browser profile. A profile opened without proxy settings looks like ZAP is broken.

Check for system-wide proxy environment variables that override the browser:

```bash
env | grep -i proxy
```

Check that the browser is not using a VPN or an extension that routes traffic around the proxy.

Verification: open the local target, then check that at least one GET request appears in History with the expected URL and status.

## HTTPS certificate problems

Symptoms: the browser shows a certificate warning, or ZAP history shows only a `CONNECT` and no readable request.

Cause: the browser does not trust ZAP's generated root CA.

Fixes:

Export the root certificate from ZAP and import it as a trusted certificate authority into the exact browser profile used for testing.

Confirm the certificate was imported into the right store. Firefox uses its own store on some systems; Chrome may use the operating system store.

Check whether ZAP generated a new CA after a profile reset; the previously imported certificate is then invalid.

```bash
# Fetch the root certificate from a lab daemon
curl -s 'http://127.0.0.1:8090/OTHER/rootcert/?apikey=labkey' -o zap-root-ca.pem
openssl x509 -in zap-root-ca.pem -noout -subject -dates
```

Only install this certificate in a dedicated lab browser profile. It permits the holder of the private key to intercept TLS for that profile.

## Empty or wrong Sites Tree

Symptoms: the active scan reports that a URL is not in the Sites Tree, or the report lists only the home page.

Checks and fixes:

Browse the application manually and confirm messages appear in History. If not, return to proxy troubleshooting.

Check the context include pattern. An over-narrow pattern excludes the target; an unescaped dot or missing port can silently match nothing.

Check the exclude patterns. A broad pattern such as `.*admin.*` may remove the pages you want.

Check authentication. A scan that sees only the login page usually has a wrong logged-in indicator, a missing user selection, or a failed login. See [[Authentication-ZAP]].

Check whether the AJAX Spider is required. If the application renders routes with JavaScript, the traditional Spider will not find them. See [[AJAX-Spider]].

Check whether the seed URL is reachable from the scanner's network namespace, especially in containers.

## Empty or incomplete alerts

Symptoms: no alerts after a long scan, or alerts appear only after the report was generated.

Cause one: the passive queue had not drained. Check the queue count with the API and add `passiveScan-wait` to automation plans.

```bash
curl -s 'http://127.0.0.1:8090/JSON/pscan/view/recordsToScan/?apikey=labkey'
```

Cause two: active rules are disabled or thresholds are too high. List policies and scanners through the API and compare with a known-vulnerable control page.

Cause three: the scan ran as an unauthenticated user. Open a scanned message and look for the session cookie and protected content.

Cause four: scope checking excluded everything. Compare the context URL list with the Sites Tree.

Cause five: stale state. An old session can contain alerts from a different target, while a fresh session with a broken configuration contains none. Start clean and verify.

## Authentication failures

Symptoms: every request redirects to login, authentication works once then fails, or the crawler logs out midway.

Checks:

Read the login request in History. Confirm the URL and parameter names match the real form. Names should come from the captured request, not from the rendered page labels.

Test the logged-in indicator against a known authenticated response and the login page. It should match only the former.

Test the logged-out indicator similarly. A pattern that matches every page causes repeated re-authentication.

Check that the user is selected on the spider and active scan jobs. Configuration alone does not apply it.

Check that the login URL is not excluded by the context.

Check that the application's session lifetime is longer than the scan, or that re-authentication is working. See [[Session-Management-ZAP]].

Check that logout links are excluded and that logout avoidance is enabled for the AJAX Spider.

## Add-on and job problems in automation

Symptoms: a job is ignored, a template is not found, or a plan exits with an unexpected code.

Checks:

List installed add-ons and confirm the one providing the job is present.

List report templates before naming one in a plan.

Check the exact job type spelling. Job names are case-sensitive and include hyphens where documented.

Check the exit code. Remember that 1 means error and 2 means warnings; a step that only checks for non-zero will treat both the same.

Check job tests. A plan can succeed while discovering nothing; add tests that fail on zero results.

Check command-line add-on options when installing during a run. The `addOns` job is deprecated and no longer does anything; use `-addoninstall`, `-addonuninstall`, and `-addonupdate` with `-cmd -autorun`.

For the complete job list, consult the official Automation Framework documentation.

## API errors

Symptoms: connection refused, API key rejection, client address rejection, operation not found.

Checks:

Confirm the daemon is running and listening on the expected port.

Confirm the key matches the one configured at startup.

Check the client address allow-list. Remote calls from a container or VM may come from an unexpected source address.

Check the URL pattern: `/JSON/component/method/operation/?apikey=...`. A misplaced segment produces an operation not found error.

Check whether the operation requires an add-on that is not installed.

Inspect the raw response first; an API error often returns an HTML page or a plain error string rather than JSON, which is why a JSON parser may fail confusingly.

## Performance problems

Symptoms: scans take hours, ZAP consumes memory, or the target becomes unresponsive.

Causes and fixes:

An enormous Sites Tree from high-cardinality parameters. Prune it or configure the spider to drop query parameters.

An unbounded AJAX Spider. Set maximum crawl depth, maximum states, and maximum duration.

Too many concurrent browsers or threads. Reduce to one browser and a modest thread count.

A slow or fragile target. Add a delay between requests and reduce attack strength.

Unnecessary parse options. Disable metadata parsing when the application does not expose those files.

A large passive queue. Let it drain before adding more traffic.

## False positives and false negatives as symptoms

If every guess is reported as found, the application uses soft 404s and the negative response was not configured. If nothing is found on a known vulnerable page, check the positive control, policy, authentication, and scope before blaming the tool.

Both conditions are troubleshooting problems, not just reporting concerns. A scanner whose configuration produces false positives or negatives is not giving useful evidence. See [[Alerts-ZAP]] and [[Risk-and-Confidence]].

## Cleanup after troubleshooting

At the end of a lab session:

Close ZAP and shut down any daemon.

Remove the lab browser profile if it contains the ZAP root CA and credentials.

Delete temporary session files containing live cookies.

Delete or archive reports according to the lab policy.

Stop and remove containers and the temporary Docker network.

Restore the target VM snapshot.

Cleanup matters because troubleshooting often involves broadening settings temporarily; leaving those settings in place is how lab configurations leak into real work.

## Summary

Troubleshoot ZAP by following the model: arrival, scope, passive processing, scanner selection, reporting. Most failures are configuration errors with a concrete check. Keep scope narrow while diagnosing, use a known-vulnerable control page, and clean up every temporary certificate, session, and container afterwards.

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

- [ZAP FAQ](https://www.zaproxy.org/faq/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Getting Further Guides](https://www.zaproxy.org/docs/getting-further/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Docker Documentation](https://www.zaproxy.org/docs/docker/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
