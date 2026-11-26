---
title: Mutation XSS Concepts
aliases:
  - mXSS
  - Mutation Cross-Site Scripting
tags:
  - web-security
  - xss
  - parser
  - html
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Mutation XSS Concepts

> [!info]+ Key idea
>
> Mutation XSS happens when a browser parser changes HTML after a sanitiser has checked it. The changed markup can become dangerous even though the original looked safe. The fix is to use a well-maintained sanitiser and to understand the parser's rules.

## 1. Fundamentals

Mutation XSS, often shortened to mXSS, is a subtle form of [[XSS-Overview]]. It involves a difference between the HTML a sanitiser sees and the HTML the browser finally renders. The browser's parser normalises markup. It moves elements, closes tags, and reinterpret attributes. A string that looks harmless before parsing can become dangerous after parsing.

The term "mutation" refers to that change. The sanitiser checks one form. The browser renders another. If the sanitiser's model of the parser is wrong, dangerous markup slips through.

### 1.1 A simple analogy

Think of a spell checker that reads a sentence and a printer that renders it. The spell checker approves a word. The printer applies a font rule that changes its shape. If the new shape forms a different word, the approval no longer applies. Mutation XSS is similar. The approval applies to the string, but the browser renders a different tree.

### 1.2 Why encoding is central

HTML allows characters to be written as references. A less-than sign can be written as `&lt;`. The sanitiser may see the reference and consider it safe text. The browser decodes it into a character. If that character then participates in parsing, the tree changes. The exact behaviour depends on where the reference appears. This is why a sanitiser must model decoding, not just tag names.

### 1.3 Why sanitisers can fail

A sanitiser is a program that removes unsafe HTML. It must model the browser's parser exactly. HTML parsing has many edge cases. Tags behave differently in different contexts. Foreign content such as SVG and MathML has its own rules. A small mismatch can be exploited.

A hand-written filter is especially likely to fail. It typically removes a list of tag names. It does not model states, insertion modes, or entity decoding. An attacker can use an unusual context to change the result. This is why specialists build sanitisers and publish updates.

Encoding adds another layer. A character reference may be decoded into a character that changes the parse tree. The sanitiser may see the reference while the browser sees the character. This is the heart of mutation XSS.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test sanitiser behaviour on any system you do not own or have written permission to assess.

### 1.4 A short history

Mutation XSS was studied by researchers who found bypasses in popular sanitisers. They showed that a string could pass a filter and then mutate into executable markup. The findings led to better sanitiser designs. The lesson is that HTML sanitization is hard and should be left to specialists.

## 2. Technical internals

### 2.1 Parsing and re-parsing

A browser parses an HTML string into a DOM. If script then serialises that DOM back into a string and inserts it with `innerHTML`, the browser parses it again. The second parse can produce a different tree. This round trip is a common source of mutation.

Some applications parse, sanitize, and re-serialize content. Each step can change the markup. A sanitiser that is safe on the first string may not be safe on the re-serialised one.

### 2.2 Context-dependent parsing

HTML parsing depends on context. The same text is parsed differently inside a table, inside SVG, and inside a normal div. A sanitiser must know the insertion context. If it assumes a div but the browser inserts into a table, the result can differ.

Foreign content is especially tricky. SVG and MathML elements have different namespace rules. A tag name that is harmless in HTML may be meaningful in SVG. A sanitiser that does not model namespaces can miss a dangerous element.

### 2.3 Request and response flow

The attacker submits markup. The application sanitizes it. The browser parses it. The parsed form differs from the checked form. Code runs.

```mermaid
flowchart TD
    A["Attacker submits markup"] --> B["Sanitiser checks string"]
    B --> C["Application stores sanitized string"]
    C --> D["Browser parses string"]
    D --> E["Parser mutates structure"]
    E --> F["Dangerous element appears"]
    B -. "Model mismatch" .-> E
```

The injection point is the mismatch between the sanitiser's model and the browser's parser.

### 2.4 Vulnerable and secure patterns

Never write a sanitiser by hand. The example below contrasts a fragile custom filter with a trusted library.

```python
# Label: deliberately fragile custom filter, lab use only.
def weak_sanitize(html):
    # Mistake: removing one tag name does not model the parser.
    return html.replace("<script>", "").replace("</script>", "")

# Label: secure approach using a maintained library is shown in JavaScript.
```

