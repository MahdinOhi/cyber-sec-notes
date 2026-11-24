---
title: Web Session Management Tools
aliases:
  - Sessions Web
  - Session Handling in Web Testing
tags:
  - web-security
  - sessions
  - authentication
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Web Session Management Tools

> [!info]+ Key idea
>
> A web session is the server's record of one user's ongoing interaction, usually identified by a token carried in a cookie. Testing sessions means checking how tokens are issued, carried, rotated, and ended, because any weakness there can let one user act as another.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What a session is

Because HTTP does not remember previous requests, an application needs a way to connect a series of requests to one user. It does this with a session. When a user logs in, the server creates a record containing information such as the account, privileges, and login time. It gives the browser an identifier for that record, usually in a cookie. On later requests, the browser sends the identifier and the server looks up the record.

The session identifier is effectively a temporary credential. Anyone who obtains a valid one may be able to act as that user without knowing the password. This is why session handling is treated as a security critical part of an application.

> [!note]+ Domain boundaries
>
> The design theory of sessions is in `07-Web-Security/ (see 07-Web-Security/README.md)` and identity controls are in `11-Identity-and-Access-Management/`. This note covers the observable behaviour a tester examines with tools.

## The session lifecycle

A session passes through several states. It begins when the server creates it, commonly after successful authentication. It continues as the browser sends the token. It may be renewed when a user logs in again or after a privileged action. It ends on logout, on timeout, or when the server invalidates it.

The diagram below shows the usual flow.

```mermaid
flowchart TD
    A["User submits credentials"] --> B["Server verifies them"]
    B --> C["Server creates a session record"]
    C --> D["Server sends the token in Set-Cookie"]
    D --> E["Browser sends the token on each request"]
    E --> F["Server loads the record and applies privileges"]
    F --> G["Logout or timeout invalidates the record"]
    G --> H["Browser keeps the stale token but it no longer works"]
```

The last step is important. Logout on the client alone does not end a session; the server must invalidate the record. A tester can confirm this by saving a request with the old token, logging out through the browser, and then replaying the saved request in Repeater. If the protected content still appears, logout did not invalidate the server side session.

## Where session tokens appear

Most applications use a cookie, but tokens can appear elsewhere.

- Cookies are the common case and are set with Set-Cookie.
- URL parameters appear in the path or query, for example `?sid=abc123`. This is poor practice because URLs are logged, cached, and sent in referrer headers.
- Hidden form fields carry the token inside the body and depend on the application including it everywhere.
- Authorization headers carry a bearer token in API designs, often a JSON Web Token.

A tester maps all of these by browsing the local application with Burp running and reading HTTP history. Send a request to Repeater, then remove each token in turn to see which one the server actually uses. Applications sometimes keep more than one, and the one that matters may not be the obvious one.

## Inspecting sessions in Burp

The practical workflow in Burp Suite is as follows.

1. Log in through Burp's browser and find the login response in HTTP history.
2. Read the Set-Cookie header and note the token name and attributes.
3. Find a protected request and confirm that it carries the token.
4. Send that request to Repeater and keep it as a baseline.
5. Remove or alter the token in a copy and observe the response.
6. Log out through the browser and replay the baseline request to test invalidation.

How the request moves through Burp explains why this works. The intercepted request exists inside Burp before it reaches the application. Removing the Cookie header in the message editor means the application receives a request that looks anonymous. The response comes back through Burp and is recorded, so you can compare it with the baseline without relying on the browser's state.

> [!warning]+ Keep one good copy
>
> Always keep an untouched request in a separate Repeater tab. If you modify your only copy, a container error or a bad edit can cost you the working token and force a new login.

## Practical tests for session handling

The following tests are appropriate for a local, intentionally vulnerable application.

Test one checks predictability. Collect several tokens by logging in repeatedly and compare them. Look for sequential numbers, timestamps, or readable structure. Burp Sequencer can capture a larger sample and run statistical tests on the bytes. Sequencer is included in Community Edition.

Test two checks rotation. Record the token before login, log in, and compare. The value should change. If it does not, session fixation may be possible.

Test three checks invalidation. Replay a saved authenticated request after logout. It should fail.

