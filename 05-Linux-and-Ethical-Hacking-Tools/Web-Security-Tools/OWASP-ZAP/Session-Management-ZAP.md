---
title: ZAP Session Management
aliases:
  - ZAP Session Management
  - Session-Management-ZAP
tags:
  - web-security
  - zap
  - sessions
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Session Management

> [!info]+ Key idea
>
> Session management tells ZAP how to recognise and carry the identifier that keeps a user logged in. Without it, authentication succeeds once and then every subsequent scanner request looks anonymous. With it, spiders and active scans operate as the configured lab user for their entire run.

## What ZAP means by session management

In web applications, a session is a server-side record associated with a identifier held by the browser, usually a cookie. Session management in ZAP is the set of rules for identifying that identifier and including it in outgoing requests. This is distinct from authentication: authentication obtains the session, session management preserves it. The two are configured together inside a [[Contexts|context]]; see [[Authentication-ZAP]].

ZAP also uses the words "session" and "session management" in a second sense: the saved ZAP session file, which stores the entire test state. This note is about the application's session handling, not the saved file, though both are mentioned where confusion is likely.

> [!warning]+ Authorized use only
>
> All session identifiers shown here come from a local intentionally vulnerable application and dummy lab credentials. Never capture, store, or replay real session tokens. A saved ZAP session can contain live cookies, so treat it as a credential-bearing file and delete lab sessions during cleanup.

## Why the setting matters

A scanner sends thousands of requests. Each one must carry the session identifier, or the application treats it as a new visitor. Some applications store the identifier in a cookie, some in a header, some in a query parameter, and some issue a new token on every response. ZAP cannot reliably guess which field matters, so the context's session management method tells it.

The failure mode is quiet. If ZAP sends requests without the session cookie, the application redirects each one to the login page with HTTP 200. The scanner sees a consistent baseline, finds no interesting differences, and reports almost nothing. A report saying "no vulnerabilities" after an unauthenticated scan of an authenticated area is a classic false negative.

## Session management methods

The supported methods include:

Cookie-based session management identifies one or more cookies as session tokens. This is the common case for traditional applications. ZAP can be given the token names explicitly or allowed to auto-detect them.

Header-based session management treats a request header, typically `Authorization: Bearer <token>`, as the session identifier. This is common in single-page applications and APIs.

Script-based session management runs a script to add or update the session identifier, used when tokens are transformed or stored in unusual places.

Auto-detection attempts to infer the method from observed traffic. It is convenient for exploration but should be verified before a serious scan.

The API exposes operations to list supported session management methods and their configuration parameters. Use them rather than guessing names:

```bash
# List supported session management methods
curl -s 'http://127.0.0.1:8090/JSON/sessionManagement/view/getSupportedSessionManagementMethods/?apikey=labkey'

# Show configuration parameters for the cookie-based method
curl -s -G 'http://127.0.0.1:8090/JSON/sessionManagement/view/getSessionManagementMethodConfigParams/?apikey=labkey' \
  --data-urlencode 'method=cookieBasedSessionManagement'
```

The returned identifiers and keys are version-specific. The example method name above is illustrative of the family of values, not a guarantee for every release.

## Session tokens implied by cookies

By default ZAP maintains browser-like state: cookies received in `Set-Cookie` headers are stored and sent back on matching requests. That behaviour alone keeps many logins alive. The session management method becomes necessary when ZAP must make decisions such as:

Which cookie is the actual session identifier when several are present.

Whether to replace a token on every response or only at login.

Whether a token must be URL-encoded or transformed before being sent.

Which header carries the token when cookies are not used.

The HTTP Sessions add-on provides a more detailed view: it can list sessions, create empty ones, add session tokens, rename sessions, and set an active session. This is useful for manually inspecting how the application tracks identity and for testing authorisation by swapping tokens.

```bash
# List sessions ZAP currently knows for the target
curl -s 'http://127.0.0.1:8090/JSON/httpSessions/view/sessions/?apikey=labkey'

# Show session tokens associated with a site
curl -s -G 'http://127.0.0.1:8090/JSON/httpSessions/view/sessionTokens/?apikey=labkey' \
  --data-urlencode 'site=http://127.0.0.1'
```

Verify exact parameter names against the installed API catalogue. These are read-only checks and are useful in a lab to see when a token changes.

## The session lifecycle during a scan

A well-configured scan follows this cycle:

1. ZAP authenticates as a configured user and receives a session identifier.
2. Session management stores the identifier for that user and context.
3. Each crawler or scanner request includes the identifier.
4. The logged-in indicator is checked periodically to confirm the session is still valid.
5. If the logged-out indicator matches, ZAP re-authenticates and resumes.
6. Alerts and messages are recorded with the user identity attached.

