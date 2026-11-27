---
title: CORS Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, cors, http, browser-security, web-security]
url: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
related_modules: ["07-Web-Security", "11-Identity-and-Access-Management"]
---

# CORS Cheat Sheet

> [!info]+ Key idea
>
> Cross-Origin Resource Sharing, shortened to CORS, is a browser rule that decides whether script on one origin may read a response from another. The server grants permission with response headers. A permissive rule can expose data.

## 1. Topic and purpose

Browsers apply the same-origin policy. Script from one origin cannot read a response from another origin by default. An origin is a scheme, host, and port combination. This rule protects users from a malicious site reading private data.

CORS relaxes that rule in a controlled way. A server can state which origins may read its responses. It does this with `Access-Control-Allow-*` headers. The browser enforces the rule. The server only declares policy.

CORS matters for security reviews. A wildcard origin may let any site read public data. A wildcard combined with credentials is invalid but sometimes misconfigured. Reflection of an arbitrary origin is dangerous.

## 2. Background

Older web pages rarely needed cross-origin reads. Modern applications call APIs on other hosts. Developers needed a safe way to allow this. CORS was standardised as part of the Fetch specification. It replaced ad hoc mechanisms such as JSONP.

CORS is not authentication. A CORS header does not prove who the user is. It only controls whether the browser lets a script see the response. Server-side authorization is still required.

> [!warning]+ CORS is enforced by browsers
>
> Command-line tools such as `curl` ignore CORS. A response readable with `curl` may be blocked in a browser. Test both views in a lab.

## 3. Prerequisites

- A lab API server and a lab page on a different origin.
- Browser developer tools.
- `curl` for direct requests.
- Basic HTTP and JavaScript knowledge. See `07-Web-Security/`.

## 4. Header summary

| Header | Direction | Meaning |
|---|---|---|
| `Origin` | Request | Origin that started the request |
| `Access-Control-Allow-Origin` | Response | Origin allowed to read the response |
| `Access-Control-Allow-Methods` | Response | Methods allowed in a preflight |
| `Access-Control-Allow-Headers` | Response | Headers allowed in a preflight |
| `Access-Control-Allow-Credentials` | Response | Whether credentials are allowed |
| `Access-Control-Expose-Headers` | Response | Headers scripts may read |
| `Access-Control-Max-Age` | Response | Preflight cache lifetime |
| `Vary: Origin` | Response | Cache key includes the origin |

## 5. Syntax and examples

```text
Simple response allowing one origin:
Access-Control-Allow-Origin: https://lab-client.local
Vary: Origin

Preflight response:
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type
Access-Control-Max-Age: 600
```

```bash
# Send a request with an Origin header to a lab API.
curl -i -H "Origin: https://lab-client.local" https://lab-api.local/data

# Simulate a preflight request.
curl -i -X OPTIONS https://lab-api.local/data \
  -H "Origin: https://lab-client.local" \
  -H "Access-Control-Request-Method: POST"
```

The `-i` flag prints headers and body. The `-X OPTIONS` flag sends a preflight request. The `-H` flags add the relevant headers. Use only lab addresses.

## 6. Simple requests and preflight

A simple request uses a safe method such as GET or POST and a limited set of headers. The browser sends it directly and checks the response header. A request with a custom header or a method such as PUT triggers a preflight first.

A preflight is an `OPTIONS` request. It asks the server which methods and headers are allowed. The browser sends the real request only if the answer permits it. This adds a round trip. `Access-Control-Max-Age` lets the browser cache the answer.

```mermaid
flowchart TD
  A["Script wants cross-origin request"] --> B{"Simple request"}
  B -->|Yes| C["Send request with Origin"]
  B -->|No| D["Send OPTIONS preflight"]
  D --> E["Server returns allowed methods"]
  E --> C
  C --> F["Browser checks Allow-Origin"]
```

The diagram shows both paths. Preflight is a safety check, not an authorization step. The browser still enforces the final response rule.

## 7. Parameters explained

`Access-Control-Allow-Origin` can hold a single origin or `*`. A wildcard means any origin may read the response. A wildcard cannot be combined with credentials in a valid configuration. A list of origins is not allowed in one header value. The server must choose one value and vary the cache.

`Access-Control-Allow-Credentials: true` allows the browser to include cookies on a cross-origin request. It also requires an explicit origin in `Allow-Origin`. `Access-Control-Expose-Headers` lists response headers that scripts may read. By default only a few simple headers are visible.

`Vary: Origin` tells caches that responses differ by origin. Without it, a cached response for one origin may be served to another. That is a common CORS bug.

## 8. Practical examples in an authorized lab

