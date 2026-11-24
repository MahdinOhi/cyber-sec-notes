---
title: ZAP Authentication
aliases:
  - ZAP Authentication Configuration
  - Authentication-ZAP
tags:
  - web-security
  - zap
  - authentication
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Authentication

> [!info]+ Key idea
>
> Authentication tells ZAP how to log in as a configured lab user so that spiders and scanners test the real application instead of its login page. It is a prerequisite for meaningful authenticated scanning, and a wrong setting silently turns a thorough scan into a useless one.

## Why authentication is a first-order problem

Most web applications hide their interesting functionality behind a login. A scanner that has not logged in sees only the login form, the password reset form, and perhaps a public landing page. It will report a handful of low-value findings and miss the entire authenticated surface. Worse, it may raise misleading alerts because every request returns a redirect to the login page.

ZAP solves this with a model that has three parts: an authentication method inside a [[Contexts|context]], one or more users with credentials, and a session management method that captures and replays the resulting session identifier. The logged-in and logged-out indicators let ZAP decide which state it is in and log in again when needed. This note explains the authentication half; [[Session-Management-ZAP]] explains the session half.

> [!warning]+ Authorized use only
>
> Use only dummy credentials created in your own local vulnerable application. Never store real usernames, passwords, tokens, or client certificates in a ZAP session or automation plan. Session files and YAML plans are text files that often end up in version control.

## The authentication methods

ZAP supports several methods, and the official Authentication Decision Tree is the best guide for choosing one. The commonly used methods are:

Form-based authentication submits a login form with a username and password. It is the classic method for applications such as DVWA and many custom lab apps. ZAP needs the login URL and the names of the username and password fields.

Script-based authentication runs a user-written script to perform a more complex login, for example one involving hashed values or multiple steps. Script engines include JavaScript, Python variants, and Zest.

JSON-based authentication sends a JSON request to an API login endpoint and extracts a token from the response. It is appropriate for applications whose login is a single-page application API call.

Browser authentication drives a real browser through the login flow, useful when the login itself depends heavily on JavaScript.

OAuth2 authentication handles token acquisition and refresh for applications using that protocol.

HTTP authentication (Basic, Digest, NTLM) is handled at the request layer for applications protected by the web server rather than the application.

No authentication is the correct choice for a fully public lab application.

Choosing the wrong method produces subtle failures. If an application logs in through a JSON API call but form-based authentication is configured, ZAP will submit the form, receive a 200 response containing an error message, and believe it succeeded. The logged-in indicator is what catches this.

## Form-based authentication in detail

For a local application with a login form, the configuration steps are:

1. Browse the login page through ZAP and find it in the Sites Tree.
2. Open the context settings and select form-based authentication.
3. Set the login URL to the exact URL that accepts the form.
4. Set the username parameter name and password parameter name to the form field names, not the labels.
5. Add a user with a dummy username and password stored in ZAP's user model.
6. Set a logged-in indicator that matches only pages shown after login.
7. Set a logged-out indicator that matches the login page.
8. Enable the user in the context.
9. Verify by requesting a page that requires authentication as that user.

The distinction between the login page URL and the login form action URL matters. If the form posts to `/auth/process.php` but ZAP is told to post to `/login.php`, the credentials go to the wrong endpoint. Read the actual request in the History tab rather than guessing from the URL bar.

```bash
# Inspect the supported authentication methods
curl -s 'http://127.0.0.1:8090/JSON/authentication/view/getSupportedAuthenticationMethods/?apikey=labkey'

# Inspect what configuration parameters the chosen method requires
curl -s -G 'http://127.0.0.1:8090/JSON/authentication/view/getAuthenticationMethodConfigParams/?apikey=labkey' \
  --data-urlencode 'method=formBasedAuthentication'
```

The first call lists method identifiers exactly as the installed version expects them. The second returns the configuration keys, which is far more reliable than memorising them. Always query before scripting.

## Logged-in and logged-out indicators

These are regular expressions matched against the response. They are the feedback mechanism that lets ZAP know whether it is authenticated.

A good logged-in indicator matches text that appears only after authentication: a username in the navigation, a "Sign out" link, or a specific element present on the dashboard. A good logged-out indicator matches the login form itself, such as a unique phrase or a form field name.

Bad indicators match everything. For example, if every page contains the site name, using the site name as the logged-in indicator makes ZAP believe it is always logged in, even on the login page. Another common failure is an indicator that depends on a random greeting; it changes between requests and causes false logged-out decisions.

```text
# Illustrative patterns for a local lab application
# Logged-in: matched on the authenticated dashboard
Logout|Sign out|Welcome back, labuser

# Logged-out: matched on the login page
User Name.*Password.*Sign in
```

Verification is essential: open a known authenticated page in History and test the indicator against its response body; then open the login page and confirm the logged-out indicator matches it and the logged-in one does not.

Users can also be configured with a "session policy" that tells ZAP which URLs to avoid when checking for logged-out state, preventing a verification request from logging the user out.

## Users and credential hygiene

A ZAP user belongs to a context and has a name, credentials, and an enabled flag. Scanners can be told to run as a specific user with the `scanAsUser` API operation or the corresponding Automation Framework parameters.

