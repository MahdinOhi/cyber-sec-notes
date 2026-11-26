---
title: Trusted Types and CSP
aliases:
  - Trusted Types
  - require-trusted-types-for
tags:
  - web-security
  - browser-security
  - content-security-policy
  - dom-xss
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Trusted Types and CSP

> [!info]+ Key idea
>
> Trusted Types make dangerous DOM sinks accept only special typed objects instead of arbitrary strings. The `require-trusted-types-for 'script'` directive enforces this in the browser. It closes DOM-based XSS paths that a script-source policy cannot see.

## 1. Introduction and Fundamentals

A CSP script policy decides which scripts may execute. It does not decide what an approved script does with untrusted data. A common DOM-based XSS pattern reads a value from a URL fragment and assigns it to `innerHTML`. The script that performs the assignment may be perfectly legitimate and carry a valid nonce. The policy allows it. The injected markup still executes because the browser interprets the assigned string as HTML.

Trusted Types addresses this gap at the browser level. It changes the contract of dangerous sinks. Instead of accepting a string, a sink accepts an object of a specific type: `TrustedHTML`, `TrustedScript`, `TrustedScriptURL`, or `TrustedURL`. A plain string is rejected and a violation is reported. The application must create the typed object through a policy it defines, which is the point where validation or sanitization happens.

The feature is enabled by two CSP directives. `require-trusted-types-for 'script'` requires typed values for script-related sinks. `trusted-types` lists the names of policies the application is allowed to create. Together they turn a coding convention into an enforced browser rule.

The API is small but precise. A policy is created with `trustedTypes.createPolicy(name, rules)`. Each rule is a function that receives a value and returns a typed object. The function is where the application sanitizes, escapes, or rejects input. Once created, the policy can produce values that sinks accept.

> [!important]+ Trusted Types complement CSP
>
> CSP controls script execution sources. Trusted Types controls the values that reach dangerous sinks inside approved code. Use both: a strict script policy plus Trusted Types gives coverage against both injected script tags and DOM injections.

The feature originated in Chromium and is specified by the Web Platform Incubator Community Group. Support varies by browser, so it should be treated as an additional defense with a fallback in code, not the sole protection.

## 2. Technical Internals

### 2.1 The Typed Objects

Four types exist. `TrustedHTML` is for markup sinks such as `innerHTML` and `outerHTML`. `TrustedScript` is for code sinks such as `eval` and the `text` property of a script element. `TrustedScriptURL` is for URLs used to load script, such as the `src` of a script element. `TrustedURL` is for general URL sinks such as navigation.

Each type is opaque. Its string value can only be obtained through `toString()`, and it cannot be forged from a plain string by application code. The browser creates the object when a policy function returns a string to a create function such as `policy.createHTML(value)`.

```mermaid
flowchart TD
  INPUT["Untrusted string from URL or form"] --> POLICY["Application policy function"]
  POLICY --> SANITIZE["Sanitize or validate the value"]
  SANITIZE --> OBJECT["TrustedHTML or TrustedScript object"]
  OBJECT --> SINK["DOM sink accepts the object"]
  INPUT --> DIRECT["Direct assignment of raw string"]
  DIRECT --> REJECT["Sink rejects and reports a violation"]
```

The diagram shows the intended path and the rejected path. Untrusted input passes through an application policy that sanitizes it. The resulting typed object reaches the sink. A direct assignment of a raw string is refused.

### 2.2 Enabling Enforcement

```http
Content-Security-Policy: require-trusted-types-for 'script'; trusted-types default dompurify; default-src 'self'; script-src 'self'
```

Purpose: require typed values for script sinks and allow two named policies. The `trusted-types` directive is a list of policy names. A policy created with a name not in the list is blocked. The keyword `*` may be used during migration but defeats the allowlist.

### 2.3 Creating a Policy

```javascript
if (typeof trustedTypes !== 'undefined') {
  const escapePolicy = trustedTypes.createPolicy('escape', {
    createHTML(value) {
      const div = document.createElement('div');
      div.textContent = value;
      return div.innerHTML;
    }
  });
  document.getElementById('output').innerHTML =
    escapePolicy.createHTML(location.hash.slice(1));
}
```

