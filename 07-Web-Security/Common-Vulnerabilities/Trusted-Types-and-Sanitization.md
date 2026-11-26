---
title: Trusted Types and Sanitization
aliases:
  - Trusted Types
  - HTML Sanitization
tags:
  - web-security
  - xss
  - browser
  - defense
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Trusted Types and Sanitization

> [!info]+ Key idea
>
> Trusted Types make the browser reject strings at dangerous DOM sinks unless a policy has converted them into a trusted object. Sanitization removes unsafe markup when rich text is required. Both reduce XSS risk, but safe output encoding remains the primary control.

## 1. Fundamentals

Trusted Types is a browser mechanism that changes how DOM sinks accept data. With Trusted Types enabled, a sink such as `innerHTML` rejects a plain string. It accepts only a special object created by an approved policy. The application must transform the string before using it.

This is a type check, not a content check. The browser asks what kind of object was passed. It does not inspect the markup for danger. The policy owns that decision. A careful policy sanitizes. A careless policy approves everything.

The goal is to make dangerous code paths visible. A direct assignment of a request value to `innerHTML` throws an error. A reviewer sees the policy that creates the trusted value. This turns a silent flaw into a detectable one.

Sanitization is a different control. A sanitiser takes HTML and removes dangerous tags, attributes, and values. It is needed only when an application must render rich text. See [[Mutation-XSS-Concepts]] for why sanitization is hard.

### 1.1 Comparison of the two controls

| Property | Trusted Types | Sanitization |
|---|---|---|
| What it changes | The type at the sink | The content of the value |
| Enforced by | Browser | Library code |
| Best use | Blocking raw strings | Rendering rich text |
| Failure mode | Rejected string | Bypass in the sanitiser |

Use them together. A policy can call a sanitiser before wrapping the result.

### 1.2 Two different controls

Trusted Types controls the type of a value at the sink. Sanitization changes the content of a value. A policy can create a trusted value by sanitizing it. The two work together.

Trusted Types does not make a string safe by itself. It forces the developer to declare how the string became trusted. A bad policy can still allow hostile content. The policy must be written carefully.

### 1.3 A short history

Trusted Types was developed by browser vendors and standardised through the W3C. It was designed to eliminate DOM XSS at scale. Large applications adopted it because it surfaces sinks automatically. Sanitisers such as DOMPurify have a longer history and are widely used for rich text.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test these mechanisms on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 The policy model

An application defines a Trusted Types policy with `trustedTypes.createPolicy`. The policy has rules. A common rule is `createHTML`. It accepts a string and returns a `TrustedHTML` object. The sink accepts that object.

A policy can sanitize the string before wrapping it. It can also reject the string. The policy is the only place where a string becomes trusted. This centralisation is the benefit.

### 2.2 Enforcing the policy

A CSP directive named `require-trusted-types-for` enables enforcement. The value `script` covers sinks that create script or markup. A violation is blocked and can be reported. A second directive, `trusted-types`, lists the allowed policy names.

Start in report-only mode. Collect violations. Add policies for legitimate uses. Then enforce.

The directive `require-trusted-types-for 'script'` covers the sinks that can create script or markup. The name refers to the type of sink, not to the script file. A page that uses no script still benefits because markup sinks are covered.

The second directive `trusted-types` takes a list of names. Use a name that describes the application. Avoid names such as `default` that invite reuse. A malicious script cannot create a policy whose name is not on the list. This is an important part of the defence.

### 2.3 Sanitizer behaviour details

A sanitiser parses HTML into a DOM. It walks the tree and removes disallowed elements and attributes. It serialises the remaining tree back to a string. DOMPurify uses the browser parser on the client. This reduces the gap between the sanitiser and the renderer. See [[Mutation-XSS-Concepts]].

A sanitiser is not an encoder. It produces HTML that is safe to insert. It does not produce text. Use encoding when the destination is a text node. Use sanitization only when the destination is a markup sink and the feature needs markup. Choosing the wrong tool creates gaps.

### 2.4 Request and response flow

The attacker sends markup. Script passes it to a policy. The policy rejects or sanitizes it. The sink receives a trusted object.

```mermaid
flowchart TD
    A["Untrusted string"] --> B["Trusted Types policy"]
    B --> C{"Policy decision"}
    C -- "Reject" --> D["Error and report"]
    C -- "Sanitize" --> E["TrustedHTML object"]
    E --> F["DOM sink accepts it"]
    F --> G["Safe markup rendered"]
```