Hygiene rules for a lab:

Create credentials solely for the lab application. A username such as `labuser` and a password that exists only in that VM are appropriate.

Do not reuse a password from any other system, even a trivial one.

Do not commit sessions or plans containing credentials to a repository. If automation needs credentials, inject them from environment variables or a secret store at runtime.

Delete the test user from the application and the ZAP session during cleanup.

Remember that ZAP records requests. A login request in the History tab contains the password in plaintext if the application uses an unencrypted form. Treat session files as sensitive.

## Automation Framework configuration

An automation plan defines authentication in the `environment` section alongside contexts and users. The exact keys vary by version, so the example below illustrates structure rather than a copyable specification.

```yaml
env:
  contexts:
    - name: lab-app
      urls:
        - http://127.0.0.1/
      authentication:
        method: formBasedAuthentication
        loginUrl: http://127.0.0.1/login.php
        usernameParameter: username
        passwordParameter: password
      loggedInIndicator: Sign out
      loggedOutIndicator: Sign in
      users:
        - name: labuser
          username: labuser
          password: lab-only-password
      sessionManagement:
        method: cookieBasedSessionManagement
jobs:
  - type: spider
    parameters:
      context: lab-app
      user: labuser
  - type: activeScan
    parameters:
      context: lab-app
      user: labuser
```

For real pipelines, replace the literal password with a runtime-injected value. The official documentation and the `getAuthenticationMethodConfigParams` API endpoint are authoritative for key names in the installed release.

The `user` parameter on spider and active scan jobs is what makes them authenticated. Omitting it scans as an unauthenticated visitor, which is a frequent mistake in otherwise well-written plans.

## Verification workflow

Before any authenticated scan, perform this check:

1. Clear the session's current cookies for the target.
2. Force ZAP to authenticate as the configured user and request a known protected page.
3. Open the resulting message in History and confirm it returned the protected content with a session cookie.
4. Open the login page and confirm the logged-out indicator matches there but not on the protected page.
5. Run a small spider restricted to the context and check that it reaches pages beyond the dashboard.
6. Run a tiny active scan on one authenticated page and confirm that scanned messages contain the session cookie.

If any step fails, fix authentication before proceeding. Scanning further only produces misleading data.

## Script-based and JSON authentication

Some lab applications need more than a form. Script-based authentication uses a script that can perform multiple requests, parse a token, and set headers or cookies. The script runs inside ZAP with the privileges of the process, so only use scripts you wrote or obtained from the official repository.

JSON-based authentication sends a request with a JSON body, for example a token request, and extracts the resulting token. It pairs naturally with header-based session management, where the token is sent as an `Authorization` header. The `JSON` API component and the authentication helper add-ons provide the specific operations; consult the official authentication documentation for exact configuration.

A simple Python illustration of the idea, using only the standard library and `urllib`, looks like this. It is an educational reimplementation, not a ZAP script:

```python
import json
import urllib.request

login_url = 'http://127.0.0.1/api/login'
payload = json.dumps({'username': 'labuser', 'password': 'lab-only-password'}).encode()
request = urllib.request.Request(
    login_url,
    data=payload,
    headers={'Content-Type': 'application/json'},
)
with urllib.request.urlopen(request) as response:
    token = json.loads(response.read().decode())['token']
print('token length:', len(token))
```

The script posts credentials to a local lab endpoint and prints the length of the returned token, not the token itself. In ZAP the equivalent logic lives in an authentication script so that the scanners can reuse it automatically.

## Common errors and failure scenarios

The scan only sees the login page means the user was not selected for the scan, or the logged-in indicator matched the login page.

Authentication works once then fails means the session expired and re-authentication is not triggering. Check the logged-out indicator and session lifetime.

A logged-in indicator matches everything means it is too generic. Tighten it to text unique to the authenticated state.

Login succeeds manually but not in ZAP means the login URL or parameter names were taken from the rendered page rather than the actual form request. Read History.

The application logs out during crawling means the spider followed the logout link. Add an exclusion and enable logout avoidance.

In automation, "user not found" means the user name in the job differs from the one in the environment section. Names are case-sensitive.

## Security analysis

Authentication misconfiguration is a correctness problem with a security consequence: it creates false negatives. A tool that appears to have scanned an application while actually scanning a login page gives false assurance, which is worse than not scanning at all. This is why verification is not optional.

There is also a defensive angle. An attacker faces the same login barrier and uses the same techniques: credential stuffing, session theft, and bypass through logic flaws. ZAP's authenticated scan can be used in a lab to verify that authorisation checks are present on every endpoint, not merely that a login form exists.

## Summary

Authentication is how ZAP becomes a legitimate user of the lab application. Configure a method that matches how the application actually logs in, add dummy users, define precise logged-in and logged-out indicators, choose the matching session management method, and verify with real messages before scanning. Never put real credentials in a session or plan.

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

- [ZAP Authentication Decision Tree](https://www.zaproxy.org/docs/authentication/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Authentication Helper Add-ons](https://www.zaproxy.org/docs/desktop/addons/authentication-helper/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Automation Framework](https://www.zaproxy.org/docs/automate/automation-framework/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Authentication Testing](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