```javascript
// Label: secure sanitization with DOMPurify.
import DOMPurify from "dompurify";

function sanitizeHtml(input) {
  if (typeof input !== "string") throw new Error("invalid input");
  return DOMPurify.sanitize(input);
}

// Label: safe insertion of sanitized HTML into a container.
function renderRichText(element, input) {
  element.innerHTML = sanitizeHtml(input);
}
```

The custom filter removes one tag name. It ignores attributes, encodings, and namespaces. The library is maintained and updated when new bypasses are found. Even a library is not a perfect guarantee. Prefer avoiding raw HTML when possible.

DOMPurify works with a DOM. On the client it uses the browser's own parser, which reduces the model gap. On the server it needs a DOM implementation. The server-side result may differ from the browser's parser. Test the exact configuration you deploy.

The `sanitizeHtml` helper rejects non-string input. This prevents an attacker from passing an object that behaves unexpectedly. It also makes the expected input clear. Always validate the type before sanitization.

### 2.5 Django and Express integration

In Django, store the raw text and sanitize on output if rich text is required. Use a Python sanitiser that is maintained. In Express, use DOMPurify on the server side with a DOM implementation, or sanitize in the client with a browser DOM. Keep the sanitiser updated.

```javascript
// Label: deliberately vulnerable Express rich-text route, lab use only.
app.post("/preview-vulnerable", (req, res) => {
  res.send("<article>" + req.body.html + "</article>");
});

// Label: secure Express rich-text route using a sanitiser.
app.post("/preview-safe", (req, res) => {
  const clean = sanitizeHtml(String(req.body.html || ""));
  res.send("<article>" + clean + "</article>");
});
```

The secure route still writes HTML. The sanitiser reduces the risk. A plain-text rendering with `textContent` would be safer if the feature allows it.

## 3. Security analysis

### 3.1 Root cause

The root cause is relying on a transformation that does not match the browser's parser. Encoding and namespace rules create a gap between what is checked and what is rendered.

### 3.2 Affected component

The affected component is the rich-text rendering path. Comment editors, markdown previewers, and content management systems are typical. Applications that allow any HTML are at higher risk.

### 3.3 Prerequisites

The attacker must submit markup that passes the sanitiser and mutates during parsing. The application must render it as HTML. The exact details depend on the browser and the sanitiser version.

### 3.4 Impact

The impact is the same as other XSS families. Script runs in the victim's session. Because mutation bypasses a control that the team trusted, it can be surprising and long-lived.

A second impact is false assurance. A team may believe rich text is safe because a sanitiser is present. They may skip other controls. A bypass then causes more damage than expected. Document that sanitization is a mitigation with a maintenance burden, not a permanent guarantee.

### 3.5 Detection

Detection requires browser-based testing. Compare the sanitized string with the final DOM. A difference that creates a script-capable element is a finding. Keep sanitiser versions patched because researchers publish bypasses.

## 4. Prevention and mitigation

### 4.1 Primary control

Avoid rendering user HTML. Use plain text with encoding whenever the feature allows it. When rich text is required, use a maintained sanitiser and keep it updated.

### 4.2 Safe rendering

Insert sanitized HTML into a fixed container. Do not re-parse a serialised DOM. Do not move sanitized strings between contexts. Re-sanitize if the context changes.

### 4.3 Secondary controls

- Use a Content Security Policy.
- Enable Trusted Types.
- Keep frameworks and sanitisers patched.
- Limit which tags and attributes are allowed.

### 4.4 Common mistakes

A common mistake is to strip tag names. Another is to allow SVG or MathML without a parser model for them. A third is to sanitize once and reuse the string in different contexts. A fourth is to assume a browser's behaviour is stable across versions. A fifth is to use a sanitiser on the server and render in the browser without testing that combination. The two environments may have different parsers. Test the real deployment path.

## 5. Practical implementation in the lab

### 5.1 Environment

Use a local Express app with DOMPurify. Serve it on `127.0.0.1`. Use harmless markup markers only. Record the library and browser versions.

```bash
npm install dompurify
```

This command installs the sanitiser in the lab project. Run it in a local directory. Record the installed version.

### 5.2 Observing sanitization

In your own lab, submit a harmless markup string to both routes. Inspect the response. The vulnerable route includes the raw markup. The secure route includes only allowed elements. Record both.

### 5.3 Comparing the DOM

