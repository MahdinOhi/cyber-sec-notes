---
title: CSP Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, csp, content-security-policy, web-security, headers]
url: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
related_modules: ["07-Web-Security", "15-References-and-Resources"]
---

# CSP Cheat Sheet

> [!info]+ Key idea
>
> Content Security Policy is a response header that limits which resources a page may load and execute. A well-built policy reduces cross-site scripting impact. Start with report-only mode before you enforce it.

## 1. Topic and purpose

A browser normally loads any script, image, or style that a page references. Cross-site scripting, shortened to XSS, injects a script into a page. Content Security Policy, shortened to CSP, limits what the browser will run. It is a second line of defence.

A CSP is a list of directives. Each directive controls a resource type. The `script-src` directive controls scripts. The `img-src` directive controls images. The `default-src` directive is a fallback. The browser blocks anything not allowed by the policy.

CSP does not fix the bug that allowed script injection. It reduces what the injected code can do. Fixing the injection is still the primary task. See the XSS Prevention cheat sheet.

## 2. Background

CSP began as an effort to reduce cross-site scripting. The first version had basic source lists. Level 2 added more directives and reporting. Level 3 added nonces, hashes, and `strict-dynamic`. Browser support varies by version. Check current documentation before you use a new feature.

A policy can be delivered in a response header or a meta element. The header is preferred. A meta element cannot cover all directives.

> [!note]+ Defence in depth
>
> CSP is one layer. Use output encoding, safe frameworks, and HttpOnly cookies as other layers.

## 3. Prerequisites

- A lab web application you control.
- Browser developer tools.
- `curl` for header inspection.
- Basic HTML and JavaScript knowledge. See `07-Web-Security/`.

## 4. Directive summary

| Directive | Controls |
|---|---|
| `default-src` | Fallback for many resource types |
| `script-src` | JavaScript sources |
| `style-src` | CSS sources |
| `img-src` | Image sources |
| `font-src` | Font sources |
| `connect-src` | Fetch, WebSocket, and similar connections |
| `frame-src` | Nested frames |
| `frame-ancestors` | Who may frame this page |
| `object-src` | Plugins such as Flash |
| `base-uri` | Allowed base tag values |
| `form-action` | Allowed form submission targets |
| `report-uri` | Legacy reporting endpoint |
| `report-to` | Newer reporting endpoint |
| `upgrade-insecure-requests` | Upgrade HTTP subresources |

## 5. Syntax and source values

```text
Header syntax:
Content-Security-Policy: DIRECTIVE SOURCE; DIRECTIVE SOURCE

Strict example for a lab page:
Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'
```

```bash
# Inspect the policy on a lab page.
curl -I https://lab-app.local/

# Test a report-only policy header.
curl -I -H "X-Lab-Mode: report" https://lab-app.local/
```

Source values include `'self'`, `'none'`, a host with a scheme, a nonce, a hash, and `https:`. A nonce is a random value generated per response. A hash is a digest of an exact script. `'unsafe-inline'` allows inline scripts. `'unsafe-eval'` allows runtime code generation. Avoid both where possible.

## 6. Parameters explained

`default-src` applies when a resource type has no directive. A strict policy often starts with `default-src 'none'` and then adds what the page needs. `script-src 'self'` allows scripts from the same origin. It does not allow inline scripts unless a nonce or hash is present.

`frame-ancestors 'none'` stops any site from framing the page. It replaces `X-Frame-Options` in modern browsers. `base-uri 'none'` stops a page from changing its base address. `form-action 'self'` limits where forms may submit.

`report-uri` and `report-to` tell the browser where to send violation reports. Reports arrive as JSON. Use them to learn what your policy blocks. A report-only header has a different name and does not enforce.

## 7. Practical examples in an authorized lab

### Example A: deploy a report-only policy

```text
Content-Security-Policy-Report-Only: default-src 'self'; report-uri /lab-csp-report
```

Set this header on your lab server. Load the page. Open developer tools. Read the console messages. Violations are reported but not blocked.

### Example B: add a nonce

1. Generate a random nonce per response in the lab server.
2. Add it to the policy: `script-src 'nonce-RANDOM'`.
3. Add the same value to the script tag as an attribute.
4. Confirm the script runs.
5. Change the nonce and confirm the old script stops.

