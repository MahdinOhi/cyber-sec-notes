---
title: Clickjacking Defenses
aliases:
  - UI Redress Defenses
  - Frame Busting and frame-ancestors
tags:
  - web-security
  - browser-security
  - clickjacking
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Clickjacking Defenses

> [!info]+ Key idea
>
> Clickjacking tricks a user into clicking a hidden control inside a frame they cannot see. The browser allows framing by default, so the site must tell it which parents may embed it. The two reliable controls are the frame-ancestors CSP directive and X-Frame-Options.

## 1. Fundamentals

Clickjacking, also called UI redress, is an attack where an attacker loads a target page inside an invisible or disguised frame and makes the user interact with it. The user thinks they are clicking a harmless button, but the click reaches a control in the framed page. A click can delete an account, change a setting, approve a payment, or grant a permission.

The attack is possible because a browser lets one page embed another page in an `<iframe>`. The Same-Origin Policy stops the attacker from reading the framed page's content, but it does not stop the frame from being displayed or clicked. The attacker controls what is visible around the frame, so they can align a real button under a fake label. Server-side coverage is in [[Clickjacking]].

### Why framing is dangerous

A frame keeps the target's session cookies. When the user clicks inside it, the target receives a real request from the real user. From the server's point of view, the request is valid. There is no token missing and no origin mismatch. The only difference is that the user did not understand what they clicked.

Frames have legitimate uses: embedded maps, payment widgets, single sign-on helpers, and chat windows. The defense must block hostile framing while allowing approved partners.

### Key terms

- Frame. An `<iframe>` element that loads another document inside the current page.
- UI redress. Changing the visible user interface so a control appears to be something else.
- Frame busting. JavaScript that tries to break out of a frame when a page detects it is embedded.
- Ancestor. A document that contains the frame, directly or through nested frames.
- Top-level navigation. A navigation of the entire browser tab rather than a frame.

## 2. Technical internals

### How the attack is assembled

An attacker page sets an iframe to the target URL and styles it with low opacity, so it is invisible to the eye but still receives clicks. A fake button sits exactly over the target's real button.

```html
<!-- Attacker page. Illustrative only, uses a local target. -->
<style>
  #target { position: absolute; opacity: 0.01; width: 300px; height: 200px; }
  #fake { position: absolute; z-index: 1; }
</style>
<div id="fake">Click to claim a prize</div>
<iframe id="target" src="http://127.0.0.1:8002/delete"></iframe>
```

The iframe covers the same screen area as the fake label. The user clicks the label, the click lands on the delete button in the target, and the target performs the action. Pointer events still reach the invisible frame because low opacity does not disable interaction.

### frame-ancestors

The `frame-ancestors` directive in Content Security Policy tells the browser which parents may embed the page. It replaced `X-Frame-Options` in modern browsers and is more flexible.

```http
Content-Security-Policy: frame-ancestors 'none'
Content-Security-Policy: frame-ancestors 'self'
Content-Security-Policy: frame-ancestors 'self' https://partner.example
```

The first form blocks all framing. The second allows only pages from the same origin. The third adds one approved partner. Values can use host sources, scheme sources, and wildcards, but the directive does not support `'unsafe-inline'`. When `frame-ancestors` is present, browsers ignore `X-Frame-Options`.

The directive applies to the whole ancestor chain. Every ancestor must match the allowlist. If a page is embedded in an approved partner that is itself embedded in a disallowed page, the frame fails. See [[frame-ancestors]] and [[CSP-Directives]].

### X-Frame-Options

`X-Frame-Options` is the older header with two values:

- `DENY`. The page cannot be framed at all.
- `SAMEORIGIN`. Only same-origin pages may frame it.

```http
X-Frame-Options: DENY
```

A legacy value called `ALLOW-FROM` existed but is not supported in current browsers. Use `frame-ancestors` when multiple partners are needed. Keep `X-Frame-Options` for older clients that do not understand CSP Level 2.

### Frame busting JavaScript

Frame busting scripts check whether the page is top-level and change location if it is not.

```javascript
// Simplest frame busting attempt.
if (window.top !== window.self) {
  window.top.location = window.self.location;
}
```

