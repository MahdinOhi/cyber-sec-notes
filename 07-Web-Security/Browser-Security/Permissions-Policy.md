---
title: Permissions Policy
aliases:
  - Permissions-Policy header
  - Feature-Policy replacement
tags:
  - web-security
  - browser-security
  - http-headers
  - privacy
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Permissions Policy

> [!info]+ Key idea
>
> Permissions-Policy lets a site declare which browser features its pages and embedded frames may use. It can disable camera, microphone, geolocation, and other powerful APIs before any script tries to use them. It replaced the older Feature-Policy header.

## 1. Introduction and Fundamentals

Browsers expose powerful features to web pages: camera, microphone, geolocation, payment, USB, fullscreen, and many others. Permissions for these features are normally requested from the user at runtime. A site that does not need a feature still has it available, so a cross-site scripting flaw or a compromised third-party script could attempt to use it.

Permissions-Policy is a declarative control that removes the feature from the set of things a page or frame can request. If the policy says `camera=()`, the browser denies camera access before showing a prompt. The feature is unavailable to scripts on the page and to frames it embeds.

The header replaces Feature-Policy, which was deprecated. The syntax is similar but the semantics differ in details such as the default for iframes. New deployments should use Permissions-Policy; old Feature-Policy headers can be retained temporarily for legacy browsers.

Each feature has a name and an allowlist. The allowlist is a set of origins, or the special values `self`, `src`, and `*`. An empty list written as `()` means nobody. The keyword `self` means the page's own origin. The keyword `src` means the origin of a frame's source, useful in an iframe `allow` attribute.

```http
Permissions-Policy: geolocation=(), camera=(), microphone=(self), fullscreen=*
```

Purpose: disable geolocation, camera, and microphone everywhere except camera on the site's own origin, and allow fullscreen broadly. The parentheses are required even for a single value or an empty list.

> [!important]+ Permissions-Policy is allowlisting, not user consent
>
> The header restricts which origins may use a feature. The user's permission prompt still applies when the feature is allowed. A policy cannot grant access that the user has not approved.

## 2. Technical Internals

### 2.1 Syntax and Defaults

The header value is a comma-separated list of feature and allowlist pairs. A feature not mentioned retains its default allowlist. Many features default to `self`, meaning the page's own origin may use them but cross-origin frames may not. Some default to `*`, which permits broader use.

An explicit empty allowlist is the strongest statement. For a site that uses no camera or microphone, `camera=(), microphone=()` is a simple and valuable policy.

### 2.2 Headers versus iframe Allow Attributes

A document-level header sets the policy for that document. An iframe can be given a narrower or broader permission through its `allow` attribute, but it cannot exceed the parent's policy.

```html
<iframe src="https://widget.example.test/" allow="fullscreen; geolocation=(self)"></iframe>
```

Purpose: grant a specific frame access to fullscreen and geolocation. The parent's header still bounds what the frame can receive. Verification: inspect the frame's available features in a local lab.

```mermaid
flowchart TD
  HEADER["Parent sends Permissions-Policy header"] --> BOUND["Parent policy sets the outer bound"]
  IFRAME["Parent embeds a frame with allow attribute"] --> INTERSECT["Frame policy is intersected with parent"]
  INTERSECT --> RESULT["Frame may use only allowed features"]
```

The diagram shows that the header and the frame attribute combine. A frame cannot gain a permission its parent withholds.

### 2.3 Runtime Inspection

Scripts can inspect the policy through `document.permissionsPolicy` (or the older `document.featurePolicy` in legacy browsers). The `allowsFeature` method reports whether a feature is permitted.

```javascript
console.log(document.permissionsPolicy.allowsFeature('camera'));
```

Purpose: check whether the current document may use the camera. Dependencies: browser support. Expected output: a boolean. Verification: set `camera=()` and confirm the result is false.

## 3. Security Analysis

Permissions-Policy reduces attack surface. A feature that is disabled cannot be abused by injected script, a compromised dependency, or a malicious frame. The benefit is strongest for features with a direct privacy or physical impact, such as camera and microphone.