Open the page in developer tools. Compare the sanitized source with the final DOM. Look for elements that appeared after parsing. If none appear, the sanitiser handled the case. Use only dummy markers.

### 5.4 Verification checklist

1. Confirm a maintained sanitiser is used.
2. Confirm no hand-written tag filter exists.
3. Confirm sanitized HTML is inserted into a fixed container.
4. Confirm a CSP is present.
5. Confirm the sanitiser is patched.

### 5.5 Recording evidence

Record the sanitiser version, the browser version, and the allowlist configuration. List each markup marker and the resulting DOM. State that output is illustrative if you did not capture it. A precise record supports a later decision about the allowlist.

### 5.6 Troubleshooting the lab

- If DOMPurify is unavailable on the server, use a client-side sanitizer with a browser DOM.
- If output is empty, check the allowed tag configuration.
- If markup still appears, confirm you are using the secure route.

## 6. Advanced topics

### 6.1 Sanitiser configuration

A sanitiser can be configured with an allowlist of tags and attributes. A smaller allowlist reduces risk. Disable foreign content if the feature does not need SVG or MathML. Avoid allowing style attributes because CSS can carry risk. Keep the configuration in one place.

### 6.2 Parser differences across browsers

Browsers implement the HTML standard but may differ in edge cases. A string that is safe in one browser can mutate in another. Test in the browsers your users actually use. Prefer a sanitiser that follows the standard closely.

### 6.3 Relationship to other XSS families

Mutation XSS is a sanitiser bypass that produces XSS. It can be reflected or stored depending on how the markup reaches the page. See [[Reflected-XSS]] and [[Stored-XSS]]. Safe output practices still apply.

### 6.4 Secure development practices

Avoid rich text when possible. If required, choose a sanitiser with an active maintenance record. Add regression tests from published bypasses. Subscribe to security advisories for the library. Review the allowlist on every upgrade.

### 6.5 Defense in depth summary

Avoiding raw HTML is the strongest control. A maintained sanitiser is the next best. CSP and Trusted Types limit impact. Only a correct rendering model removes the root cause.

Mutation XSS is part of the XSS family in the OWASP Top 10 2025. See [[XSS-Overview]] for the family view. Sanitization and Trusted Types are covered in [[Trusted-Types-and-Sanitization]]. Parser differences are also discussed in [[Parser-Differential-Behavior]].

### 6.6 HTML parser behaviour in detail

The HTML parser is a state machine. It reads characters and switches between states such as data, tag open, attribute name, and attribute value. The meaning of a character depends on the current state. A less-than sign in data starts a tag. The same sign inside a quoted attribute is ordinary text.

The parser also has insertion modes. Inside a table, some tags are moved or ignored. Inside SVG, tag names are case-adjusted and namespaces differ. A sanitiser that treats the string as a flat sequence of tags will mis-model these rules.

Entity decoding happens during tokenisation. A character reference becomes a character before the tree is built. A value such as an encoded quote can become a real quote. If the sanitiser checks the encoded form but the browser uses the decoded form, a gap appears.

### 6.7 Foreign content and namespaces

SVG and MathML are integrated into HTML. Elements in those namespaces follow different rules. A tag that is inert in HTML may have meaning in SVG. Attribute names can be adjusted between namespaces. A sanitiser must decide whether to allow foreign content at all.

The safest configuration disallows SVG and MathML unless the application needs them. Many rich-text features do not. Removing an entire class of parsing complexity reduces risk. If foreign content is required, choose a sanitiser that explicitly supports it and test with browser-based regression cases.

### 6.8 Sanitiser maintenance

A sanitiser is only as good as its maintenance. Researchers publish bypasses. A maintained library releases fixes. An unmaintained library accumulates known gaps. Check the last release date and the issue tracker before adopting one.

Upgrades matter. A version that was safe last year may have a published bypass today. Include the sanitiser in the dependency scanning process. Subscribe to its advisories. Add published bypass cases to your test suite.

### 6.9 Detection engineering

Compare the sanitized string with the browser DOM. A mismatch is normal because serialisation changes formatting. A mismatch that introduces an executable element is a finding. Log the input shape and the sanitiser version in test reports.

Use a Content Security Policy in report-only mode during testing. A violation report that follows a sanitized input can reveal a bypass. Combine this with browser-based tests in continuous integration.

### 6.10 Testing matrix

Use a small matrix when testing your own rich-text path.