This approach is unreliable. Attackers can use the `sandbox` attribute on their iframe without `allow-top-navigation` to block the redirect, or they can catch the assignment in a nested frame. Some variants use `if (top != self) top.location.href = location.href` and can be defeated by double framing. Treat frame busting as a minor deterrent, not a control.

### SameSite cookies as a partial barrier

If the target sets `SameSite=Strict` or `Lax`, a cross-site iframe does not send the cookie. The framed page appears logged out, so a click cannot change the user's account. This is a useful extra layer. It does not help when the attacker page is on the same site, such as a sibling subdomain, or when the action does not require authentication. See [[Cookie-Attributes]].

### Sec-Fetch-Dest and resource isolation

Fetch metadata can help distinguish an embedded navigation from a top-level one. `Sec-Fetch-Dest: iframe` identifies a frame request. A server can choose to serve a minimal page or deny the request. Combine this with [[Cross-Origin-Embedder-Policy]] and [[Cross-Origin-Resource-Policy]] for a broader isolation policy.

## 3. Security analysis

### Threat model

The attacker controls a page that can load the target in a frame. The victim is authenticated to the target and visits the attacker page. The attacker cannot read the framed page because of the Same-Origin Policy, but can control its visibility and placement.

### Root cause

The browser allows cross-origin embedding by default, and the target does not restrict its frame ancestors. The server trusts a click without knowing that the user was deceived about what they clicked.

### Prerequisites for exploitation

- The target can be embedded in a frame.
- The target has a meaningful action reachable by a click or short key sequence.
- The victim has an active session in the framed context.
- The attacker can overlay or camouflage the target's controls.

### Impact

Clickjacking can cause account deletion, unintended purchases, permission grants, social sharing, or enabling of camera and microphone through fake dialogs. A related variant called cursorjacking changes the apparent cursor position. The impact matches the privilege of the clicked control.

### Detection

- Send a request for the page and inspect response headers for `frame-ancestors` or `X-Frame-Options`.
- Try to embed the page in a local test frame and check whether it loads.
- Review sensitive endpoints for confirmation dialogs that rely on a single click.
- Use browser devtools to inspect frame trees on your own test pages.
- Watch for reports from users who saw unexpected actions.

### Defense layers

1. Send `Content-Security-Policy: frame-ancestors 'none'` on pages that should never be framed.
2. Allow only known partners with an explicit `frame-ancestors` list.
3. Send `X-Frame-Options: DENY` or `SAMEORIGIN` for legacy compatibility.
4. Set session cookies to `SameSite=Lax` or `Strict`.
5. Require a second confirmation step for high-value actions, ideally a fresh token or re-authentication.
6. Use fetch metadata to detect frame requests to sensitive endpoints.
7. Avoid relying on frame busting as the primary defense.

### Limitations

`frame-ancestors` only works in browsers that support CSP Level 2, which covers current versions of major browsers. It does not stop a page from being loaded as a top-level site that looks like the target, which is phishing. It also cannot help if the sensitive action is performed by a cross-origin script that the attacker controls directly.

## 4. Practical implementation

This local demo shows a framed page with and without protection. Use `127.0.0.1` only.

```python
# save as click_demo.py and run with: python click_demo.py
from http.server import BaseHTTPRequestHandler, HTTPServer

PAGE = """<!doctype html><html><body>
<h1>Demo account settings</h1>
<form action="/delete" method="post">
  <button type="submit">Delete account</button>
</form>
</body></html>"""

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        data = PAGE.encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        # Toggle this header to see the browser block the frame.
        # self.send_header("Content-Security-Policy", "frame-ancestors 'none'")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def do_POST(self):
        data = b"Account deletion simulated for dummy user only."
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

HTTPServer(("127.0.0.1", 8002), Handler).serve_forever()
```

The server returns a simple page with a delete button. Uncomment the `Content-Security-Policy` header to apply the secure version. The `frame-ancestors 'none'` directive makes the browser refuse to render the page inside any frame.

```html
<!-- save as attacker.html and open from a second local server on 127.0.0.1 -->
<!doctype html><html><body>
<p>Claim your free reward</p>
<iframe src="http://127.0.0.1:8002/" style="width:400px;height:180px"></iframe>
</body></html>
```

Open the attacker page before and after enabling the header. Before, the framed settings page loads. After, the browser shows a refusal and the console reports a CSP violation for `frame-ancestors`.