The policy is the control point. A direct string cannot bypass it.

### 2.5 Vulnerable and secure code

```javascript
// Label: deliberately vulnerable DOM write, lab use only.
const value = new URLSearchParams(location.search).get("html");
document.getElementById("out").innerHTML = value;

// Label: secure DOM write with Trusted Types and a sanitizer.
import DOMPurify from "dompurify";

const policy = trustedTypes.createPolicy("lab-policy", {
  createHTML: (input) => DOMPurify.sanitize(String(input)),
});

const input = new URLSearchParams(location.search).get("html") || "";
const trusted = policy.createHTML(input);
document.getElementById("out").innerHTML = trusted;
```

The vulnerable version passes a raw string. With Trusted Types enabled, it throws. The secure version sends the string through a policy that sanitizes it. The sink receives a `TrustedHTML` object.

The policy name `lab-policy` must appear in the CSP allowlist. If it does not, the browser rejects the call. This is a useful guard. It prevents an attacker who can run script from creating a permissive policy. Keep the allowlist short.

The `createHTML` rule receives the string before any parsing. DOMPurify parses and cleans it. The result is wrapped in a trusted object. The sink then accepts it. Every step is explicit.

```http
Content-Security-Policy: require-trusted-types-for 'script'; trusted-types lab-policy
```

This header enables enforcement. It allows only the named policy. Replace `lab-policy` with your own name.

### 2.6 Django and Express integration

A server application cannot create a browser Trusted Type. It can send the CSP header and render markup safely. Django templates escape by default. Express templates do the same. A server-side sanitiser can clean rich text before storage or output. Use a maintained library. See [[Stored-XSS]].

```python
# Label: secure Django view sending the CSP header.
def csp_view(request):
    from django.http import HttpResponse
    response = HttpResponse("<h1>Lab</h1>")
    response["Content-Security-Policy"] = (
        "require-trusted-types-for 'script'; trusted-types lab-policy"
    )
    return response
```

The header applies to the page. Client code must create the named policy before using sinks.

## 3. Security analysis

### 3.1 Root cause addressed

Trusted Types addresses the ability of a raw string to reach an interpreting sink. Sanitization addresses content that must be markup. Neither replaces output encoding for plain text.

### 3.2 Affected component

The affected component is client-side code. Trusted Types is enforced by the browser. Sanitizers run in the client or on the server.

### 3.3 Prerequisites

The browser must support Trusted Types. The CSP directive must be present. A policy must exist for legitimate uses. Fallback code is needed for older browsers.

### 3.4 Impact of correct use

A raw string assigned to a sink fails. This catches new flaws during development. A policy that sanitizes rich text reduces risk. Violation reports give visibility into sink usage.

### 3.5 Limitations

A policy that returns unsanitized input defeats the mechanism. A policy name that is too broad allows many policies. A browser without support ignores the directive. Sanitizers can have bypasses. Keep them updated.

Another limit is that Trusted Types does not cover every possible sink. It covers a defined set of browser APIs. A framework may have its own rendering path. Check whether that path is covered. It is still worth using because it catches the common cases.

## 4. Implementation guidelines

### 4.1 Policy design

Keep one policy per application. Give it a specific name. Use a sanitiser inside `createHTML`. Do not allow a policy that simply wraps the string. Reject values that do not meet expectations.

### 4.2 Deployment

Start with report-only mode. Fix violations. Add the policy name to the allowlist. Enforce. Keep reporting enabled. Add tests that pass marker strings to client code.

### 4.3 Common mistakes

A common mistake is an `allow-all` policy. Another is to create many policies with vague names. A third is to forget a fallback for browsers without support. A fourth is to use an unmaintained sanitiser.

A fifth mistake is to sanitize and then modify the result. A change after sanitization can reintroduce danger. A sixth is to trust a value from another frame. A seventh is to assume a policy protects server-rendered HTML. Server output needs its own encoding.

## 5. Practical implementation in the lab

### 5.1 Environment

Serve a static page on `127.0.0.1` with the CSP header. Include DOMPurify from a local copy. Open the page in a browser that supports Trusted Types. Use dummy markup.

```bash
npm install dompurify
```

This command installs the sanitiser in the lab project. Run it locally. Record the version.

