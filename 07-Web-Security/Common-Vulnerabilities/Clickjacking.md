---
title: Clickjacking
aliases:
  - UI Redress Attack
  - Framejacking
tags:
  - web-security
  - browser
  - ui
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Clickjacking

> [!info]+ Key idea
>
> Clickjacking tricks a user into clicking something different from what they see by overlaying a transparent frame from another site. The browser sends the click to the hidden page, which may perform a sensitive action. The main defences are frame-busting scripts and the `Content-Security-Policy` `frame-ancestors` directive.

## 1. Definition and purpose

Clickjacking, also called user interface redress, places a target page inside an invisible or disguised iframe on an attacker-controlled page. The victim sees harmless content and clicks. The click lands on the hidden page at a position that triggers an action, such as changing a setting or granting permission.

The attack relies on the browser allowing one site to frame another. Same-origin policy (a browser rule that limits how documents from different origins interact) prevents the attacker from reading the framed page, but it does not prevent framing or clicks.

> [!note+] Related browser controls
>
>Same-origin policy and CORS are covered in `06-Browser-Security/` and introduced in `Web-Fundamentals/Same-Origin-Policy-Overview.md`. Content Security Policy is covered in `Web-Fundamentals/Content-Security-Policy-Overview.md`.

### Why it matters

A click can grant permissions, submit a form, or follow a link. If the victim is logged into the target site, the click carries their session cookie. The attacker never needs the password.

## 2. Fundamentals: how the overlay works

An attacker page loads the target in an iframe with zero opacity and positions it under the cursor over a decoy button. The victim clicks the decoy. The browser delivers the click to the iframe.

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The target page may be framed unless it sends a header that forbids framing. The attacker controls the outer page, so they can position elements precisely.

```mermaid
flowchart TD
  A["Victim visits attacker page"] --> B["Page loads target in transparent iframe"]
  B --> C["Victim sees decoy interface"]
  C --> D["Victim clicks decoy"]
  D --> E["Click reaches hidden target page"]
  E --> F["Sensitive action performed"]
```

The diagram shows that the victim's browser performs the action with the victim's credentials. The server sees a normal authenticated request.

## 3. Technical internals: variants

### Classic transparent overlay

The iframe has `opacity: 0` and covers the decoy. A click at the visible button lands on the hidden page.

### Crop and crop-drag

The attacker shows only part of the target interface, such as a single button, and disguises it as something else.

### Cursorjacking

The attacker changes the apparent cursor position so the user thinks they are clicking elsewhere.

### Drag-and-drop abuse

The victim drags an element into a hidden target area. This can be used to move files into an upload widget.

### Double-click and tab-focus tricks

The attacker manipulates focus and timing to perform several actions after one user gesture.

### Frame busting bypasses

Older applications use JavaScript to break out of frames. Attackers can defeat some frame-busting code with sandbox attributes or by overriding functions. Header-based controls are stronger.

## 4. Root cause and affected components

The root cause is allowing a sensitive page to be embedded in a frame controlled by another origin. The browser follows the page's headers; if none forbid framing, it allows it.

Affected components:

- Response headers for every page, especially account and admin pages.
- Frame-busting JavaScript, which is a secondary measure.
- Sensitive actions reachable by a single click.
- Applications that rely only on user confirmation dialogs.

## 5. Prerequisites and impact

The attacker needs the victim to visit a malicious page while logged into the target. No special permissions are required. Many browsers now warn about or block some framing, but not all cases.

Impact includes unwanted state changes: enabling a feature, changing an email address, approving a request, or following a link that leaks a token. Combined with other flaws, it can support account takeover.

## 6. Request and response flow

An illustrative attacker page structure:

```html
<!-- Illustrative lab page; no working overlay payload. -->
<div id="decoy">Click to claim your reward</div>
<iframe id="target" src="http://127.0.0.1:3000/settings"></iframe>
```

An illustrative protective response header:

```http
HTTP/1.1 200 OK
Content-Security-Policy: frame-ancestors 'none'
X-Frame-Options: DENY
```

These examples are illustrative and use a lab host.

## 7. Detection

Testing in an authorized lab:

1. Create a local page that embeds the target in an iframe.
2. Confirm the browser refuses to render it when protections are active.
3. Inspect response headers for `Content-Security-Policy` with `frame-ancestors` and for `X-Frame-Options`.
4. Confirm the header appears on every sensitive page, not just the home page.
5. Try framing from a same-origin page to ensure legitimate features still work.
6. Check that important actions require a fresh confirmation that cannot be predicted.