```bash
# Verify the header is present with curl.
curl -I http://127.0.0.1:8002/
# Look for: Content-Security-Policy: frame-ancestors 'none'
```

The `-I` flag requests headers only. Expect the line shown above when the secure version is active.

> [!warning]+ Authorized use only
>
> Keep every page on `127.0.0.1`. Do not frame sites you do not own. The delete action here is simulated with dummy data.

## 5. Advanced topics

### Nested frames and allowlists

An allowlist of partners must consider the full chain. A partner that can be framed by anyone becomes a bridge. When you allow a partner, confirm that the partner itself sends a strict `frame-ancestors` policy. Otherwise your allowlist can be bypassed through nesting.

### Double-click and dragjacking

Some attacks need two clicks. The first click reveals a real button under the cursor and the second clicks it. Defenses are the same. A two-step confirmation with a fresh token and clear wording defeats most variants, because the user sees an understandable dialog in the top-level page.

### Permissions and clickjacking

Browser permission prompts for camera and microphone are harder to clickjack because the browser draws them outside the page. Even so, sites should request permissions only from a top-level context and check `Sec-Fetch-Dest` where relevant. See [[Browser-Permissions]].

### Reporting

CSP supports a `report-uri` or `report-to` destination for `frame-ancestors` violations. Reports include the blocked ancestor URLs and help find legitimate partners that need allowlisting. Roll out in report-only mode first. See [[CSP-Report-Only]].

## Summary

Framing is allowed by default. Send `frame-ancestors 'none'` or an explicit partner list, keep `X-Frame-Options` for legacy clients, set SameSite cookies, and add confirmation steps for important actions. Do not depend on frame busting. Verify the header with curl and a local frame test.

## Worked Case Study: The Deletion Button Under a Game

An attacker hosts a local page that promises a simple game. Inside the page, a nearly invisible iframe loads the account settings page of the target. The iframe is positioned so the real delete button sits under a large "Start" label. The user clicks the label and the framed page receives the click.

```mermaid
flowchart TD
  U["User visits attacker page"] --> I["Invisible iframe loads settings"]
  I --> O["Fake label overlays real button"]
  O --> C["User clicks label"]
  C --> E["Framed page receives click"]
  E --> A["State change occurs"]
  I -.-> FP["frame-ancestors blocks the frame"]
  C -.-> CF["Confirmation dialog requires a second step"]
```

The dotted arrows are the two defenses that matter most. `frame-ancestors 'none'` prevents the frame from existing. A confirmation dialog in the top-level page gives the user a second chance even if framing somehow succeeds.

### Testing the fix locally

1. Serve the settings page with `frame-ancestors 'none'`.
2. Load it in a local attacker frame. The browser refuses to render it.
3. Remove the header and reload. The frame appears and the click reaches the button.
4. Add `X-Frame-Options: DENY` only. Older clients honor it; modern clients prefer the CSP directive.
5. Add a confirmation step that requires typing a short word shown on screen. The click alone no longer completes the action.

This sequence gives you evidence that each control works. Record the browser version because framing rules have changed over time.

## Beyond Frames: Similar UI Confusion Attacks

Clickjacking is one form of interface deception. Related techniques use different primitives.

- Cursorjacking changes the apparent pointer position so the user clicks a different control than intended.
- Mousejacking uses CSS to move the real button away after the pointer arrives.
- Tapjacking targets touch interfaces, where hover cues do not exist.
- Permission prompting abuse uses fake dialogs that look like browser prompts. Real browser prompts are drawn outside the page, so a page cannot truly recreate them.

All of these share a root issue: the visible interface does not match the actionable interface. Defenses that require a deliberate, informed second action work across the family. See [[Browser-Permissions]].

## Operational Guidance

When deploying framing controls, inventory legitimate embedders first. Payment providers, identity helpers, and dashboard widgets often need to frame a page. Group them by origin and add only those origins to the allowlist. An allowlist with a wildcard defeats the control.

Test nested framing. If you allow `https://partner.example`, verify that the partner page cannot itself be framed by an attacker. A partner that allows all framing becomes a bridge into your page. Document the chain and require each partner to send its own strict policy.

Use report-only CSP to discover unknown embedders. A `report-uri` endpoint receives the full ancestor chain, which helps you find legitimate partners you forgot. Move to enforcement only after the reports are quiet. See [[CSP-Report-Only]].

