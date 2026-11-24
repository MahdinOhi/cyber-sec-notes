---
title: Cookies in Web Security Testing
aliases:
  - HTTP Cookies
  - Browser Cookies
tags:
  - web-security
  - cookies
  - http
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Cookies in Web Security Testing

> [!info]+ Key idea
>
> A cookie is a small piece of data that a server asks a browser to store and send back with later requests. Because cookies often carry the session identifier, reading and protecting them is central to both web testing and web defence.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What a cookie is

HTTP is stateless, which means the server does not remember a previous request on its own. A cookie is a mechanism for carrying small amounts of state on the client. The server sends a Set-Cookie header in a response. The browser stores the value according to the rules in that header. On later matching requests, the browser adds a Cookie header containing the stored name and value.

Cookies were introduced in the mid 1990s and formalised in RFC 6265 in 2011, which was updated in principle by later draft work. The original purpose was to keep a shopping basket or remember a preference. Modern applications use cookies mainly for sessions, authentication tokens, and tracking identifiers.

> [!note]+ Where the detail lives
>
> The formal cookie specification belongs in `01-Networking-Fundamentals/`. The session and authentication theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`. This note explains what a tool user must observe and change.

## Cookie structure and attributes

A Set-Cookie header begins with a name and a value separated by an equals sign. Additional attributes follow, separated by semicolons. A typical header looks like this.

```text
Set-Cookie: session=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

The attributes control when the browser stores and sends the cookie.

- Path limits which request paths include the cookie. A Path of `/` means all paths on the host.
- Domain controls which hosts may receive the cookie. Without it, the cookie is host only and is not sent to subdomains.
- Expires or Max-Age gives a lifetime. Without either, the cookie is a session cookie and is normally removed when the browser closes.
- HttpOnly prevents JavaScript from reading the cookie through the document.cookie property. It does not prevent the browser from sending it.
- Secure allows the browser to send the cookie only over HTTPS.
- SameSite restricts whether the browser sends the cookie on cross site requests. Its common values are Strict, Lax, and None. A cookie with SameSite=None must also be Secure.

## The cookie lifecycle

The diagram below shows how a cookie moves between the browser and the application.

```mermaid
flowchart TD
    A["Browser sends a login request"] --> B["Server validates the credentials"]
    B --> C["Server returns Set-Cookie with a token"]
    C --> D["Browser stores the cookie"]
    D --> E["Browser sends Cookie on later requests"]
    E --> F["Server reads the token and finds the session"]
    F --> G["Server returns protected content"]
    G --> H["Logout or expiry removes the cookie"]
```

The important observation is that the server never sees the browser's cookie jar. It only sees whatever the browser chose to send. A tester who edits a request and removes the Cookie header is simulating a browser that has no session, which is a useful baseline test.

## Reading cookies in Burp

Burp records every Set-Cookie response header in HTTP history and shows every Cookie request header in the message viewer. To inspect a session token, find the login response in history and read the Set-Cookie line. Then find a protected request and read its Cookie line. The two should match, apart from changes caused by token rotation.

How the request moves through Burp matters here. When interception is on, the Cookie header is visible before the request reaches the server. You can delete it, replace it with another value, or add a second Cookie header. The server responds to exactly what you send, not to what the browser intended. After forwarding, the response is recorded in HTTP history, where any new Set-Cookie header can be read.

For repeated tests, send the request to Repeater. Each Repeater tab holds its own message, so one tab can keep the valid cookie while another experiments. This avoids destroying your session during a test.

> [!warning]+ Test carefully with live sessions
>
> Logging out or expiring a session while testing will invalidate the token in your Repeater tabs. Use a dedicated lab account and dummy credentials. Take a snapshot of the virtual machine before beginning.

## Command line cookie work

Curl can save cookies to a file and reuse them.

```bash
# Log in and save any cookies to a jar file
curl -s -c lab-cookies.txt -d "username=test&password=test" http://127.0.0.1:8080/login

# Reuse the saved cookies on a protected request
curl -s -b lab-cookies.txt http://127.0.0.1:8080/dashboard

# Send a hand written cookie value
curl -i -H "Cookie: session=abc123" http://127.0.0.1:8080/dashboard

# Show only the response headers to inspect Set-Cookie
curl -I -b lab-cookies.txt http://127.0.0.1:8080/dashboard
```