Illustrative header check:

```bash
curl -s -I http://127.0.0.1:3000/settings | grep -i -E 'frame-ancestors|x-frame-options'
```

Both headers should appear. This targets only the lab host.

## 8. Prevention and mitigation

### Prevention

- Send `Content-Security-Policy: frame-ancestors 'none'` on sensitive pages.
- Use `frame-ancestors 'self'` when framing by your own origin is required.
- Send `X-Frame-Options: DENY` for older browsers that do not support `frame-ancestors`.
- Keep frame-busting JavaScript as a secondary measure, not the main control.
- Require a fresh, unpredictable confirmation for sensitive actions.
- Add step-up authentication for high-impact changes.
- Include header checks in continuous integration.

### Mitigation

If clickjacking is found, add the headers at the edge or application framework so all responses inherit them, then review the affected action for unintended changes.

## 9. Practical implementation

### Vulnerable Express.js response

```javascript
// VULNERABLE - lab demonstration only.
app.get("/settings", requireAuth, (req, res) => {
  res.send(renderSettings(req.user));       // no framing protection
});
```

### Corrected Express.js response

```javascript
// CORRECTED - frame protection for all routes.
app.use((req, res, next) => {
  res.set("Content-Security-Policy", "frame-ancestors 'none'");
  res.set("X-Frame-Options", "DENY");
  next();
});

app.get("/settings", requireAuth, (req, res) => {
  res.send(renderSettings(req.user));
});
```

Setting headers in middleware applies them to every response. Avoid duplicate header definitions, because two conflicting CSP headers can cause unpredictable behaviour.

### Vulnerable Django settings

```python
# VULNERABLE - lab demonstration only.
# No XFrameOptionsMiddleware and no CSP header.
MIDDLEWARE = ["django.middleware.common.CommonMiddleware"]
```

### Corrected Django settings

```python
# CORRECTED - enable frame protection middleware.
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
    "django.middleware.common.CommonMiddleware",
]
X_FRAME_OPTIONS = "DENY"
```

Django's `XFrameOptionsMiddleware` adds the header. For modern browsers, add a Content Security Policy with `frame-ancestors`. A Django CSP package can set it centrally, or a reverse proxy can add the header.

### Content Security Policy header

```http
Content-Security-Policy: frame-ancestors 'self'
```

This permits framing only by pages from the same origin. Use `'none'` when no framing is needed. Note that the older `frame-ancestors` relative `frame-src` directive does not provide the same protection.

## 10. Testing method

1. Start the local app and a second local page that embeds it.
2. Load the attacker page and confirm the target does not render.
3. Inspect headers with `curl -I`.
4. Confirm both modern and legacy headers are present.
5. Confirm same-origin features that legitimately use frames still work with `'self'`.
6. Confirm sensitive actions require a fresh confirmation step.
7. Add header assertions to continuous integration.

Illustrative framing page:

```html
<!-- Illustrative lab page. -->
<!doctype html>
<html>
<body>
  <iframe src="http://127.0.0.1:3000/settings"></iframe>
</body>
</html>
```

The browser should refuse to display the framed page when protections are active.

## 11. Advanced considerations

Content Security Policy is the modern control. `frame-ancestors` replaces `X-Frame-Options` and supports a list of allowed origins. When both are present, modern browsers prefer the CSP directive. Keep `X-Frame-Options` for older clients.

Legitimate framing occurs in embedded analytics, payment widgets, and single sign-on flows. Use an explicit allowlist of origins instead of `'none'` in those cases, and keep the list short.

Clickjacking defences do not stop all interface confusion. Social engineering, fake dialogs, and browser extensions can still mislead users. Combine framing controls with careful design of sensitive actions.

> [!important]+ Key takeaway
>
>Clickjacking turns an innocent click into a privileged action. Send `frame-ancestors` in a Content Security Policy and `X-Frame-Options` for older browsers on every page. Add fresh confirmation for sensitive actions.

## 12. Summary

Clickjacking overlays a hidden framed page so a user's click performs an unintended action. The root cause is allowing cross-origin framing of sensitive pages. Detect with a local framing page and header checks. Prevent with `frame-ancestors`, `X-Frame-Options`, confirmation steps, and step-up authentication. Test in a lab only.