Purpose: define a policy that escapes text before it becomes HTML. `createHTML` receives a string and must return a string; the browser wraps it in a `TrustedHTML` object. The function uses `textContent` and `innerHTML` on a temporary element to escape the value. Dependencies: browser support for `trustedTypes`. Expected result: the fragment is displayed as text, not interpreted as markup. Verification: place a harmless `<b>` tag in the fragment and confirm it appears as text. Common error: returning a value that still contains markup from the source; use a maintained sanitizer for complex HTML.

For rich HTML, a maintained library such as DOMPurify is preferable to a hand-written sanitizer.

```javascript
const clean = trustedTypes.createPolicy('dompurify', {
  createHTML(value) {
    return DOMPurify.sanitize(value, { RETURN_TRUSTED_TYPE: true });
  }
});
```

Purpose: delegate sanitization to a maintained library. `RETURN_TRUSTED_TYPE` asks DOMPurify to return a `TrustedHTML` object directly. Dependencies: DOMPurify and browser support. Expected result: dangerous markup is removed and the remainder is typed. Common error: writing a custom HTML sanitizer from scratch; that is a known source of bypasses.

### 2.4 Migration with Report-Only Mode

Trusted Types can be deployed in report-only mode by placing the directives in `Content-Security-Policy-Report-Only`. The browser reports violations without rejecting values. This lets a team inventory every sink that still receives strings. The process parallels report-only CSP rollout described in `[[CSP-Report-Only]]`.

## 3. Security Analysis

Trusted Types target DOM-based XSS, where the injection occurs inside approved script rather than in a new script tag. The root cause is a value crossing from an untrusted source into a sink that interprets it as code or markup. Output encoding at the server does not help when the value comes from the URL fragment and is read by client code.

The prerequisite for the defense is that the application can route all sink writes through policies. This is straightforward in a codebase with a small number of sinks and harder in a large legacy application. Report-only mode reveals the full set. Frameworks increasingly support Trusted Types natively, which reduces the work.

The impact of a successful DOM injection is the same as other XSS: script runs with the page's authority. Trusted Types prevent the sink from accepting the value, so the injection fails. The browser also generates a report, which is a useful detection signal.

Trusted Types have limits. They only cover sinks covered by the specification. They do not stop a policy function that sanitizes incorrectly, which is why maintained sanitizers are recommended. They do not protect server-side rendering or non-DOM sinks. They are not supported in every browser, so applications need a code-level fallback such as safe DOM APIs.

The relationship to strict CSP is complementary. Strict CSP, described in `[[Strict-CSP]]`, prevents injected script elements. Trusted Types prevent injected markup from becoming script inside approved code. Attackers can try nonce leakage or base tag injection against CSP, as described in `[[CSP-Bypass-Concepts]]`, but those paths do not bypass Trusted Types.

## 4. Practical Implementation

### 4.1 A Vulnerable and a Secure Assignment

Vulnerable code reads a fragment and writes it to markup.

```javascript
const name = location.hash.slice(1);
document.getElementById('greeting').innerHTML = '<b>Hello ' + name + '</b>';
```

Secure alternative using text content, which needs no trusted type because it never interprets markup.

```javascript
const name = location.hash.slice(1);
const greeting = document.getElementById('greeting');
greeting.textContent = '';
const bold = document.createElement('b');
bold.textContent = 'Hello ' + name;
greeting.append(bold);
```

Purpose: show that avoiding dangerous sinks is the simplest defense. The secure version builds nodes and assigns text, so no markup interpretation occurs. Verification: place a harmless tag in the fragment and confirm it appears literally. Common error: building HTML strings with concatenation even when a DOM API would work.

### 4.2 Angular and Framework Support

Some frameworks can be configured to require Trusted Types internally. In Angular, enabling the feature makes the framework produce trusted values for its own template bindings. Check the framework's current documentation because support changes between versions. Verify by loading a page with the enforcing header and confirming no violations are generated by the framework itself.