```mermaid
flowchart TD
    USER["Configured lab user"]
    LOGIN["Authentication method logs in"]
    TOKEN["Session token stored by session management"]
    REQUESTS["Spider and active scan requests"]
    INDICATOR["Logged-in indicator check"]
    VALID["Session valid continue"]
    INVALID["Logged-out indicator re-authenticate"]
    MODEL["Messages and alerts recorded"]

    USER --> LOGIN
    LOGIN --> TOKEN
    TOKEN --> REQUESTS
    REQUESTS --> INDICATOR
    INDICATOR --> VALID
    INDICATOR --> INVALID
    INVALID --> LOGIN
    VALID --> MODEL
    REQUESTS --> MODEL
```

The loop back to login is the important part. A long active scan can outlast a short session lifetime. Without re-authentication, the second half of the scan is anonymous.

## Expired sessions and re-authentication

Sessions expire for many reasons: an idle timeout, an absolute lifetime, a logout link followed by a crawler, a password change, or an anti-automation rule that invalidates the token after suspicious requests. Active scanning is especially likely to trigger the last one, because injected payloads look suspicious.

ZAP detects expiry through the logged-out indicator configured in [[Authentication-ZAP]]. When it matches, ZAP tries to log in again using the configured user. For this to work:

The login endpoint must not be excluded from scope.

The user's credentials must still be valid.

The login flow must succeed without human interaction, which is where script-based authentication helps.

The logged-out indicator must be specific. A generic phrase that appears on all pages causes repeated pointless logins, which can themselves lock the account.

A lab test for this behaviour: configure a short session lifetime in the local application, start a long scan, and inspect the History tab. You should see a login request appear again partway through, followed by authenticated requests. If not, re-authentication is not working.

## Header-based sessions and APIs

For an application that returns a JSON Web Token and expects it in an `Authorization` header, configure header-based session management and a JSON-based authentication method. The login response supplies the token; the session management method inserts it into each request.

The conceptual request shape is:

```text
GET /api/account HTTP/1.1
Host: 127.0.0.1
Authorization: Bearer <lab-session-token>
Accept: application/json
```

Note that the token is shown as a placeholder here, not a real value. In a lab you can obtain one from the local application; in a report it should be redacted.

Active scanning of APIs is less effective if the application ignores unknown parameters, which is common. ZAP can be pointed at an OpenAPI definition to populate the Sites Tree with documented operations, after which the active scanner can target their parameters. See [[Sites-Tree]] and [[Active-Scanning]].

## Saved ZAP sessions versus application sessions

A learner will encounter both uses of the word "session" and should keep them separate.

A ZAP session is the saved state of a test: messages, sites tree, contexts, users, alerts, and configuration. It is created when ZAP starts and can be saved and loaded. It contains application session cookies if they were observed.

An application session is the server-side user state tracked by a token. It lives on the target and expires according to the application's rules.

Practical consequence: loading an old ZAP session does not restore the application session. The cookies in the saved file may be expired. Re-authenticate after loading a session before scanning again.

## Forced user mode

ZAP has a feature that forces all requests originating from the browser to use a selected user's session. It is primarily an authorisation testing aid: a tester can log in as a low-privilege user, enable forced user mode with a different identity, and observe whether the application correctly enforces access control.

This is an advanced feature and should only be used in the lab. It can produce confusing results if the application issues tokens that are bound to other properties such as IP address or user agent.

## Verification checklist

Before an authenticated active scan, confirm:

The context has a session management method selected, not merely an authentication method.

The method matches where the application actually stores the token, as seen in History.

A request to a protected page made as the configured user contains the token and returns protected content.

The logged-in indicator matches that response and not the login page.

A deliberately expired token causes a new login request during a scan.

No real credentials are stored in the session or plan.

## Failure scenarios

Every request redirects to the login page means session management is not adding the token, or the user was not selected for the scan.

Authentication succeeds but the first scan request fails means the token is stored in a field ZAP is not sending; inspect the exact request.

Repeated login requests mean the logged-out indicator is too broad or the application rejects scan traffic and invalidates sessions.

The token changes on every response and scans fail intermittently means a script-based session management method is needed to transform or update it.

Alerts mention only public pages means the scan was unauthenticated despite authentication being configured.

## Security analysis

Session management misconfiguration is a source of false negatives, not false positives. The scanner is not lying; it simply has not been admitted to the part of the application where vulnerabilities live. This makes verification more important than for any other setting.

From the defensive point of view, the same properties ZAP relies on are what attackers exploit: predictable tokens, tokens in URLs, missing `HttpOnly` and `Secure` flags, failure to rotate on login, and failure to invalidate on logout. Passive scanning can detect some of these; manual testing in the lab can confirm the rest. Remediation includes rotating tokens on privilege change, enforcing secure cookie flags, and keeping tokens out of logs and URLs.

## Summary

Session management is the mechanism that keeps a scanner authenticated. Choose the method that matches the application, verify the token in real messages, check that re-authentication works, and keep the two meanings of "session" distinct. Authentication without correct session management produces a scan that looks complete and is not.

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

- [ZAP Session Handling Documentation](https://www.zaproxy.org/docs/getting-further/authentication/session-handling/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP HTTP Sessions Add-on](https://www.zaproxy.org/docs/desktop/addons/http-sessions/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Session Management Testing](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