### Example C: enforce the policy

1. Fix all reported violations.
2. Replace the report-only header with the enforcing header.
3. Reload the page and confirm it works.
4. Inject a synthetic script tag through a lab form.
5. Confirm the browser blocks it.

## 8. Output format and interpretation

The browser console lists blocked resources and the directive responsible. Each message names the source and the policy line. Read these messages when a page breaks.

A report is a JSON object. It contains a document URI, a blocked URI, the violated directive, and the effective policy. Store reports from your lab only. They may contain URLs with tokens.

```json
{
  "csp-report": {
    "document-uri": "https://lab-app.local/",
    "violated-directive": "script-src 'self'",
    "blocked-uri": "inline"
  }
}
```

This is an illustrative synthetic report. Real report structures vary by browser and specification version.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Page loses all styling | Missing `style-src` | Add the correct source |
| Inline script blocked | No nonce or hash | Add one or move script to a file |
| `eval` fails | `'unsafe-eval'` absent | Refactor code to avoid eval |
| Third-party widget breaks | Host not allowed | Add the specific host |
| Policy ignored | Sent from a meta tag with limits | Use the response header |
| Report endpoint never receives data | Wrong `report-uri` | Check the lab route |

## 10. Troubleshooting

Start in report-only mode. Collect violations before enforcing. Then fix the page or update the policy. Add one directive at a time. A strict `default-src 'none'` is a good starting point because it makes every needed source explicit.

If a script still runs, check the nonce. A nonce must be unique per response and must match exactly. A static nonce is not useful. If a script is blocked, read the console line naming the directive.

## 11. Security considerations

- Avoid `'unsafe-inline'` and `'unsafe-eval'`.
- Use nonces or hashes for required inline code.
- Set `frame-ancestors` to stop clickjacking.
- Set `base-uri` and `form-action` to limit injection impact.
- Do not allow a wildcard source for scripts.
- Review reports for attempts to bypass the policy.

## 12. Limitations

CSP does not stop all XSS. A allowed script source can still be abused. Older browsers may not support every directive. Policies can be bypassed when a page includes JSONP endpoints from an allowed source. CSP is strongest when the application also encodes output correctly.

## 13. A repeatable learning workflow

1. Deploy a report-only policy on a lab page.
2. Load the page and read the console.
3. Add one directive at a time.
4. Move an inline script to an external file.
5. Add a nonce for one required inline script.
6. Enforce the policy.
7. Inject a synthetic payload in the lab and confirm blocking.
8. Save the final policy with comments.

## 14. Comparison: CSP and CORS

CSP controls resources that your page may load. CORS controls which origins may read your server's responses. CSP is set by the page you visit. CORS is set by the server that owns the data. A CSP violation blocks loading. A CORS violation blocks reading.

## 15. Key terms

A directive is one rule in a policy. A source value describes allowed locations. A nonce is a number used once. A hash is a fixed-length digest. Enforcement means the browser blocks violations. Report-only means violations are logged but not blocked.

An inline script is code written directly in HTML. A sidecar script is a separate file. Clickjacking is an attack that frames a page to trick a user. Use these terms in a web security report.

## 16. Study questions

Question: Does CSP replace input validation? Answer: No. It limits what injected code can do. The injection bug must still be fixed.

Question: What does `default-src 'none'` do? Answer: It denies all resource types that have no explicit directive.

Question: Why use a fresh nonce per response? Answer: A predictable nonce can be copied by an attacker into injected code.

Question: What is the value of report-only mode? Answer: It shows what a policy would block before you enforce it.

Question: Which directive limits framing? Answer: `frame-ancestors`.

## 17. Summary

CSP is a response header that limits page resources. Build a policy in report-only mode, fix violations, and then enforce. Prefer source lists, nonces, and hashes over unsafe keywords. Combine CSP with secure coding. Keep all tests inside a lab application you control.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The CSP topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to CSP and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise CSP. It keeps the exercise safe and repeatable.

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

The CSP material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [MDN Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) — MDN contributors. Accessed 2026-11-27.
- [CSP Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `15-References-and-Resources/Cheat-Sheets/XSS-Prevention-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/CORS-Cheat-Sheet.md`.