### 4.3 Observing Violations in the Console

With the enforcing header active, assign a raw string to `innerHTML` in a local page. The browser rejects the assignment and prints a message naming Trusted Types. The Network tab shows a report if reporting is configured. This local observation confirms enforcement. No external system is used.

### 4.4 A Policy That Avoids Inline Handlers

```http
Content-Security-Policy: require-trusted-types-for 'script'; trusted-types escape; default-src 'self'; script-src 'self'
```

Purpose: allow only one named policy. Any attempt to create a policy with a different name is blocked. Verification: create a policy named `other` in a local page and observe the failure. Common error: using the wildcard `*` in `trusted-types` during production, which permits any policy name.

## 5. Advanced Topics

### 5.1 Policy Design

A good policy does one thing and does it safely. A single application-wide escape policy is often sufficient for text. A separate sanitization policy is needed when richer markup is required. Keep the number of policies small so that review is possible.

Never create a policy whose create function returns its input unchanged. That is a pass-through and defeats the feature. Name policies after their behavior, such as `escape-text` or `sanitize-html`, so misuse is visible in code review.

### 5.2 Deployment Across Architectures

A new single-page application can adopt Trusted Types from the start by using safe DOM APIs and a small number of policies. A legacy application should begin in report-only mode and work through the reported sinks over several releases. A server-rendered application with little client code may need no policies at all if it avoids dangerous sinks.

A microfrontend architecture needs a shared policy library published as a dependency. Each team imports the same approved policies rather than defining its own. The `trusted-types` directive then contains only the shared names.

### 5.3 Detection and Monitoring

Trusted Types violations are high-signal. They indicate either a new sink introduced by a release or an actual injection attempt. Alert on any new source file appearing in reports. Correlate with application changes to distinguish the two. Reporting configuration is covered in `[[CSP-Reporting]]`.

### 5.4 Worked Example: A Comment Widget

A comment widget inserts user HTML into a preview pane. The team first replaces its custom filters with a maintained sanitizer configured to return a trusted type. They define a policy named `sanitize-html` whose create function calls the library. They add the directive in report-only mode and discover two more sinks in the widget that still receive strings. They convert those to use the policy. After a clean monitoring period they enforce. A later test that submits a script tag to the preview sees it removed by the sanitizer before it reaches the DOM.

### 5.5 Limitations and Fallbacks

Browsers without support ignore the directives. The application must therefore use safe DOM APIs and sanitizers regardless. Treat Trusted Types as enforcement of a good practice, not as the practice itself. Keep code readable so that a reviewer can verify sink usage without relying on the browser feature.

### 5.6 Relationship to Other Browser Defenses

Trusted Types is one layer in the browser defense set described in `[[Browser-XSS-Defenses]]`. It works alongside strict CSP, output encoding, and framework escaping. None of these removes the need for the others.

### 5.7 A Detailed Inventory Exercise

Before enforcing Trusted Types, a team needs a complete inventory of sink usage. The exercise begins with a static search for the known sink properties and methods. Search for assignments to `innerHTML`, `outerHTML`, `textContent` used with markup expectations, calls to `insertAdjacentHTML`, `document.write`, `eval`, `new Function`, and assignments to the `src` of script elements. Also search for framework-specific APIs that ultimately reach these sinks.

Static search finds explicit uses but misses dynamic ones. A property name stored in a variable and accessed with bracket notation escapes a simple grep. This is why report-only mode is essential: it observes the actual sinks at runtime. Run the application with representative data, including logged-in and logged-out states, because different code paths use different sinks.

Record each finding in a table with the source file, the sink, the data source, and the decision. The decision is one of: replace with a safe DOM API, route through a policy, or remove the feature. A finding that cannot be classified is a candidate for further investigation.

The inventory often reveals surprising uses. A third-party library may write to `innerHTML` internally. Updating the library or configuring it to use safe APIs is preferable to wrapping every call in a policy, because fewer policies mean a smaller trusted surface.

### 5.8 Detailed Example of a Safe Migration