Test four checks timeout. Wait beyond the documented inactivity period and replay the request. It should fail. In a lab, this may require several minutes, so plan the exercise accordingly.

Test five checks binding. Take a token from one lab account and use it with a request that refers to another account's identifier. If the application returns the other account's data, access control is broken. The vulnerability detail is in `07-Web-Security/`.

## Command line session handling

Curl's cookie jar lets you reproduce a session without a browser.

```bash
# Save the session cookie after login
curl -s -c lab-jar.txt -d "username=test&password=test" http://127.0.0.1:8080/login

# Request a protected page with the saved session
curl -s -b lab-jar.txt http://127.0.0.1:8080/dashboard

# Replay a saved request with a modified token
curl -i -H "Cookie: session=another-value" http://127.0.0.1:8080/dashboard

# Inspect the jar file contents
cat lab-jar.txt
```

The jar file shows the cookie name, value, domain, path, and expiry. It is a convenient way to confirm exactly what the command line client stored. Use only local lab addresses and dummy credentials.

Python can be used when a sequence of requests is needed.

```python
import requests

s = requests.Session()
r = s.post("http://127.0.0.1:8080/login",
           data={"username": "test", "password": "test"})
print("login", r.status_code, dict(s.cookies))

protected = s.get("http://127.0.0.1:8080/dashboard")
print("dashboard", protected.status_code)

s.cookies.clear()
anonymous = s.get("http://127.0.0.1:8080/dashboard")
print("after clear", anonymous.status_code)
```

A Session object stores cookies automatically. Clearing the jar simulates a browser with no session. The expected result is that the first dashboard request succeeds and the second does not. If your lab application behaves differently, investigate rather than assuming the code is wrong.

## Security analysis

The main threats to sessions are theft, prediction, fixation, and insufficient invalidation.

Theft means an attacker obtains a valid token. Cross site scripting, insecure transport, physical access to a browser, and logs that record URLs containing tokens are common routes. Mitigations include HttpOnly, Secure, short lifetimes, and avoiding tokens in URLs.

Prediction means an attacker guesses a token. A long random value from a cryptographically secure generator makes this impractical. Sequencer helps you check whether the bytes look random, although statistical tests cannot prove that a generator is secure.

Fixation means an attacker chooses the token before the victim logs in. The defence is to issue a fresh identifier at authentication time and to reject identifiers that were not issued by the server.

Insufficient invalidation means an old token still works after logout or a privilege change. The server must delete or expire the record.

Detection of these issues in a test relies on comparing responses, not on a tool label. Document the exact request that produced the unexpected response. Defenders can monitor for many requests with different token values, which may indicate guessing, and for a single token used from very different addresses.

## Edition specific considerations

In Burp Suite Community Edition, the proxy, HTTP history, Repeater, and Sequencer are available, so all of the manual tests above can be performed. Session handling rules and macros are documented under project and session settings; treat them as Professional features unless you verify them in your own installation. The global search function is listed as a Professional capability in the official edition comparison, so a Community user should locate tokens by reading HTTP history directly.

## Advanced topics

JSON Web Tokens are self contained tokens that carry signed claims. The server does not need a stored record, which creates a different problem: revocation is harder. A tester reads the three parts of a JWT, decodes the header and payload with Decoder, and checks the algorithm field. The vulnerability theory is in `07-Web-Security/`.

Refresh tokens are long lived credentials used to obtain short lived access tokens. They should be stored carefully and rotated on use. An API testing workflow must account for them, because a failed request may be caused by an expired access token rather than by the tested parameter.

Concurrent sessions are a policy decision. Some applications allow the same account on many devices; others invalidate the older session. Test this only with two lab browser profiles and dummy accounts.

Session warming and prediction defences sometimes include a token that changes on every response. If your Repeater request stops working after you read another page, check whether a hidden field or a second cookie changed.

## Session identifiers and entropy

The quality of a session identifier matters as much as how it is transported. A good identifier is long, unpredictable, and unique. Unpredictability comes from a cryptographically secure random source, not from a counter, a timestamp, or a hash of visible values.

A tester can learn a great deal from the shape of a token. A value made only of digits suggests a counter. A value that contains the username in plain text suggests construction from known data. A value that changes slowly across logins may be time based. A value that is very short may be brute forceable. These observations are hypotheses, not proof, and should be stated as such until supported by a larger sample.

