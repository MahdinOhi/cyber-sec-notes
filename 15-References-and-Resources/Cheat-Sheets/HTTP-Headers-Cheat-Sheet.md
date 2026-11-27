---
title: HTTP Headers Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, http, headers, web-security, md n]
url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers
related_modules: ["07-Web-Security", "01-Networking-Fundamentals", "15-References-and-Resources"]
---

# HTTP Headers Cheat Sheet

> [!info]+ Key idea
>
> HTTP headers are name and value pairs carried in requests and responses. They control caching, content type, cookies, and security policy. Read them with browser tools or `curl` in a lab.

## 1. Topic and purpose

An HTTP message has three parts. A start line describes the request or response. A set of headers follows. An optional body carries data. Headers are metadata. They tell the other side how to handle the message.

Headers matter for security. A response header can tell the browser to block framing. A request header can carry a session cookie. A missing header can allow a browser to guess a content type. Understanding headers is a basic skill for web security work.

This cheat sheet explains common request and response headers. It uses synthetic lab examples. Do not send crafted requests to systems you do not own.

## 2. Background

Early HTTP had few headers. As the web grew, new needs appeared. Cookies required a header. Caching required control fields. Security issues such as clickjacking led to new response headers. Each header is defined in a specification or a de facto standard.

Some headers are standard and stable. Examples include `Content-Type`, `Host`, and `Set-Cookie`. Others are newer and may not be supported everywhere. Always check current documentation before relying on a header. The MDN reference linked below is a good starting point.

## 3. Prerequisites

- Basic knowledge of HTTP requests and responses. See `01-Networking-Fundamentals/`.
- A lab web server you control.
- `curl` installed, or browser developer tools.
- A separate browser profile for lab work.

## 4. Header categories and summary

| Category | Header | Meaning |
|---|---|---|
| Request | `Host` | Target host name and port |
| Request | `User-Agent` | Client application description |
| Request | `Accept` | Media types the client accepts |
| Request | `Cookie` | Cookies sent with the request |
| Request | `Authorization` | Credentials for authentication |
| Request | `Referer` | Previous page address |
| Request | `Origin` | Origin that initiated a request |
| Response | `Content-Type` | Media type of the body |
| Response | `Content-Length` | Body size in bytes |
| Response | `Set-Cookie` | Instruction to store a cookie |
| Response | `Cache-Control` | Caching rules |
| Response | `Location` | Redirect target |
| Response | `Server` | Server software description |
| Security | `Content-Security-Policy` | Resource loading policy |
| Security | `X-Content-Type-Options` | Disable MIME sniffing |
| Security | `Strict-Transport-Security` | Require HTTPS |
| Security | `X-Frame-Options` | Limit framing |
| Security | `Access-Control-Allow-Origin` | Cross-origin sharing rule |

## 5. Syntax and parameters

A header line has a name, a colon, and a value. Names are case-insensitive. Values are usually case-sensitive. Each header appears on its own line.

```text
Header syntax:
Name: value

Request example:
GET /lab HTTP/1.1
Host: lab-app.local
User-Agent: lab-client/1.0
Accept: text/html
Cookie: session=synthetic-token
```

```bash
# Show response headers from a lab server.
curl -I http://lab-app.local/

# Send a custom header in a lab request.
curl -H "X-Lab-Test: synthetic" http://lab-app.local/

# Show the full request and response headers.
curl -v http://lab-app.local/
```

The `-I` flag fetches headers only. The `-H` flag adds a request header. The `-v` flag prints the conversation. These commands are safe when the target is your own lab server.

## 6. Important headers explained

`Host` selects which virtual host should answer. A server may host several sites on one address. `User-Agent` describes the client. It is controllable and must not be trusted for security decisions.

`Content-Type` tells the browser how to interpret the body. `text/html` means HTML. `application/json` means JSON data. `X-Content-Type-Options: nosniff` stops the browser from guessing a different type.

`Set-Cookie` creates or updates a cookie. It can carry attributes such as `HttpOnly`, `Secure`, and `SameSite`. Those attributes are covered in the cookies cheat sheet. `Cache-Control` controls whether a response may be stored and reused.

`Authorization` carries credentials. A common scheme is Bearer, used with tokens. Never log this header in plain text. `Referer` shows the previous page. It can leak path information to another site. `Origin` shows which site started a cross-origin request.