Consider a settings page with three features. The first displays a username in a greeting. The second renders a rich text signature. The third loads a script from a URL supplied by a configuration service.

The greeting is converted to safe DOM construction. It no longer needs a policy because it never interprets markup. The signature is routed through a `sanitize-html` policy that calls a maintained sanitizer with trusted type output. The script URL is validated against an allowlist of known origins in a `createScriptURL` rule, and rejected values cause the feature to be disabled rather than falling back to an unsafe load.

The directives become `require-trusted-types-for 'script'; trusted-types sanitize-html script-url`. Only two policy names are allowed. A code review that finds a third policy name fails the build.

Report-only mode is enabled for two weeks. Reports show no violations from the first two features but reveal a legacy analytics snippet that writes to `innerHTML`. The snippet is removed because its function is already covered by a same-origin endpoint. Enforcement then proceeds. A subsequent attempt to inject markup through the signature field is neutralized by the sanitizer and logged.

### 5.9 Testing Trusted Types in a Lab

Start a local server and serve a page with the enforcing header. Add a button whose handler assigns a literal string to `innerHTML`. Clicking it should fail and generate a console message. Then change the handler to use a policy created with a simple escaping function. The assignment should now succeed and display the text literally.

Add a second policy with a name not in the `trusted-types` directive. Creating it should fail. This confirms the allowlist works. Finally, remove the header and confirm that the raw assignment succeeds again, demonstrating that the feature is browser-enforced rather than a property of the code. All tests use localhost and harmless strings.

### 5.10 Review Checklist

Ask a fixed set of questions during review. Which sinks does the application use? Does each receive only typed values? Is every policy name in the `trusted-types` directive actually needed? Does any policy function return its input unchanged? Is a maintained sanitizer used for rich HTML? Are violations reported and triaged? Is there a code-level fallback for browsers without support? Each question has a clear pass or fail, which makes review repeatable.

### 5.11 Relationship to Application Architecture

A codebase with a small number of DOM helpers can route all writes through them and keep policy creation in one module. A codebase with many direct assignments needs a broader migration or a framework that supports Trusted Types natively. In a large organization, publish the approved policy module as an internal package so teams do not write their own. The `trusted-types` directive then contains only the names from that package, which keeps the allowlist small and reviewable.

### 5.12 Summary of the Enforcement Model

Trusted Types converts a coding convention into a browser rule. The application defines policies; the browser requires that sinks receive typed values; the CSP directives activate and bound the mechanism. The result is that a string cannot reach a dangerous sink by accident. This is a structural defense against a whole class of DOM injections, and it works best when combined with a strict script policy and safe DOM APIs.

## 6. Common Mistakes and Misconceptions

Using a pass-through policy is equivalent to disabling the feature while keeping the header.

Allowing every policy name with `*` weakens the allowlist and should be temporary only.

Assuming Trusted Types replaces output encoding is wrong. Server encoding and safe DOM APIs remain necessary.

Writing a custom HTML sanitizer introduces bypass risk. Use a maintained library.

Assuming all browsers support the feature leads to gaps. Keep code-level defenses.

## 7. Summary

Trusted Types restrict dangerous DOM sinks to typed objects created by named policies. The `require-trusted-types-for 'script'` directive enables enforcement and the `trusted-types` directive allows specific policy names. The feature blocks DOM-based XSS inside approved code, complementing a strict CSP that blocks injected script tags. Deploy with report-only mode, use maintained sanitizers, and keep safe DOM APIs as a fallback. The next note begins the storage and cookies section with cookie scope.

## References

- [Trusted Types specification](https://w3c.github.io/trusted-types/dist/spec/) — W3C. Accessed 2026-11-26.
- [require-trusted-types-for directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/require-trusted-types-for) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Trusted Types W3C Working Draft](https://www.w3.org/TR/trusted-types/) — W3C Web Application Security Working Group. 7 October 2026. Accessed 2026-11-26.
- [DOMPurify](https://github.com/cure53/DOMPurify) — Cure53. Accessed 2026-11-26.
- [DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