Burp Sequencer captures a sample of tokens and runs statistical tests on the bits. It examines whether parts of the token are more predictable than others. Sequencer is part of the Community Edition toolkit. A small sample gives weak evidence, so collect as many tokens as the lab allows without overwhelming the application. The statistical details are in [[Sequencer]].

Even a perfect token fails if it is carried in a URL, because it appears in logs and referrer headers. Even a long token fails if it never changes at login, because an attacker can fix it in advance. This is why tool work and design review complement each other.

## Worked case: proving logout invalidation

A common finding is that logout only clears the browser's cookie while the server keeps the session alive. The following lab procedure proves or disproves it.

First, log in and save a protected request to Repeater. Confirm that the response contains the account name. Second, note the exact cookie value in that request. Third, use the browser's logout control and wait for the redirect. Fourth, return to the saved Repeater request without changing it and send it. Fifth, read the response.

If the response still contains the account name, the server did not invalidate the record. If it redirects to login or returns 401, the logout worked. The test is conclusive because the request bytes are unchanged; the only difference is the server's state.

A second variation tests timeout. Save the request, wait longer than the application's inactivity limit, and resend. If the protected content still appears, the timeout policy is not enforced. This test can take several minutes, so it is worth running while doing other reading.

A third variation tests privilege change. If an account can be promoted in the lab, save an authenticated request before and after the change and compare what the server allows. Sometimes the session record keeps stale privileges until it is recreated.

## Tools for session testing

The right tool depends on the question. A browser answers what a normal user experiences. Burp HTTP history answers what messages were sent and received. Repeater answers what happens when a message is replayed. Sequencer answers whether tokens look random. Curl answers whether the same result can be reproduced without a browser.

The table below summarises the mapping.

| Question | Tool | Evidence to keep |
|---|---|---|
| Was a token issued at login | Burp HTTP history | The Set-Cookie header |
| Does the token grant access | Repeater | Before and after responses |
| Does logout end the session | Repeater after logout | Replayed request and response |
| Is the token predictable | Sequencer | Sample results and token samples |
| Can it be reproduced | curl with a cookie jar | Exact command and output |

Keeping this evidence in a structured form makes the final report much easier to write and avoids the need to redo work.

## Common mistakes

The most common error is testing a session while the browser continues to send requests in the background, which rotates the token. Close unnecessary tabs and disable automatic polling in the lab app. Another error is assuming that a 302 after logout proves invalidation; the redirect is only a browser instruction. Replay the saved request to confirm. A third error is comparing tokens from different accounts and calling them random when the application simply prefixes the username.

## Cleanup

Delete saved request files containing tokens, clear the lab browser profile, delete cookie jars, and restore the virtual machine snapshot. Never carry a session token out of the lab or paste one into a report without redacting it.

## Session state in a multi tool workflow

A test often moves between several tools, and each has its own view of the session. The browser holds the live cookie jar. Burp's HTTP history records the cookies that were sent at the time of capture. Repeater holds a static copy of one request. Curl uses a jar file that is updated only when a response is received. These views can disagree.

When a result is surprising, identify which tool's state is out of date. A Repeater tab captured ten minutes ago may contain a token that has since rotated. A curl jar may not include a cookie set by JavaScript. A browser profile may hold a stale session from a previous exercise. Comparing the exact Cookie header in each tool usually reveals the mismatch.

The safest habit is to start each major test by logging in fresh and capturing a new request. Use that request as the baseline and keep it in a dedicated Repeater tab. Record the time of capture in your notes.

## Where to go next

Read [[Cookies]], [[Authentication-Web]], [[Authorization-Web]], [[Sequencer]], and [[API-Testing-Burp]]. The vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Session Management Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/) — OWASP, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Sequencer documentation](https://portswigger.net/burp/documentation/desktop/tools/sequencer) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Repeater documentation](https://portswigger.net/burp/documentation/desktop/tools/repeater) — PortSwigger, current. Accessed 2026-11-25.
- [HTTP State Management Mechanism, RFC 6265](https://www.rfc-editor.org/rfc/rfc6265) — IETF, 2011. Accessed 2026-11-25.
