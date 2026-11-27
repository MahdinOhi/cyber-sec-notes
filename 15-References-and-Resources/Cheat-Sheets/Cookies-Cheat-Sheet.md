---
title: Cookies Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, cookies, http, session-management, web-security]
url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
related_modules: ["07-Web-Security", "11-Identity-and-Access-Management"]
---

# Cookies Cheat Sheet

> [!info]+ Key idea
>
> A cookie is a small piece of data stored by a browser and sent with later requests to the same site. Cookies keep session state in an otherwise stateless protocol. Set the right attributes to reduce theft and misuse.

## 1. Topic and purpose

HTTP is stateless. Each request stands alone. A web application still needs to know which user is logged in. Cookies solve this by storing a small value in the browser. The browser sends that value with each matching request. The server uses it to find the session.

Cookies are defined in RFC 6265 and later updates. A server creates one with a `Set-Cookie` response header. The browser stores it and returns it in a `Cookie` request header. Cookies have attributes that control lifetime, scope, and access.

This cheat sheet explains those attributes and shows safe settings. Examples use synthetic values and a lab server.

## 2. Background

Before cookies, sites used URL parameters or hidden form fields to keep state. Those methods leaked information into addresses and history. Cookies moved state into a browser-managed store. The design is simple but has risks. A stolen cookie can be replayed as if it were the user.

Cookies are host-scoped. A cookie set by one host is not sent to another host, unless the domain attribute allows a parent domain. Path scoping further limits which requests include the cookie.

> [!warning]+ Cookies are credentials
>
> A session cookie often acts as proof of login. Treat it as a secret. Do not log it, place it in URLs, or expose it to scripts.

## 3. Prerequisites

- A lab web application you control.
- Browser developer tools or `curl`.
- Basic HTTP knowledge. See the HTTP Headers cheat sheet.
- Understanding of sessions. See `11-Identity-and-Access-Management/`.

## 4. Attribute summary

| Attribute | Example | Purpose |
|---|---|---|
| `Expires` | `Expires=Wed, 21 Oct 2026 07:28:00 GMT` | Fixed expiry date |
| `Max-Age` | `Max-Age=3600` | Lifetime in seconds |
| `Domain` | `Domain=lab.local` | Hosts that receive the cookie |
| `Path` | `Path=/app` | URL path prefix |
| `Secure` | `Secure` | Send only over HTTPS |
| `HttpOnly` | `HttpOnly` | Block JavaScript access |
| `SameSite` | `SameSite=Lax` | Control cross-site sending |
| `__Host-` prefix | `__Host-session` | Require Secure, Path=/, no Domain |
| `__Secure-` prefix | `__Secure-session` | Require Secure |
| `Partitioned` | `Partitioned` | Partition storage by top-level site |

`Max-Age` takes precedence over `Expires` when both are present. A session cookie has neither and usually ends when the browser closes.

## 5. Syntax and examples

```text
Set-Cookie response syntax:
Set-Cookie: NAME=VALUE; Attribute1; Attribute2=value

Example with safe attributes:
Set-Cookie: lab-session=synthetic-token; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=3600
```

```bash
# Save cookies from a lab response into a jar file.
curl -c /labs/cookie-jar.txt http://lab-app.local/login

# Send cookies from the jar with a later request.
curl -b /labs/cookie-jar.txt http://lab-app.local/dashboard

# Show the header conversation including cookies.
curl -v -b /labs/cookie-jar.txt http://lab-app.local/dashboard
```

The `-c` flag writes received cookies to a jar. The `-b` flag reads cookies from a jar. Cookie jars are plain text. Keep them in the lab and delete them afterwards.

## 6. Attributes explained

`HttpOnly` stops JavaScript from reading the cookie. This reduces the impact of cross-site scripting. `Secure` makes the browser send the cookie only over HTTPS. `SameSite` limits sending on cross-site requests. A value of `Strict` is strongest. A value of `Lax` allows top-level navigation. A value of `None` requires `Secure`.

`Domain` broadens scope. A value of `lab.local` lets subdomains receive the cookie. An unset value limits the cookie to the exact host. `Path` limits which URL prefixes receive it. A path of `/app` excludes `/other`.

Cookie prefixes encode requirements in the name. A name starting with `__Host-` must have `Secure`, `Path=/`, and no `Domain`. A name starting with `__Secure-` must have `Secure`. These prefixes prevent a subdomain from overriding a protected cookie.

`Partitioned` separates storage by top-level site. It is part of work on third-party cookie restrictions. Support varies. Check current documentation before relying on it.

## 7. Practical examples in an authorized lab

### Example A: inspect cookies in a response

```bash
curl -I http://lab-app.local/login
```

Read each `Set-Cookie` line. Note whether `HttpOnly` and `Secure` are present. Note the `SameSite` value.

### Example B: test a cookie jar