### 5.2 Testing enforcement

In your own lab, assign a raw string to `innerHTML`. Confirm the browser throws a violation. Then use the policy. Confirm the assignment succeeds and the markup is cleaned. Record both results.

### 5.3 Verification checklist

1. Confirm the CSP directive is present.
2. Confirm the policy name is allowlisted.
3. Confirm raw strings are rejected.
4. Confirm the policy sanitizes input.
5. Confirm a fallback exists.

### 5.4 Recording evidence

Record the browser version and the exact CSP header. Note whether raw strings were rejected. Note the sanitized output for the marker. State that output is illustrative if you did not capture it. A precise record supports later deployment.

### 5.5 Troubleshooting the lab

- If the directive is ignored, check browser support.
- If the policy is missing, check the CSP name.
- If markup is not cleaned, check the sanitiser configuration.

## 6. Advanced topics

### 6.1 Policy names and HTML tags

A policy can also control `createScriptURL` and `createScript`. These cover script loading and execution. Use them to restrict dynamic script creation. Keep the allowlist of policy names small.

### 6.2 Fallback for older browsers

Browsers without Trusted Types ignore the directive. The application must still be safe. Use text APIs and sanitizers regardless. Trusted Types is an extra layer.

A fallback can check whether `trustedTypes` exists. If it does not, the code can use `textContent` or a sanitiser directly. The fallback must not create a raw sink path. Test both branches. A policy that works only in one browser gives false assurance.

### 6.3 Relationship to other notes

Trusted Types complements CSP in [[XSS-Defense-with-CSP]]. It blocks sinks catalogued in [[DOM-Sinks]]. Sanitization relates to [[Mutation-XSS-Concepts]]. The XSS family is in [[XSS-Overview]].

### 6.4 Secure development practices

Enable Trusted Types in report-only mode. Fix violations. Write tests with markers. Keep the sanitiser patched. Review policy changes carefully.

### 6.5 Enterprise adoption

Large applications adopt Trusted Types gradually. Start with a report-only directive. Measure the number of violations. Group them by application module. Fix the modules with the most violations first. Add a policy for each legitimate rich-text feature. Keep the policy list small.

Integrate the check into continuous integration. A browser test can assert that enforcement is active. A static check can assert that sinks are not used with raw strings. Track violations as a metric. A falling count shows progress.

### 6.6 Defense in depth summary

Output encoding is primary. Sanitization handles rich text. Trusted Types enforces sink discipline. CSP limits execution. Only encoding removes the root cause.

Trusted Types are part of the browser security family in the OWASP Top 10 2025 context. See [[XSS-Overview]] for the XSS family and [[XSS-Defense-with-CSP]] for policy deployment. Sink details are in [[DOM-Sinks]].

### 6.7 The policy rules in detail

`createHTML` produces a `TrustedHTML` object. Sinks such as `innerHTML` and `document.write` accept it. A policy should sanitize inside this rule. A policy that returns the input unchanged is an anti-pattern. It satisfies the type system but provides no security benefit.

`createScript` produces a `TrustedScript` object. Sinks that execute script accept it. Most applications do not need this rule. Avoid it unless a feature genuinely requires dynamic script. `createScriptURL` produces a `TrustedScriptURL` object. It controls the `src` attribute of script elements. Use it to restrict script URLs to a known set.

A policy can be created with a name. The CSP `trusted-types` directive lists the allowed names. Any policy name not in the list is blocked. This limits what code can create trusted values.

### 6.8 Sanitizer configuration in detail

A sanitiser uses an allowlist. It removes elements not on the list. It removes attributes not on the list. It removes values that look like script schemes. A smaller allowlist is safer.

Disable foreign content when it is not needed. SVG and MathML have different parsing rules. Allowing them increases complexity. Disable style attributes because CSS carries risk. Keep the sanitiser updated. Subscribe to advisories.

A sanitiser on the client uses the browser parser. This reduces the gap described in [[Mutation-XSS-Concepts]]. A sanitiser on the server may use a different parser. Test the deployment path.

### 6.9 Violation reports

A Trusted Types violation is reported through the CSP reporting mechanism. The report names the sink and the policy. It does not contain the payload. This makes reports safe to collect.

Start in report-only mode. A report-only policy logs violations without blocking. Fix each legitimate violation. Then enforce. Keep reporting on to catch regressions.

### 6.10 Detection engineering