| Input class | Expected secure result |
|---|---|
| Plain text | Preserved as text |
| Allowed tag | Rendered safely |
| Disallowed tag | Removed or escaped |
| Encoded character | Handled consistently |
| Foreign content | Removed or safely handled |
| Attribute with event handler | Removed |

Record both the sanitized string and the final DOM. A secure result never produces an executable element.

### 6.11 Remediation workflow

If a bypass is found, stop rendering raw HTML if possible. Otherwise update the sanitiser immediately. Add the bypass case to the regression suite. Reduce the allowlist. Disable foreign content. Deploy a CSP. Review other rich-text paths for the same configuration.

## 7. Summary

Mutation XSS exploits a gap between a sanitiser and a browser parser. Markup can change after it is checked. Avoid user HTML when possible. Use a maintained sanitiser and a CSP when rich text is required. Test only in a local lab.

> [!important]+ Key takeaway
>
> Never write an HTML filter by hand. Use a maintained sanitiser and keep it updated.

## 8. Operational Notes

### 8.1 Sanitiser lifecycle

Track the sanitiser version as a dependency. Subscribe to its advisories. Add published bypass cases to the regression suite. Upgrade promptly when a fix is released. An unmaintained sanitiser is a liability.

### 8.2 Allowlist review

Review the allowlist on every upgrade. Remove tags and attributes the feature does not need. Disable foreign content by default. A smaller allowlist reduces the parsing rules an attacker can abuse.

### 8.3 Lab evidence

Record the sanitiser version, the browser version, and the allowlist. Note the sanitized string and the final DOM. State that output is illustrative if you did not capture it.

## 9. Review and Response

### 9.1 When to allow HTML

Ask whether the feature truly needs user markup. A text area with formatting buttons may be enough. Markdown with a renderer that escapes by default is safer. Raw HTML should be a last resort. Each step up in richness adds parsing complexity and risk.

### 9.2 Sanitiser evaluation

Check the maintenance record. Look at recent releases and open issues. Check whether the project publishes bypass fixes. Confirm it supports the exact features you need. Test it in the same browser and configuration you deploy. A sanitiser that is safe in one setup may differ in another.

### 9.3 Response sequence

If a bypass is reported, remove raw HTML first if possible. Otherwise upgrade the sanitiser immediately. Add the published case to the regression suite. Reduce the allowlist. Disable foreign content. Deploy a Content Security Policy. Review other rich-text paths with the same configuration.

### 9.4 Residual risk

Parser behaviour changes across browser versions. A string that is safe today may mutate in a future release. Continuous testing is the answer. Run browser tests on the versions you support. Subscribe to both sanitiser and browser security advisories.

## 9. Deployment Checklist

1. Confirm the application does not accept raw HTML unless the feature requires it.
2. Confirm a maintained sanitiser handles any rich text that is accepted.
3. Confirm the sanitiser version is tracked as a security dependency.
4. Confirm the allowlist contains only the tags the feature needs.
5. Confirm foreign content such as SVG and MathML is disabled by default.
6. Confirm style attributes are not allowed unless required.
7. Confirm no hand-written tag filter exists anywhere in the codebase.
8. Confirm the sanitiser runs at output, not only at input.
9. Confirm sanitized content is not modified after sanitization.
10. Confirm the same parser is used for testing and rendering where possible.
11. Confirm browser tests compare the sanitized string with the final DOM.
12. Confirm published bypass cases are added to the regression suite.
13. Confirm a Content Security Policy is present as a secondary layer.
14. Confirm Trusted Types are enabled where the browser supports them.
15. Confirm the lab records the sanitiser version and browser version.
16. Confirm advisories for the sanitiser are monitored.
17. Confirm an upgrade plan exists if the library stops being maintained.
18. Confirm any exception in the allowlist has a documented reason.

## References

- [PortSwigger Mutation XSS](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet) — PortSwigger. Version: current. Accessed 2026-11-26.
- [DOMPurify documentation](https://github.com/cure53/DOMPurify) — Cure53. Version: current. Accessed 2026-11-26.
- [WHATWG HTML Standard: parsing](https://html.spec.whatwg.org/multipage/parsing.html) — WHATWG. Version: current. Accessed 2026-11-26.
- [OWASP HTML Sanitization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML_Sanitization_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [MDN: Sanitization](https://developer.mozilla.org/en-US/docs/Glossary/Sanitization) — Mozilla. Version: current. Accessed 2026-11-26.