### Example A: observe a blocked read

1. Host a lab page at `https://lab-client.local`.
2. Host an API at `https://lab-api.local` with no CORS headers.
3. In the page script, call the API with `fetch`.
4. Open developer tools and read the console error.
5. Note that the request may still have reached the server.

### Example B: add a safe rule

1. Configure the lab API to return `Access-Control-Allow-Origin: https://lab-client.local`.
2. Add `Vary: Origin`.
3. Reload the page and confirm the read succeeds.

### Example C: test the preflight

1. Change the script to send a custom header.
2. Watch the network tab for an `OPTIONS` request.
3. Read the preflight response headers.
4. Add the allowed header to the server response.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Browser blocks read | Missing `Allow-Origin` | Add the correct origin |
| Credentialed request fails | Wildcard with credentials | Use an explicit origin |
| Preflight fails | Method or header not allowed | Update the allow lists |
| Cached response leaks | Missing `Vary: Origin` | Add the header |
| `curl` succeeds but browser fails | CORS enforced only by browser | Check response headers |
| Multiple origins rejected | Server sent a comma-separated list | Return one origin and vary |

## 10. Troubleshooting

Read the browser console message first. It usually names the missing header. Then inspect the network tab. Check the `Origin` request header and the `Access-Control-Allow-Origin` response header. Confirm they match exactly, including scheme and port.

For preflight failures, check the `OPTIONS` response. Confirm it returns the requested method and header. Check that the status is not a redirect. A redirect during preflight often fails.

For credential problems, confirm both sides. The script must set credentials. The server must return `Allow-Credentials: true` and an explicit origin.

## 11. Security considerations

- Avoid `Access-Control-Allow-Origin: *` on responses with private data.
- Never reflect an unvalidated origin without a whitelist.
- Always include `Vary: Origin` when the response depends on origin.
- Remember that CORS does not protect server-to-server calls.
- Test with a second lab origin to confirm the rule.
- Do not use CORS as a substitute for authentication.

## 12. Limitations

CORS applies to browsers, not to tools. It does not stop a direct HTTP client. It does not prevent cross-site request forgery. It controls reading, not sending. Browser behaviour changes over time. Check current documentation for new rules around private network access.

## 13. A repeatable learning workflow

1. Create two lab origins.
2. Call the API without CORS headers and record the error.
3. Add one allowed origin and confirm success.
4. Add a custom header and observe the preflight.
5. Enable credentials and fix any errors.
6. Add `Vary: Origin` and inspect cache headers.
7. Write a short note about each header used.

## 14. Comparison with CSP

CORS controls which origins may read a response from your server. Content Security Policy controls which resources your page may load. CORS is about outgoing data. CSP is about incoming resources. Both use response headers and both are enforced by the browser. They solve different problems.

## 15. Key terms

An origin is a scheme, host, and port pair. Cross-origin means a different origin. Same-origin policy is the browser rule that blocks cross-origin reads. A preflight is a preliminary `OPTIONS` request. A whitelist is an explicit set of allowed values.

Credentials are cookies or authorization headers sent with a request. A cache key identifies a stored response. Reflection means copying input into a response header. Use these terms when you describe a CORS issue.

## 16. Study questions

Question: Does CORS stop a request from being sent? Answer: Not always. It mainly stops the browser from letting script read the response.

Question: Why is `*` risky with credentials? Answer: The specification forbids it. Browsers reject the combination. An explicit origin is required.

Question: What triggers a preflight? Answer: A custom header, a non-simple method, or certain content types.

Question: Why add `Vary: Origin`? Answer: It prevents a cache from serving a response built for one origin to another.

Question: Is CORS authentication? Answer: No. It is a browser policy. Server-side authorization is still needed.

## 17. Summary

CORS is a browser policy granted by server headers. Learn the direction of each header and the difference between simple requests and preflight. Test with two lab origins and watch the network tab. Keep the allowed origins tight and include `Vary: Origin`. Remember that CORS controls reading, not identity or authorization.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The CORS topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to CORS and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise CORS. It keeps the exercise safe and repeatable.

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

The CORS material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## Output format

The key output is the set of response headers. `Access-Control-Allow-Origin` names the allowed origin. `Access-Control-Allow-Credentials` states whether credentials are permitted. The browser console prints the reason when a read is blocked. Record both the request `Origin` and the response headers in your lab notes.

## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — MDN contributors. Accessed 2026-11-27.
- [Fetch Standard](https://fetch.spec.whatwg.org/) — WHATWG. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `15-References-and-Resources/Cheat-Sheets/HTTP-Headers-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/CSP-Cheat-Sheet.md`.