## Background and browser framing model

Browsers allow one site to embed another in an iframe. Same-origin policy prevents the outer page from reading the inner document, but it does not prevent framing or the delivery of clicks. Clickjacking exploits this gap. The attacker controls the outer page and can place the inner page in a position that makes a click land on a sensitive control.

The attack was demonstrated in the mid-2000s and has appeared in many forms since. Early defences used JavaScript frame busting. Attackers found bypasses using sandbox attributes and script overrides. Header-based controls proved stronger because the browser enforces them before rendering.

Modern browsers support the Content Security Policy `frame-ancestors` directive. It replaces X-Frame-Options and allows a list of permitted parents. X-Frame-Options remains useful for older clients. Reference `Web-Fundamentals/Content-Security-Policy-Overview.md` in this vault for the wider policy model.

## Worked example in a local lab

A lab page has a settings form with a single toggle. A student creates a second local page that embeds it in an iframe and positions a decoy button over the toggle. With no protection the click changes the setting. After adding `frame-ancestors 'none'` and `X-Frame-Options: DENY`, the browser refuses to render the framed page.

The student then changes the policy to `'self'` and confirms that a same-origin framing feature still works while the external page remains blocked.

Illustrative framing page:

```html
<!-- Illustrative lab page only. -->
<!doctype html>
<html><body><iframe src="http://127.0.0.1:3000/settings"></iframe></body></html>
```

This is a local test, not a payload for a real system.

## Variants and defences

Classic overlay uses zero opacity. Crop attacks show only part of the target. Drag-and-drop attacks move data into a hidden upload area. Cursor tricks change the apparent pointer location. Each variant still depends on framing, so the header defence holds across them.

A second defence is a fresh confirmation for sensitive actions. If a change requires a dialog with a value the attacker cannot predict, a single misplaced click is not enough. Step-up authentication adds a similar barrier for high-impact changes.

Frame busting scripts can be kept as a secondary measure. They should not be the primary control because attackers can sometimes defeat them.

## Comparison with related browser attacks

| Attack | Mechanism | Main defence |
|---|---|---|
| Clickjacking | Hidden framing | frame-ancestors |
| Cross-site scripting | Injected script | Encoding and CSP |
| Cross-site request forgery | Automatic cookies | SameSite and tokens |
| Open redirect | Destination control | Allowlist |

These attacks can combine. A script injection flaw may bypass a frame-busting script; a redirect may land the user on a framing page.

## Common mistakes and misconceptions

- Setting X-Frame-Options only on the home page.
- Using frame busting as the only control.
- Confusing `frame-src` with `frame-ancestors`.
- Allowing any origin to frame because of a single integration.
- Forgetting that API responses can also be framed by a browser.
- Believing same-origin policy prevents the click.

## Defence in depth checklist

1. Send `Content-Security-Policy: frame-ancestors 'none'` on all pages.
2. Use `'self'` only when same-origin framing is required.
3. Send `X-Frame-Options: DENY` for older browsers.
4. Apply headers in one central location.
5. Require fresh confirmation for sensitive actions.
6. Add step-up for high-impact changes.
7. Test framing from another local origin.
8. Verify headers in continuous integration.

## Deployment and operational notes

Apply framing headers at one central location so every response inherits them. A page that forgets the header becomes an entry point. Verify with a request to several different paths, not only the home page.

Some integrations require framing. Use an explicit origin list rather than a wildcard. Keep the list short and review it when a partner integration ends.

A fresh confirmation protects against a single misplaced click. Use a value the attacker cannot predict and a short lifetime. Step-up authentication adds a stronger barrier for high-impact changes.

## Trade-offs and residual risk

`frame-ancestors` is the modern control; X-Frame-Options supports older browsers. Sending both is safe when they agree. Avoid two conflicting Content-Security-Policy headers, because behaviour becomes unpredictable.

Legitimate same-origin frames still work with `'self'`. Use `'none'` when the application has no such feature. Document the choice.

## Worked observation

Create a local page that embeds the target in an iframe. With no protection the page renders and a click reaches the target. After adding the headers the browser refuses to render it. Change the policy to `'self'` and confirm a same-origin frame works while the external page remains blocked.

## Review checklist