Add browser tests that assign a raw string to each sink. Confirm the assignment throws when enforcement is on. Add tests that pass marker strings through the policy. Confirm the output contains no executable markup. Monitor violation reports in production.

### 6.11 Testing matrix

Use a small matrix when testing your own application.

| Test | Expected secure result |
|---|---|
| Raw string to innerHTML | Rejected |
| Sanitized string via policy | Accepted, markup cleaned |
| Unknown policy name | Rejected |
| Script URL via policy | Restricted to allowlist |
| Browser without support | Still safe via text APIs |

Record the console message and resulting DOM. A secure result never executes the marker.

### 6.12 Remediation workflow

Enable report-only mode. Collect violations. Add a narrow policy with a sanitiser. Replace raw sink writes with policy calls. Enforce the directive. Keep the fallback safe. Deploy a CSP. Review policy changes in code review.

## 7. Summary

Trusted Types make raw strings fail at dangerous sinks. Sanitization cleans markup when rich text is required. Use both with output encoding and CSP. Test only in a local lab.

> [!important]+ Key takeaway
>
> Trusted Types turns a silent DOM XSS flaw into a visible error. Keep the policy narrow and sanitize inside it.

## 8. Operational Notes

### 8.1 Policy review

Review the Trusted Types policy like security code. Confirm it sanitizes inside the rule. Confirm the allowlist names are specific. Confirm no code can create a permissive policy. A policy change deserves review.

### 8.2 Upgrade discipline

Keep the sanitiser updated. Add published bypass tests to the suite. Test both enforcement and fallback paths. A policy that works only in one browser gives false assurance.

### 8.3 Lab evidence

Record the browser version, the CSP header, and the policy name. Note whether raw strings were rejected. State that output is illustrative if you did not capture it.

## 9. Review and Response

### 9.1 Policy design review

Review the policy for one property above all. Does it sanitize before wrapping? A policy that returns the input unchanged satisfies the type system but blocks nothing. Check the allowlist of policy names. Check that no code can create a permissive policy.

### 9.2 Deployment steps

Enable report-only enforcement. Fix violations. Add a narrow named policy. Replace raw sink writes. Enforce the directive. Keep reporting on. Add a fallback for browsers without support. Test both paths. This sequence avoids a broken deployment.

### 9.3 Response sequence

When a DOM XSS flaw is reported, replace the sink with a text API first. If markup is required, route it through the policy. Add a marker test. Confirm enforcement blocks a raw string. Review other sinks in the same module.

### 9.4 Residual risk

A sanitiser bypass can still occur. A browser without support ignores the directive. A framework may render outside the covered sinks. Keep output encoding as the primary control. Treat Trusted Types and sanitization as strong secondary layers.

## 9. Deployment Checklist

1. Confirm the CSP includes the Trusted Types enforcement directive.
2. Confirm the allowlist of policy names is short and specific.
3. Confirm exactly one policy creates HTML values.
4. Confirm the policy sanitizes before wrapping the value.
5. Confirm no policy returns unsanitized input.
6. Confirm `createScript` is absent unless a feature requires it.
7. Confirm script URLs are restricted through the policy.
8. Confirm raw strings are rejected at markup sinks.
9. Confirm a fallback path uses text APIs in unsupported browsers.
10. Confirm both enforcement and fallback paths are tested.
11. Confirm report-only mode is used before enforcement.
12. Confirm violation reports are collected and triaged.
13. Confirm the sanitiser is maintained and tracked as a dependency.
14. Confirm published bypass cases are in the regression suite.
15. Confirm the lab records the browser version, header, and policy name.
16. Confirm output is labelled illustrative if it was not captured.
17. Confirm any new policy name is reviewed before deployment.
18. Confirm output encoding remains the primary control in the codebase.

## References

- [W3C Trusted Types specification](https://w3c.github.io/trusted-types/dist/spec/) — W3C. Version: current. Accessed 2026-11-26.
- [MDN: Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) — Mozilla. Version: current. Accessed 2026-11-26.
- [Google: Prevent DOM-based XSS with Trusted Types](https://web.dev/articles/trusted-types) — Google. Version: current. Accessed 2026-11-26.
- [DOMPurify documentation](https://github.com/cure53/DOMPurify) — Cure53. Version: current. Accessed 2026-11-26.
- [OWASP HTML Sanitization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML_Sanitization_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