### Common mistakes

- Keeping only frame-busting JavaScript. It can be bypassed with sandbox attributes.
- Using `ALLOW-FROM` in `X-Frame-Options`. Current browsers do not support it.
- Allowing `*` in `frame-ancestors`. This is equivalent to no protection.
- Forgetting API endpoints. A frame can submit a form to an API even when the UI is not visible.
- Assuming SameSite cookies solve everything. Same-site attackers and unauthenticated actions are still possible.

## Summary Comparison

|Control|Blocks all framing|Supports allowlist|Legacy support|
|---|---|---|---|
|frame-ancestors 'none'|Yes|No|Modern browsers|
|frame-ancestors 'self' partner|No|Yes|Modern browsers|
|X-Frame-Options DENY|Yes|No|Wide|
|X-Frame-Options SAMEORIGIN|No|No|Wide|
|Frame-busting script|No|No|Unreliable|

Send both a CSP directive and the legacy header. Keep confirmation steps for high-value actions.

## Extended Discussion

### Why a Click Is a Security Decision

A click is normally treated as proof of user intent. The server sees a request with a valid session and assumes the user meant it. Clickjacking breaks that assumption because the click is real but the intent is false. This is different from CSRF, where no click is needed at all, and from XSS, where script acts without the user. Framing attacks occupy a middle ground: the user participates, but the interface lies about what the participation means.

The practical consequence is that a single click should never authorize a high-impact action. Add a confirmation step that shows the exact action in clear text inside a top-level page. For the strongest actions, require re-authentication or a one-time code. This protects against clickjacking and against many other forms of user deception at once.

### Frame Ancestors in Depth

The `frame-ancestors` directive evaluates the entire chain of ancestors. If a page is inside frame B, which is inside frame A, both A and B must match the allowlist. This prevents a trusted partner from acting as a bridge. When you allow a partner, ask whether that partner can be framed by others. A partner that uses `frame-ancestors *` is not a safe embedder.

Source expressions in the directive include scheme sources, host sources, and the special values `'self'` and `'none'`. Wildcards can appear in host names, but a broad wildcard such as `https://*.example` still allows many subdomains. Use exact host names for sensitive pages.

### Legacy Client Considerations

`X-Frame-Options: DENY` and `SAMEORIGIN` remain useful for clients that do not understand CSP Level 2. The two headers can coexist. When both are present, modern browsers prefer `frame-ancestors`. A conflict between them should be treated as a configuration error. Do not send `ALLOW-FROM`; it is not supported in current browsers.

### Testing Matrix

Test at least three scenarios in a staging environment:

1. No framing allowed. The page must refuse to load in any frame.
2. Same-origin framing allowed. A local page on the same origin can embed the target.
3. One partner allowed. The named origin can embed the page, and an unlisted origin cannot.

For each scenario, record the response headers, the browser console message, and whether the frame rendered. A table of these results is useful evidence for a security review.

### Self-Check Questions

1. A page sends `frame-ancestors 'self'` but an attacker frames it from a sibling subdomain. Does the frame load? No. `'self'` uses the origin, so a different hostname is blocked.
2. A partner you allow can itself be framed by anyone. What is the risk? The attacker can nest your page inside the partner frame and bypass your allowlist.
3. Does `SameSite=Lax` fully stop clickjacking? No. It helps for authenticated cross-site frames, but unauthenticated actions and same-site attackers remain.
4. Why is frame-busting JavaScript weak? The attacker can use sandbox attributes to block top-level navigation.
5. What does a report-only CSP give you? A list of ancestors that would be blocked, without breaking the page.

### Common Failure Patterns

- Adding the header only to the login page while leaving account settings frameable.
- Using a wildcard in the allowlist to "make the widget work."
- Forgetting that an AJAX endpoint can be called from a framed page even if its UI is hidden.
- Removing the header during a migration and forgetting to restore it.
- Testing only in one browser.

## References

- [Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Content Security Policy Level 3: frame-ancestors](https://www.w3.org/TR/CSP3/#directive-frame-ancestors) — World Wide Web Consortium. Accessed 2026-11-26.
- [X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Clickjacking](https://portswigger.net/web-security/clickjacking) — PortSwigger. Accessed 2026-11-26.
- [Sec-Fetch-Dest](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Dest) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
