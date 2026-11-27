---
title: CSRF Prevention Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, csrf, web-security, owasp, secure-coding]
url: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
related_modules: ["07-Web-Security", "11-Identity-and-Access-Management"]
---

# CSRF Prevention Cheat Sheet

> [!info]+ Key idea
>
> Cross-site request forgery makes a browser send a request the user did not intend. Cookies are attached automatically. Defences include anti-CSRF tokens, SameSite cookies, and origin checks.

## 1. Topic and purpose

A browser sends cookies automatically with matching requests. An attacker can cause a request from another site. If the application relies only on the cookie for identity, the request is treated as the user's action. This is cross-site request forgery, shortened to CSRF.

CSRF can change data. It may post a message, change an email address, or transfer a value. It usually cannot read the response because of the same-origin policy. The damage comes from the state change.

The main defence is to require a value that the attacker cannot guess or obtain. A synchronizer token works well. SameSite cookies add browser-level protection.

## 2. Background

CSRF became widely known in the mid 2000s. Many applications used cookies alone for authentication. Frameworks added token support. Browsers later added the SameSite cookie attribute. Modern applications have several layers available.

CSRF is different from XSS. XSS injects script into your site. CSRF uses your site's trust in the browser. A site with strong XSS defences can still have CSRF if it lacks tokens.

> [!note]+ Scope
>
> CSRF affects state-changing requests. A read-only GET request should not change data. If it does, fix that design first.

## 3. Prerequisites

- A lab web application with a state-changing form.
- A second lab origin that hosts a test page.
- Browser developer tools and `curl`.
- Basic cookie knowledge. See the Cookies cheat sheet.

## 4. Defence summary

| Defence | Strength | Notes |
|---|---|---|
| Synchronizer token | Strong | Token stored on server and in request |
| Double submit cookie | Moderate | Token in cookie and request must match |
| SameSite cookie | Strong helper | Browser blocks many cross-site sends |
| Custom request header | Moderate | Preflight blocks simple cross-site forms |
| Origin and Referer checks | Helper | Must be validated carefully |
| User interaction | Helper | Confirmation step for sensitive actions |

## 5. Syntax and examples

```text
Form with a token:
<form method="post" action="/lab/change">
  <input type="hidden" name="csrf_token" value="SYNTHETIC_TOKEN">
  <input type="submit" value="Submit">
</form>
```

```javascript
// Send the token in a custom header for an API request.
fetch('/lab/change', {
  method: 'POST',
  headers: { 'X-CSRF-Token': csrfToken, 'Content-Type': 'application/json' },
  body: JSON.stringify({ value: 'synthetic' })
});
```

```bash
# Send a request without a token to observe the lab server response.
curl -i -X POST -b /labs/cookie-jar.txt -d "value=synthetic" http://lab-app.local/change

# Send the same request with a token from the lab page.
curl -i -X POST -b /labs/cookie-jar.txt \
  -d "csrf_token=SYNTHETIC_TOKEN&value=synthetic" http://lab-app.local/change
```

The first request should be rejected. The second should succeed. Use only a lab server.

## 6. Parameters explained

A synchronizer token is generated per session or per request. The server stores it. The page includes it in a hidden field or header. On submission, the server compares the supplied token with the stored value. A mismatch rejects the request.

A double submit cookie places the token in both a cookie and a request value. The server compares them. It avoids server-side storage. It requires careful implementation because a subdomain can sometimes set cookies.

`SameSite=Lax` blocks many cross-site POST requests while allowing top-level navigation. `SameSite=Strict` is stronger but can break links. `SameSite=None` requires `Secure` and allows cross-site sending. Use it only when the flow needs it.

Origin and Referer checks compare the request source with the expected site. They must handle missing values. They are a helper, not a complete defence.

## 7. Practical examples in an authorized lab

### Example A: build a lab form without defence

1. Create a form that changes a synthetic value.
2. Use only a session cookie for authentication.
3. From a second lab page, submit a form to that endpoint.
4. Confirm the change occurred.

### Example B: add a token

