---
title: XSS Prevention Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, xss, secure-coding, owasp, web-security]
url: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
related_modules: ["07-Web-Security", "08-Penetration-Testing"]
---

# XSS Prevention Cheat Sheet

> [!info]+ Key idea
>
> Cross-site scripting happens when untrusted data becomes executable code in a page. Prevent it with context-aware output encoding and safe DOM APIs. The encoding depends on where the data is placed.

## 1. Topic and purpose

A browser mixes code and data in one document. If user input is written into HTML without encoding, the browser may treat it as markup or script. This is cross-site scripting, shortened to XSS. It can steal cookies, change page content, or act as the user.

There are three common forms. Stored XSS saves the payload on the server. Reflected XSS returns the payload in the response. DOM-based XSS happens entirely in browser script. All three share the same root cause: untrusted data reaches an active context.

The main defence is output encoding that matches the context. Input validation helps but is not enough. This cheat sheet explains the contexts and shows safe patterns.

## 2. Background

Early web applications often echoed input directly into HTML. Attackers learned to insert script tags. Frameworks began to encode output by default. Modern template engines are safer, but unsafe APIs remain.innerHTML and similar sinks still appear often.

CSP is a useful second layer. It limits what injected script can do. It does not remove the injection. See the CSP cheat sheet.

> [!important]+ Rule
>
> Encode at the point of output, not only at input. Use the rule for the exact context where the value appears.

## 3. Prerequisites

- A lab web application you control.
- Basic HTML, JavaScript, and DOM knowledge. See `07-Web-Security/`.
- Browser developer tools.
- A synthetic payload for testing, such as a harmless text marker.

## 4. Output contexts

| Context | Example location | Safe action |
|---|---|---|
| HTML body | `<div>DATA</div>` | Encode HTML entities |
| HTML attribute | `<input value="DATA">` | Encode attribute characters |
| JavaScript string | `var x = "DATA";` | Encode for JavaScript and keep quoted |
| CSS value | `color: DATA` | Avoid or use strict allow-list |
| URL parameter | `<a href="/?q=DATA">` | Percent-encode |
| DOM sink | `element.innerHTML = DATA` | Use `textContent` instead |

## 5. Syntax and safe patterns

```javascript
// UNSAFE: writes input as HTML.
document.getElementById('out').innerHTML = userInput;

// SAFE: writes input as text.
document.getElementById('out').textContent = userInput;

// UNSAFE: builds markup with a string.
const html = '<div>' + userInput + '</div>';

// SAFE: create an element and set its text.
const div = document.createElement('div');
div.textContent = userInput;
document.body.appendChild(div);
```

```python
# SAFE: template engines such as Jinja encode by default.
# Only mark a value safe when it comes from a trusted source.
from markupsafe import escape
safe_value = escape(user_input)
```

```text
HTML body encoding examples:
< becomes &lt;
> becomes &gt;
& becomes &amp;
" becomes &quot;
' becomes &#x27;
```

## 6. Parameters and encoding explained

HTML body encoding converts special characters into entities. The browser shows the characters as text. Attribute encoding also handles quotes. Always quote attribute values. Unquoted attributes are unsafe.

JavaScript encoding converts characters into escape sequences. The value must stay inside a quoted string. Never place untrusted data into raw script code. Better still, pass data with a JSON script block that is escaped correctly or through a data attribute.

URL encoding percent-encodes characters. It does not make a scheme safe. Reject untrusted values that start with `javascript:` or `data:` for links.