1. Send frame-ancestors on all pages.
2. Use 'self' only when needed.
3. Send X-Frame-Options for older browsers.
4. Apply headers centrally.
5. Require fresh confirmation for sensitive actions.
6. Add step-up for high-impact changes.
7. Test framing from another local origin.

## Detailed review notes

Clickjacking works because the browser allows one site to embed another, and because a click delivered to an embedded document is a genuine click. Same-origin policy prevents the outer page from reading the inner document, but it does not prevent framing and it does not stop the click. The attacker therefore does not need to break any browser security boundary. They only need to arrange the page so the user clicks the wrong thing.

The classic arrangement places a transparent frame over a decoy. The user sees a harmless button and clicks it. The click lands on a control in the hidden frame, such as a toggle or a confirmation button. Because the browser sends the user's cookies with the framed request, the action is performed with the user's full authority. Variants include showing only part of the target interface, dragging data into a hidden area, and manipulating the apparent cursor position. All of them depend on the ability to frame the target.

The modern defence is a response header. Content Security Policy with the frame-ancestors directive tells the browser which origins may embed the page. A value of none forbids all framing. A value of self permits same-origin framing. X-Frame-Options provides a similar control for older browsers that do not understand frame-ancestors. Sending both is safe as long as they agree.

Apply the headers at one central point. A header added only to the home page leaves every other page available for framing. A settings page or a confirmation dialog is a more valuable target than the home page anyway. A release check that requests several paths and inspects headers catches omissions.

Some applications need legitimate framing. An analytics dashboard, a payment widget, or an embedded editor may rely on it. Use an explicit list of allowed origins instead of a wildcard, and remove origins when integrations end. An allowlist that grows without review eventually defeats the control.

A second defence is a fresh confirmation for sensitive actions. A dialog that contains a value the attacker cannot predict prevents a single misplaced click from changing state. Step-up authentication adds an even stronger barrier for high-impact actions such as changing an email address. These controls remain useful even when framing is correctly blocked.

Frame-busting scripts can be kept as a secondary measure, but they should never be the primary defence. Attackers have found ways to defeat them using sandbox attributes and script overrides. A browser-enforced header is reliable because the browser applies it before the page is rendered.

## Detailed review notes

The attack depends entirely on the ability to frame the target. Same-origin policy limits what the outer page can read from the framed document, but it does not stop the frame from loading or the click from being delivered. This is why a browser security boundary that developers assume is protective does not help here. The defence has to come from the target application telling the browser that framing is not allowed.

Origin validation is done by the browser when it reads the response header. Content Security Policy with frame-ancestors is the modern mechanism. A value of none denies all framing. A value of self allows pages from the same origin. A list of origins permits specific partners. X-Frame-Options covers older browsers with DENY and SAMEORIGIN values. Keeping both headers consistent avoids conflicting behaviour.

Apply the headers centrally. A check that looks only at the home page misses the pages that matter most, such as settings, approval, and confirmation screens. A release assertion that requests several paths and verifies the headers is a small addition with a large payoff.

Legitimate framing needs an explicit allowlist. Integrations end, and origins should be removed when they do. A wildcard or a growing list eventually permits the attacker's page as well. Record why each origin is allowed so the list can be pruned.

A fresh confirmation adds a second layer. If a sensitive action requires a dialog containing a value the attacker cannot predict, a single misplaced click cannot complete it. Step-up authentication raises the bar further for high-impact changes such as modifying contact details.

Frame-busting JavaScript is useful only as a secondary measure. Attackers have found ways to defeat common scripts using sandbox attributes and by overriding functions before they run. A browser-enforced header is reliable because it is applied before the document renders.

Test with a local page that embeds the target. Confirm the frame is refused when the policy is none. Change the policy to self and confirm a same-origin feature still works while the external page remains blocked. This verifies both security and usability.

## References

- [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: CSP frame-ancestors directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) — Mozilla. Accessed 2026-11-26.
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — IETF. Accessed 2026-11-26.
- [Django XFrameOptionsMiddleware documentation](https://docs.djangoproject.com/en/5.2/ref/middleware/#django.middleware.clickjacking.XFrameOptionsMiddleware) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Express.js res.set documentation](https://expressjs.com/en/api.html#res.set) — Express.js project. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Clickjacking](https://portswigger.net/web-security/clickjacking) — PortSwigger. Accessed 2026-11-26.