The `-c` flag writes cookies from the response to a jar file. The `-b` flag reads cookies from a jar file or accepts a literal Cookie header value. The jar file format is plain text and can be inspected with a text editor, which is useful for learning. All values shown are dummy values against a local lab address.

Python's requests library offers a similar capability for scripts.

```python
import requests

session = requests.Session()
login = session.post(
    "http://127.0.0.1:8080/login",
    data={"username": "test", "password": "test"},
)
print(login.status_code)
print(dict(session.cookies))

dashboard = session.get("http://127.0.0.1:8080/dashboard")
print(dashboard.status_code)
```

A requests Session object keeps cookies automatically between calls. The example uses a local target and dummy credentials. Install the library from the official python package index inside a lab virtual environment before use.

## Security analysis

Cookies create several security questions.

The first is theft. If an attacker can read or guess a session cookie, they can impersonate the user. Cross site scripting can read a cookie unless HttpOnly is set. An unencrypted network can expose a cookie unless Secure and HTTPS are used. A shared computer can leave cookies in a browser profile.

The second is fixation. If an application accepts a session identifier supplied by the attacker before login and continues to use it after login, the attacker can know the victim's session value. The correct defence is to issue a new identifier at authentication time. A tester checks this by setting a chosen cookie value before login and observing whether the server changes it.

The third is scope. A cookie without HttpOnly, without Secure, with an overly broad Domain, or with SameSite=None when it is not needed gives an attacker more opportunities. These are configuration findings and should be recorded with the exact header.

The fourth is predictability. If a session token is short, sequential, or built from visible data, an attacker may guess another user's token. Sequencer in Burp is designed to test token randomness, and it is available in Community Edition. See [[Sequencer]].

Detection from a defensive view means monitoring for many requests with different cookie values, which can indicate token guessing, and for tokens used from unexpected addresses. Mitigation includes secure attributes, token rotation at login, long random values, and server side expiry.

## Edition specific notes

Cookie inspection works in Burp Suite Community Edition because the proxy, HTTP history, Repeater, and Sequencer are all part of the Community toolkit. The message editor's Explain Selected Text feature is marked Pro only in the official documentation, so do not depend on it when explaining a response to a Community user. Automated scanning of cookie attributes is part of the Professional scanner, which is not available in Community. Manual inspection of the Set-Cookie header works in both.

## Advanced topics

Cookie prefixes add guarantees through naming. A cookie whose name begins with `__Secure-` must be set with Secure from a secure origin. A cookie beginning with `__Host-` must be Secure, host only, set with Path=/, and must not have a Domain attribute. Browsers enforce these rules. They are a defence against a subdomain writing a cookie that is sent to the main site.

Third party cookies are set by a domain other than the site being visited. They are widely used for tracking and are increasingly blocked by browsers. A tester may see fewer third party requests in a modern browser than in older documentation, which changes what appears in HTTP history.

Cookie jars in command line tools do not implement every browser rule. Domain matching, SameSite decisions, and expiration are simplified. If a curl test disagrees with a browser, trust the browser for realistic behaviour and use curl for controlled reproduction.

Large cookies can exceed header size limits. A server may reject the request with a 431 status code. When a test adds several cookies, watch for this rather than assuming an application error.

## Cookie attributes in more detail

Each attribute changes the circumstances in which a cookie is stored or sent, and a tester should be able to explain each one.

Path and Domain together define the cookie's scope. A cookie set with Path=/admin is sent only to paths beginning with /admin, even though another application on the same host may need it. A cookie set with Domain=example.local is sent to that host and its subdomains, which increases exposure if a subdomain is compromised. The most restrictive useful scope is the safer choice.

Expires takes a date, while Max-Age takes a number of seconds. Max-Age takes precedence when both are present. A persistent cookie survives a browser restart, which is convenient for users but extends the window in which a stolen token remains useful. A session cookie disappears when the browser closes, though some browsers restore session cookies after a crash, so the name should not be taken as a guarantee.