DOM sinks are functions that interpret strings as code or markup. Common sinks include `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `eval`, and `setAttribute` for event handlers. Use safe alternatives such as `textContent` and `createElement`.

## 7. Practical examples in an authorized lab

### Example A: demonstrate stored XSS safely

1. Create a lab comment form.
2. Submit a harmless marker such as `LAB_MARKER` inside a script-like string.
3. Display comments with plain text rendering.
4. Confirm the marker appears as text.
5. Change the display to unsafe HTML rendering and observe the difference.

Use only a marker you control. Do not store real payloads.

### Example B: fix a reflected parameter

1. Create a lab page that echoes a query parameter.
2. Render it through the template engine with automatic encoding.
3. Submit a synthetic angle-bracket input.
4. View the page source and confirm entities are encoded.

### Example C: remove a DOM sink

1. Find a line using `innerHTML` in a lab script.
2. Replace it with `textContent`.
3. Submit the same synthetic input.
4. Confirm it appears as text.

## 8. Output format and interpretation

In page source, encoded input appears as entities. In the rendered page it appears as ordinary text. If a tag appears in the source, encoding failed.

Browser developer tools show the DOM after script runs. A value may be encoded in source but decoded by a script. Check the live DOM as well as the source.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Payload executes in body | Missing HTML encoding | Encode output |
| Payload executes in attribute | Unquoted attribute | Quote and encode |
| Script context fails | Wrong encoding type | Use JavaScript encoding |
| Link runs script | Untrusted scheme | Allow only http and https |
| Sanitiser bypass | Complex markup | Use a maintained library |
| DOM sink still active | Another code path | Search all sinks |

## 10. Troubleshooting

Find where the value enters the page. Use the browser inspector to locate the exact node. Identify the context. Then apply the matching encoding. If a framework encodes automatically, check whether a template marks the value as safe.

For DOM issues, search the script for sinks. Replace markup strings with DOM APIs. Check event handler attributes. Use addEventListener instead of inline handlers.

## 11. Security considerations

- Use a maintained template engine with default encoding.
- Avoid `innerHTML` with untrusted data.
- Add a CSP as a second layer.
- Set HttpOnly on session cookies so script cannot read them.
- Use Trusted Types where the browser supports them.
- Validate URLs against an allow-list of schemes.
- Keep sanitiser libraries updated.

## 12. Limitations

Encoding must match context. A single generic function cannot cover every case. Complex markup needs a sanitiser. Sanitisers can have bugs. Browser behaviour changes. Regular review is required. Encoding does not fix authorization or business logic flaws.

## 13. A repeatable learning workflow

1. Create a lab page with one input field.
2. Submit a harmless synthetic marker.
3. View source and confirm encoding.
4. Repeat in an attribute context.
5. Repeat in a script context.
6. Replace an `innerHTML` sink with `textContent`.
7. Add a simple CSP and observe the effect.
8. Write the safe code pattern in your notes.

## 14. Comparison: validation and encoding

Input validation asks whether data is acceptable. Output encoding makes data safe for a specific destination. Both are useful. Validation cannot know every future context. Encoding is applied where the context is known. Use validation for structure and encoding for display.

## 15. Key terms

A context is the place where data appears. Encoding converts characters into a safe representation. A sink is a function that treats input as code. A payload is crafted input used in a test. DOM means the document object model of a page.

A template engine builds HTML from templates. Sanitisation removes unsafe markup. Trusted Types is a browser feature that restricts DOM sinks. Use these terms in a code review note.

## 16. Study questions

Question: Why encode at output? Answer: The required encoding depends on where the data appears. Input time cannot know that.

Question: Which DOM API is safer than `innerHTML`? Answer: `textContent` treats the value as text.

Question: Does CSP fix XSS? Answer: No. It limits the effect. The injection must still be fixed.

Question: Why quote HTML attributes? Answer: An unquoted value can break out of the attribute with a space or symbol.

Question: What scheme should untrusted links allow? Answer: Usually only http and https. Reject javascript and data schemes.

## 17. Summary

Prevent XSS by encoding untrusted data for its exact context and by avoiding dangerous DOM sinks. Use a framework that encodes by default. Add CSP and HttpOnly cookies as extra layers. Test in a lab with harmless markers. Understand where the data lands before you choose the defence.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The XSS Prevention topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to XSS Prevention and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise XSS Prevention. It keeps the exercise safe and repeatable.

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

The XSS Prevention material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `15-References-and-Resources/Cheat-Sheets/CSP-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/JavaScript-Cheat-Sheet.md`.