1. Log in to the lab application with `curl -c`.
2. Confirm the jar contains a synthetic session value.
3. Request a protected page with `curl -b`.
4. Confirm the page loads.
5. Delete the jar.

### Example C: check JavaScript access

1. Open the lab site in a browser.
2. Open developer tools.
3. In the console, read `document.cookie`.
4. Confirm that an `HttpOnly` cookie does not appear.
5. Record the result.

## 8. Output format and interpretation

A cookie jar is text with tab-separated fields. Fields include domain, flag, path, secure flag, expiry, name, and value. Lines starting with `#` are comments. A leading `#HttpOnly_` prefix may mark an HTTP-only cookie in some implementations.

The browser cookie view shows name, value, domain, path, expiry, and flags. Check both views. They may differ in how they mark attributes.

A missing `Secure` attribute on an HTTPS site is a common mistake. A `SameSite=None` value without `Secure` is invalid in modern browsers.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Cookie not sent | Domain or path mismatch | Check jar and request URL |
| Browser rejects cookie | Invalid attribute combination | Add `Secure` with `SameSite=None` |
| JavaScript cannot read cookie | `HttpOnly` is set | Expected behaviour |
| Session lost on redirect | Domain mismatch between hosts | Align domains in the lab |
| Cookie expires too soon | Wrong `Max-Age` | Check server setting |
| Cross-site request omits cookie | `SameSite=Strict` or `Lax` | Intended behaviour |

## 10. Troubleshooting

Check the response header first. If `Set-Cookie` is missing, the server did not issue one. If it is present, check the attributes. A wrong `Domain` often explains a cookie that never returns.

Next check the browser. Remove existing cookies for the lab host and retry. Check the console for storage warnings. Modern browsers report rejected cookies there.

For `curl`, inspect the jar. Confirm the domain and path match your request. Use `-v` to see the exact `Cookie` header sent.

## 11. Security considerations

- Set `HttpOnly` on session cookies.
- Set `Secure` on every cookie used over HTTPS.
- Use `SameSite=Lax` or `Strict` where the application allows it.
- Use cookie prefixes when you need strong guarantees.
- Rotate a session value after login.
- Never place a session token in a URL.
- Delete cookie jars and browser profiles after the lab.

## 12. Limitations

Cookies are limited in size. A browser may reject too many. Cookie scope rules are subtle across subdomains. Third-party cookie policies change over time. A cookie does not protect the session from replay if an attacker steals it. Server-side controls are still required.

## 13. A repeatable learning workflow

1. Start a lab app with a login form.
2. Log in with `curl -c` and save a jar.
3. Read the `Set-Cookie` header and list its attributes.
4. Request a protected page with `-b`.
5. Inspect `document.cookie` in the browser console.
6. Change one attribute in the lab server config.
7. Observe the behaviour change.
8. Delete the jar and clear browser cookies.

## 14. Comparison: cookies and tokens

Cookies are stored and sent automatically by the browser. Tokens in memory must be added by application code. Cookies can be protected with `HttpOnly`, which blocks JavaScript access. A token in local storage is readable by scripts. Both can be stolen. Cookies rely on browser rules; tokens rely on application handling.

A session cookie usually holds an identifier. The server holds the session data. A self-contained token holds data inside a signed structure. That topic is covered in the JWT Validation cheat sheet.

## 15. Key terms

A session is a server-side record of a user's state. A cookie jar is a file of stored cookies. An attribute is an instruction in a `Set-Cookie` header. A prefix is a naming rule that implies attributes. Cross-site means a request from another site.

Expiry is the time after which a cookie is no longer sent. Scope is the set of hosts and paths that receive it. Replay means using a stolen value as the real user. Use these terms in a web security note.

## 16. Study questions

Question: What does `HttpOnly` prevent? Answer: It prevents JavaScript from reading the cookie. It does not prevent the browser from sending it.

Question: Why pair `SameSite=None` with `Secure`? Answer: Modern browsers require it. Without `Secure`, the cookie is rejected.

Question: What does `Domain` change? Answer: It allows subdomains to receive the cookie. Leaving it unset limits the cookie to the exact host.

Question: Why not put a session token in a URL? Answer: URLs appear in history, logs, and referrer headers. That exposes the token.

Question: How does `Max-Age` differ from `Expires`? Answer: `Max-Age` is a number of seconds from now. `Expires` is a fixed date. `Max-Age` wins when both are set.

## 17. Summary

Cookies keep state in a stateless protocol. Their attributes decide when and where they are sent. Set `HttpOnly`, `Secure`, and an appropriate `SameSite` value on session cookies. Inspect real headers with `curl` and browser tools in your lab. Treat the cookie value as a credential and clean up all lab cookies.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Cookies topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Cookies and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Cookies. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The Cookies material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — MDN contributors. Accessed 2026-11-27.
- [RFC 6265](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `11-Identity-and-Access-Management/`, `15-References-and-Resources/Cheat-Sheets/HTTP-Headers-Cheat-Sheet.md`.