HttpOnly is a browser instruction, not encryption. It blocks JavaScript reads through document.cookie but the value still travels in every matching request and is still visible in a proxy. Secure prevents the browser from sending the cookie over plain HTTP. On a local lab using plain HTTP, a Secure cookie may simply never be sent, which can make a test appear to fail.

SameSite is the newest of the common attributes and has subtle behaviour. Strict means the cookie is not sent on any cross site request. Lax allows it on top level navigations using a safe method. None allows all cross site sending but requires Secure. Browser implementations have changed over time, so check current behaviour when a test depends on it.

## A worked session cookie test

The following sequence is safe on a local lab application and demonstrates the value of careful observation.

The tester first logs in and records the Set-Cookie header from the response. The token value is copied into a note, with the surrounding whitespace preserved. The tester then opens a Repeater tab containing a protected request and confirms that the response shows the user's name.

Next the tester changes one character in the token and sends the request. The expected response is a redirect to the login page or a 401 or 403 status. If the application still shows the user's name, the token may not be what grants access, and the tester should look for another identifier.

Then the tester removes the cookie entirely. The response should match the changed token case. If it does not, the application may be using a different mechanism such as a URL parameter.

Finally the tester logs in again and compares the new token with the old one. A changed value shows rotation at login. An identical value is a warning sign for session fixation.

Every step uses the same request template, and only the Cookie header changes. That discipline makes the result interpretable and produces clean evidence for a report.

## Tools for cookie inspection

Different tools show different parts of cookie behaviour. The table below is a practical comparison.

| Tool | What it shows | Best use |
|---|---|---|
| Browser cookie settings | Stored cookies and attributes | Verifying what the browser kept |
| Browser developer tools | Cookie header on each request | Quick inspection during browsing |
| Burp HTTP history | Every Set-Cookie and Cookie header | Complete record of a test |
| curl cookie jar | Plain text stored cookies | Reproducible command line tests |
| Sequencer | Statistical properties of tokens | Checking randomness of a value |

Use the browser to confirm that an attribute is enforced, Burp to capture the full sequence, and Sequencer when the question is whether the token itself is predictable. When tools disagree, the browser is usually right about storage rules and the proxy is usually right about what was sent.

## Common mistakes

A frequent error is editing a Cookie header in a request but leaving an old session value in another header or in the URL. Another is assuming that removing a cookie always causes a logout; some applications fall back to another identifier. A third is forgetting that Set-Cookie appears in responses, not requests, so a tester who only looks at requests never sees token rotation.

## Cleanup

Delete cookie jar files after the exercise, close the lab browser profile, clear site data, and restore the virtual machine snapshot. Do not carry cookies between labs, even for the same application, because stale tokens produce confusing results.

## Cookie handling in scripts and automation

Automation often breaks cookie behaviour in ways that a browser handles correctly. A requests Session object in Python keeps cookies, but it does not enforce every browser rule. Domain matching is simplified, SameSite is not applied, and expiration is handled by the library rather than by a shared jar. If a scripted result disagrees with a browser result, treat the browser as authoritative for realistic behaviour and use the script for controlled reproduction.

Curl's cookie jar is plain text and can be read directly, which makes it useful for teaching. A line beginning with a hash comment records a Netscape style format, and each cookie line lists the domain, flag, path, secure marker, expiry, name, and value. Reading that file after a login shows exactly what the command line client stored, including whether a Secure attribute prevented a cookie from being saved over plain HTTP.

A practical habit is to save the jar after every login and compare jars across sessions. If a new session produces a token with the same value, note it. If the jar contains cookies from an earlier exercise, delete it rather than reusing it, because stale tokens produce confusing results.

## Where to go next

Read [[Sessions-Web]], [[Authentication-Web]], the cookie related header topics in [[HTTP-Headers]], and [[Sequencer]] for token randomness testing. The vulnerability theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [HTTP State Management Mechanism, RFC 6265](https://www.rfc-editor.org/rfc/rfc6265) — IETF, 2011. Accessed 2026-11-25.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Testing Guide: Session Management](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/) — OWASP, current. Accessed 2026-11-25.
- [Burp Sequencer documentation](https://portswigger.net/burp/documentation/desktop/tools/sequencer) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Proxy HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