The prerequisite is an inventory of features the application actually uses. Disabling a needed feature breaks functionality, so teams should test in a staging environment. Many applications use only a handful of features, making a restrictive policy easy.

The threat model includes malicious third-party scripts and frames. A page that embeds advertising or widgets has less control over the code running in those frames. A header that disables sensitive features for all frames limits the damage.

Permissions-Policy does not stop a trusted script from misusing an allowed feature. It does not replace user consent. It does not control network access or storage. It is one header among several, described together in the browser defense set in `[[Browser-Permissions]]`.

Detection includes inspecting the header on all responses and checking `allowsFeature` in the browser console. A build-time check can assert that sensitive features are disabled when no code uses them.

## 4. Practical Implementation

### 4.1 Express Configuration

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet.permissionsPolicy({
  features: {
    camera: [],
    microphone: [],
    geolocation: [],
    payment: ['self'],
    fullscreen: ['self']
  }
}));

app.listen(3000, '127.0.0.1');
```

Purpose: disable camera, microphone, and geolocation, and limit payment and fullscreen to the same origin. Helmet maps the arrays to the correct syntax. Dependencies: Express and helmet. Expected result: the `Permissions-Policy` header appears. Verification: inspect with curl. Common error: using an older helmet version whose option names differ.

### 4.2 Nginx Configuration

```nginx
server {
    listen 443 ssl;
    server_name app.example.test;

    add_header Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=(self)" always;
}
```

Purpose: apply the policy at the server layer. The `always` parameter covers error responses. Dependencies: Nginx. Verification: request a page and inspect headers. Common error: omitting empty parentheses and writing `camera=none`, which is invalid.

### 4.3 Verifying with curl

```bash
curl -sS -D - -o /dev/null https://127.0.0.1:8443/ | Select-String -Pattern 'Permissions-Policy'
```

Purpose: confirm the header is delivered. The `-k` flag may be needed for a self-signed lab certificate and must never be used on a real site. Expected output: the header value. Verification: confirm each feature has the intended allowlist.

### 4.4 A Lab Test

In a local page, call `navigator.mediaDevices.getUserMedia` with camera disabled in the policy. The browser fails the request without prompting. Remove the policy and the prompt appears. This local observation confirms enforcement. No physical device is used and no external service is contacted.

## 5. Advanced Topics

### 5.1 Feature Inventory

Common features to consider include `camera`, `microphone`, `geolocation`, `payment`, `usb`, `serial`, `bluetooth`, `accelerometer`, `gyroscope`, `magnetometer`, `clipboard-read`, `clipboard-write`, `fullscreen`, and `picture-in-picture`. Review the current specification because the list changes. Disable every feature the application does not use.

### 5.2 Deployment by Architecture

A server-rendered application can set the header in middleware. A static site needs a host or edge header rule. A microfrontend architecture must account for each team's feature needs; a restrictive parent policy may require an explicit `allow` attribute on frames that need a feature.

### 5.3 Detection and Governance

Add a build check for the header. Review feature usage in code with a static search for the corresponding APIs. Reassess the policy when adding integrations that use camera, payment, or location.

### 5.4 Worked Example: Locking Down a Content Site

A news site uses no device features. Its team sets `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()` at the edge. An embedded video player needs fullscreen, so the iframe carries `allow="fullscreen"` and the header includes `fullscreen=(self)`. A test confirms the player works and that an injected script cannot reach the camera. The policy is now part of the site's baseline headers.

### 5.5 Limitations

Permissions-Policy is not supported uniformly in every browser, so it should be part of a layered defense. Unknown features in the header are ignored. The policy cannot grant more than user consent allows. It does not replace secure coding around the features that remain enabled.

### 5.6 Detailed Feature Inventory

Build an inventory by searching code for browser APIs that need permission. Search for `getUserMedia`, `geolocation`, `request`, `PaymentRequest`, `usb`, `bluetooth`, `serial`, `fullscreen`, and clipboard APIs. For each finding, record the origin that uses it and whether the use is essential. Mark every feature with no findings as a candidate for an empty allowlist.

Then inspect embedded frames. A third-party widget may use a feature even if the main application does not. If the widget needs a feature, grant it through the frame's `allow` attribute and keep the parent header narrow. If the widget's needs are unclear, test it in a lab with the strict policy before releasing.

### 5.7 Detailed Testing Procedure

Set `camera=()` and call `navigator.mediaDevices.getUserMedia` from a local page. Confirm the promise rejects without a prompt. Set `geolocation=(self)` and call `navigator.geolocation.getCurrentPosition`, confirming the prompt appears. Embed a frame from another local host and confirm it cannot use a feature the parent disallows. All hosts are local lab names and no physical device is needed for the denial cases.

Use `document.permissionsPolicy.allowsFeature` in the console to check the computed policy. This is faster than triggering each API and confirms the browser interpreted the header as intended.

### 5.8 Deployment by Architecture

A content delivery network can inject the header for all static pages. An application framework middleware can set it dynamically based on route. A platform with several teams should centralize the policy so one team cannot silently widen it. When a new integration needs a feature, require a short review that records the reason.

### 5.9 Worked Example of a Prompt Reduction

A content site loads several third-party scripts. Users report unexpected permission prompts for notifications. The team inventories features and finds that none are needed by the site itself. They set `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), notifications=()` and confirm in a local test that no prompt appears. The third-party scripts continue to load but cannot request those features. The change is made at the edge so every response carries it.

### 5.10 Summary

Permissions-Policy removes powerful features before script can request them. Use empty allowlists for features the application does not use, narrow allowlists for the rest, and grant frame access explicitly with `allow`. It reduces prompt fatigue and attack surface but does not grant consent. Inventory, test, and govern the header like other security headers.

### 5.11 Detailed Allowlist Semantics

An empty allowlist `()` denies the feature to everyone, including the page itself. `(self)` allows the page's own origin. `(self) (https://partner.example.test)` allows two origins. The special value `*` allows any origin and should be rare. The `src` keyword is meaningful in a frame's `allow` attribute, where it refers to the frame's own source origin.

A frame's effective permission is the intersection of the parent's header and the frame's allow attribute. A frame cannot gain a feature the parent withholds, but it can be granted a narrower subset. This makes the parent header the outer boundary and the frame attribute the inner grant.

### 5.12 Detailed Verification Procedure

Use `document.permissionsPolicy.allowsFeature('geolocation')` in the console on the top-level page and inside a frame. Confirm the values match the configuration. Then call the corresponding API and confirm the expected prompt or denial. Repeat with a frame from another local host that has an `allow` attribute. All hosts are local lab names and no physical device is needed for denial tests.

### 5.13 Feature Notes

Some features have nuanced behavior. `clipboard-read` should generally be denied and clipboard writes handled through explicit user gestures. `payment` should be limited to the origin that starts checkout. `usb` and `serial` are powerful and should be denied on content sites. `fullscreen` is often needed by video players and can be granted narrowly. `idle-detection` and sensor features should be denied unless the application has a clear use.

### 5.14 Governance

Record the policy in a central configuration file with a comment for each non-empty allowlist. Review it when adding a third-party integration. Add a build check that asserts the header on all responses. Treat a request to widen a feature allowlist as a security review item rather than a routine change.

### 5.15 Detailed Example of an Inline Handler Migration

A legacy page uses inline event handlers that the strict CSP described in `[[Strict-CSP]]` would block. The team moves all handlers into a nonce-bearing script file. While doing so they discover that one handler opened the camera for a photo feature. They add `camera=(self)` to the policy instead of leaving the default, and they confirm that a cross-origin frame cannot use the camera. The change makes the feature's permission explicit and reviewable.

### 5.16 Summary

Permissions-Policy is a small header with broad reach. Use empty allowlists for unused features, narrow allowlists for used ones, and explicit `allow` attributes for frames. It reduces prompt fatigue and attack surface. Inventory, test with `allowsFeature`, and govern changes like other security headers.

### 5.17 Detailed Audit Example

A team lists every browser feature the application uses. They find geolocation on a store locator, payment on checkout, and fullscreen on a video page. Everything else is unused. They set `Permissions-Policy: geolocation=(self), payment=(self), fullscreen=(self), camera=(), microphone=(), usb=(), serial=(), bluetooth=(), accelerometer=()`, and so on for the remaining features. They test each used feature in a lab and confirm each unused feature fails. The header becomes part of the baseline configuration and is reviewed quarterly.

### 5.18 Detailed Note on Frame Grants

A frame can be granted a feature with `allow`, but only if the parent's header permits it. A parent that disables camera cannot have a frame that uses the camera. To grant a feature to a third-party frame, the parent must include the feature with the frame's origin in its allowlist, or use `*` where the feature is safe. Prefer explicit origins. Document each frame grant with the reason.

### 5.19 Final Design Note

Permissions-Policy is easiest to deploy on a new application, where the feature set is known. On a legacy application it requires an inventory and a test pass. The payoff is a smaller attack surface and fewer unexpected prompts. Start with the empty allowlists for features nobody uses, then refine the allowed ones. Verify with `allowsFeature` in a browser.

### 5.20 Detailed Scenario: A Location Feature

A store locator uses geolocation after the user clicks a button. The team sets `geolocation=(self)`, which permits the application origin and no frames. When a partner frame wants to use the same feature, the team either adds the partner origin to the allowlist or decides not to support that flow. They test the button in a lab and confirm the browser prompt appears only after the click. They also confirm that a cross-origin frame receives a denial.

### 5.21 Detailed Scenario: A Drive-By Permission Attempt

A third-party script on a content page tries to call `getUserMedia` without user intent. The header sets `camera=()`, so the call fails before any prompt. The script cannot obtain audio or video. A test with a local page confirms the rejection. The header does not depend on the script being malicious in a detectable way; it simply removes the feature from the set of things the page can do.

### 5.22 Review cadence

Review the policy when adding any feature that uses a browser permission. A new camera or location feature must be added to the allowlist deliberately rather than left to a default. Re-run the `allowsFeature` check after framework upgrades, because defaults can change. Keep the inventory of features and their justifications next to the header definition.

### 5.23 Closing note

The browser grants powerful features only after a user prompt, but the site decides whether the prompt may happen at all. Permissions-Policy is that decision. A small allowlist reduces both attack surface and user confusion. Keep it alongside the other security headers in the baseline configuration.

### 5.24 Final reminder

A feature that is denied by policy cannot surprise the user with a prompt. Inventory first, then write the smallest allowlist that still supports the application. Verify in the browser with `allowsFeature`.

### 5.25 Closing summary

Permissions-Policy is a compact header with a broad effect. Inventory features, write a narrow allowlist, and verify it in a browser. Keep it in the baseline set of headers. Review the allowlist whenever a new feature is introduced, because a default that was safe last year may grant access the application no longer needs.

## 6. Common Mistakes and Misconceptions

Using the old Feature-Policy header alone misses newer browsers.

Writing `none` instead of an empty allowlist produces an invalid value.

Assuming the header grants permissions overrides user consent.

Giving frames broader access than the parent allows has no effect.

Disabling a feature the application needs breaks functionality. Test first.

## 7. Summary

Permissions-Policy restricts which origins may use powerful browser features. Each feature carries an allowlist; empty parentheses disable it entirely. The header applies to the document and bounds embedded frames. It reduces attack surface but does not grant consent. Inventory feature use, disable the rest, and verify the delivered header. The next note covers frame-ancestors.

## References

- [Permissions Policy specification](https://w3c.github.io/webappsec-permissions-policy/) — W3C. Accessed 2026-11-26.
- [Permissions-Policy header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
- [Helmet permissionsPolicy middleware](https://helmetjs.github.io/#permissions-policy) — Helmet contributors. Accessed 2026-11-26.
- [Browser permissions](https://developer.mozilla.org/en-US/docs/Web/API/Permissions_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