`Strict-Transport-Security` tells the browser to use HTTPS only. `Content-Security-Policy` restricts where resources may load from. `X-Frame-Options` limits framing to prevent clickjacking. `Access-Control-Allow-Origin` is part of cross-origin resource sharing.

## 7. Practical examples in an authorized lab

### Example A: inspect a response

```bash
curl -I https://lab-app.local/
```

Read the status line first. Then read `Content-Type`. Then check the security headers. Note which ones are missing.

### Example B: check a redirect

```bash
curl -I http://lab-app.local/old
```

A status of 301 or 302 comes with a `Location` header. The browser follows that address. Check that it stays inside the lab.

### Example C: send a test header

```bash
curl -H "X-Lab-Probe: synthetic-value" -v http://lab-app.local/
```

The verbose output shows the request header you added. If the server echoes it, the application reads custom headers. Note that fact in your lab report.

## 8. Output format and interpretation

A header list is plain text. Each line ends with a carriage return and line feed. A blank line separates headers from the body. `curl -I` shows only the header section.

A long `Server` value may reveal a version. Version details help an attacker match known issues. Many teams remove or generalise that header. A missing security header is not always a vulnerability. Context matters.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `curl: (7) Failed to connect` | Server not running | Start the lab server |
| Empty header output | Server does not answer HEAD | Use `curl -v` with GET |
| Header not applied | Wrong name or value format | Check syntax and server config |
| `401 Unauthorized` | Missing credentials | Add `Authorization` for the lab |
| Redirect loop | Bad `Location` value | Check server rules |
| Garbled output | Binary body included | Use `-I` or `-D -` |

## 10. Troubleshooting

Confirm the server responds with a simple GET. Then use `-I`. If HEAD behaves differently, use `curl -D - -o /dev/null` to dump headers while discarding the body. Check header spelling. Names are case-insensitive, but values may not be.

For security headers, check the response after any redirect. A login page may set a header that the final page lacks. Inspect each step with `-v`.

## 11. Security considerations

- Treat all request headers as untrusted input.
- Do not trust `Referer` or `User-Agent` for authorization.
- Remove verbose server banners where possible.
- Set security response headers deliberately. See the CSP and Cookies cheat sheets.
- Do not put secrets in `Referer` URLs.
- Never log authorization headers in shared files.

## 12. Limitations

Headers are only part of HTTP behaviour. A header can be stripped by a proxy. Browser support for newer headers varies. A response header does not guarantee enforcement by every client. Test in the browsers you support.

## 13. A repeatable learning workflow

1. Start a lab web server.
2. Run `curl -I` and save the output.
3. Mark each header you recognise.
4. Identify one missing security header.
5. Add a custom request header with `-H`.
6. Compare two responses.
7. Write a short note about what each header does.

## 14. Comparison: request and response headers

Request headers describe the client and its needs. Response headers describe the server and its instructions. `Cookie` travels in requests. `Set-Cookie` travels in responses. `Accept` asks for a type. `Content-Type` states a type. This pairing helps you remember direction.

Some headers appear in both. `Cache-Control` can appear in either direction. `Content-Length` can describe a request body or a response body. Always read the start line before you interpret a header.

## 15. Key terms

A header is a name and value pair in an HTTP message. Metadata is data about data. A status code is a three-digit result code. A media type describes the format of a body. A virtual host is several sites on one address.

MIME sniffing means guessing a content type from bytes. A directive is an instruction in a header value. An origin is a scheme, host, and port combination. Use these terms in a web test report.

## 16. Study questions

Question: What does `-I` do in curl? Answer: It requests headers only, using the HEAD method where supported.

Question: Why not trust the `Referer` header? Answer: It is controlled by the client and can be changed or omitted.

Question: What does `X-Content-Type-Options: nosniff` do? Answer: It tells the browser not to guess a different content type.

Question: Which header carries a session cookie to the server? Answer: The `Cookie` request header.

Question: What is `Location` used for? Answer: It names the destination of a redirect response.

## 17. Summary

HTTP headers carry the instructions around a web message. Learn the common request and response headers first. Use `curl -I` and `curl -v` in a lab to see them. Then study security headers one at a time. Remember that a client controls request headers. Treat them as input, never as fact.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The HTTP Headers topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to HTTP Headers and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise HTTP Headers. It keeps the exercise safe and repeatable.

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

The HTTP Headers material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [MDN HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — MDN contributors. Accessed 2026-11-27.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `15-References-and-Resources/Cheat-Sheets/Cookies-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/CSP-Cheat-Sheet.md`.