1. Generate a random token per session.
2. Add it as a hidden field in the form.
3. Check it on the server before changing state.
4. Repeat the cross-site form and confirm rejection.

### Example C: set SameSite

1. Add `SameSite=Lax` to the lab session cookie.
2. Repeat the cross-site request.
3. Observe that the cookie is not sent on the dangerous path.
4. Record the difference.

## 8. Output format and interpretation

A rejected request usually returns a 403 status or a form error. Check the server log for the reason. A successful request changes the synthetic value. Confirm the change in the lab database.

The browser network tab shows whether the cookie was sent. Check the `Cookie` header on the request. With `SameSite=Lax`, a cross-site POST may omit it.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| All requests rejected | Token not rendered in form | Check hidden field |
| Token mismatch after login | Token not regenerated | Rotate on login |
| Cross-site request still works | No token check on endpoint | Add check to all state changes |
| SameSite breaks navigation | Value too strict | Use Lax where needed |
| API calls fail preflight | Custom header not allowed | Update CORS settings |
| Missing Origin header | Some clients omit it | Do not rely on it alone |

## 10. Troubleshooting

Confirm that every state-changing endpoint checks the token. A single forgotten endpoint undermines the defence. Search routes that accept POST, PUT, PATCH, or DELETE.

For token failures, inspect the rendered page. Confirm the value is present. Confirm the server reads the same field or header. Check that the session cookie and token belong to the same session.

For SameSite issues, check the cookie attributes in browser tools. Confirm `Secure` is set when needed. If a legitimate cross-site flow breaks, consider a dedicated token flow instead of weakening the cookie.

## 11. Security considerations

- Regenerate the token after login and logout.
- Use a cryptographically random token.
- Keep GET requests free of state changes.
- Apply the check to every state-changing endpoint.
- Use SameSite as a helper, not the only defence.
- Keep tokens out of logs and URLs.

## 12. Limitations

CSRF tokens require server-side state or careful cookie handling. They can break caching. SameSite support depends on browser version. A site with XSS can often bypass CSRF defences because the attacker can read the token. Fix XSS independently.

## 13. A repeatable learning workflow

1. Create a lab form that changes synthetic data.
2. Confirm an unprotected cross-site request works.
3. Add a synchronizer token.
4. Confirm the cross-site request fails.
5. Set `SameSite=Lax` and repeat.
6. Inspect cookies in browser tools.
7. Write down which layer stopped each request.

## 14. Comparison: CSRF and XSS

CSRF exploits the browser's automatic cookie sending. XSS exploits untrusted data rendered as code. CSRF tokens stop a forged request. Output encoding stops injected script. A site needs both defences. XSS can often defeat a CSRF token, so fix both.

## 15. Key terms

A token is a random value used to prove intent. A hidden field is a form input not shown to the user. A state-changing request modifies data. SameSite is a cookie attribute. Origin is the scheme, host, and port of the requester.

A preflight is an OPTIONS request before a cross-origin call. A session is server-side state for a user. A mismatch means the supplied token differs from the stored one. Use these terms in a web security report.

## 16. Study questions

Question: Why does CSRF work with cookies? Answer: The browser adds cookies automatically. The server cannot tell who caused the request.

Question: What makes a token effective? Answer: It is unpredictable and not available to the other site.

Question: Why avoid state changes in GET? Answer: A link or image tag can trigger a GET without user intent.

Question: Is SameSite enough alone? Answer: No. Use it with tokens and other checks.

Question: Can XSS bypass CSRF tokens? Answer: Often yes, because injected script can read the token. Fix XSS as well.

## 17. Summary

CSRF turns the browser's automatic cookie behaviour into an unintended action. Use a random token on every state-changing request. Add SameSite cookies and origin checks as helpers. Keep GET requests safe and rotate tokens on login. Test with two lab origins and record which layer blocked each attempt.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The CSRF Prevention topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to CSRF Prevention and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise CSRF Prevention. It keeps the exercise safe and repeatable.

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

The CSRF Prevention material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `11-Identity-and-Access-Management/`, `15-References-and-Resources/Cheat-Sheets/Cookies-Cheat-Sheet.md`.
