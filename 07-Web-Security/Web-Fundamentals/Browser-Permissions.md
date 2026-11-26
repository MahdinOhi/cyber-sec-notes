---
title: Browser Permissions
aliases:
  - Web Permissions
  - Browser Permission Model
tags:
  - web-security
  - web-fundamentals
  - browser
  - permissions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Permissions

> [!info]+ Key idea
>
> Browser permissions are explicit grants that let a site use powerful features such as the camera, microphone, location, notifications, or clipboard. The browser prompts the user and remembers the decision per origin. A permission grant raises the impact of script execution, so sites should request only what they need and at the right moment.

## 1. Introduction and Fundamentals

Web pages cannot normally access the camera, microphone, or location. These are sensitive capabilities controlled by the operating system. Browsers expose them through APIs that require user consent. The user sees a prompt and chooses whether to allow the request.

The decision is stored per origin. A grant for `https://app.example.com` does not apply to another origin. The user can revoke a permission through browser settings. Some permissions require a secure context, which usually means HTTPS or localhost.

Permissions matter for security because they change what injected script can do. A cross-site scripting flaw on a page with camera permission may allow an attacker to activate the camera. Reducing standing grants reduces the value of such a flaw.

Key terms include permission (an explicit grant for a capability), prompt (the dialog asking the user), secure context (a context where powerful APIs are allowed, usually HTTPS), origin (scheme, host, and port), and permission policy (a mechanism that restricts which origins may use a feature).

## 2. The Permission Model

The following diagram shows the decision path.

```mermaid
flowchart TD
  A["Site calls a permission API"] --> B{"Secure context?"}
  B -->|"No"| C["Request denied"]
  B -->|"Yes"| D{"Permission already granted?"}
  D -->|"Yes"| E["API proceeds"]
  D -->|"No"| F["Browser shows prompt"]
  F --> G{"User allows?"}
  G -->|"Yes"| E
  G -->|"No"| C
```

In the diagram, the browser first checks that the context is secure. It then checks for a stored decision. Without one, it prompts the user. If permission is denied, the API cannot proceed.

### 2.1 Common Permissions

Camera and microphone access support video calls. Geolocation provides the device location. Notifications allow a site to display system notifications. Clipboard access lets a site read or write clipboard content. Fullscreen and pointer lock change how the page uses the display. USB and Bluetooth access support device communication.

### 2.2 Secure Contexts

Powerful APIs require a trustworthy origin. HTTPS satisfies this. Localhost is treated as trustworthy for development. An HTTP site on a public network cannot use most powerful features. This is another reason HTTPS is a baseline.

### 2.3 Persistence and Revocation

Browsers remember grants. A user who allows location once may not be asked again. Users should review permissions periodically. Applications should handle revocation gracefully, because a previously granted API may start failing.

### 2.4 Permission Policy

A Permissions Policy header lets a site restrict which origins may use a feature, including in embedded frames. It prevents a third-party iframe from silently gaining access to capabilities the top-level site did not intend to grant.

## 3. Technical Internals

### 3.1 The Permissions API

The Permissions API lets script query the status of a permission without triggering a prompt. A site can check whether a permission is granted, denied, or needs a prompt. This supports good user experience.

### 3.2 Prompts Are User-Driven

Browsers generally require a user gesture before showing some prompts. A call on page load may be ignored. This reduces unsolicited permission requests and helps users stay in control.

### 3.3 Origins and Embedding

A permission grant belongs to the origin that requested it. An iframe from a different origin requests its own permission. Permissions Policy can block that request before the prompt appears.

### 3.4 Permission and Storage

Permission decisions are stored by the browser profile. They are not part of application data. Clearing site data may or may not clear them depending on the browser.

## 4. Security Analysis

### 4.1 Threat Model

The attacker aims to obtain a permission grant for their origin or abuse a grant already given to a legitimate origin. They may use deceptive prompts, embed a third-party frame, or exploit script injection on a trusted site.

### 4.2 Common Vulnerabilities

Requesting permissions on page load trains users to accept without reading. Requesting more permissions than needed increases impact. Allowing third-party frames to use powerful APIs expands the trust boundary. Failing to handle denial can break the application or push users toward unsafe settings.

### 4.3 Detection and Prevention

Detection reviews API usage in source code and inspects permission state in browser settings. Prevention requests the minimum set, ties requests to user actions, sets a restrictive Permissions Policy, and documents why each permission is needed.

## 5. Practical Implementation

### 5.1 Requesting Location Responsibly

```javascript
async function locate() {
  if (!navigator.geolocation) return;
  const status = await navigator.permissions.query({ name: 'geolocation' });
  if (status.state === 'denied') return showMessage('location unavailable');
  navigator.geolocation.getCurrentPosition(showPosition, showError);
}
```

Purpose: check permission state before requesting location. `navigator.permissions.query` returns a status object. A denied state avoids a prompt that cannot succeed. Dependencies: a browser with the Permissions API and a secure context. Expected behavior: the prompt appears only when appropriate. Security implication: a clear user action should trigger this function. Verification: deny permission in settings and confirm the message appears.

### 5.2 Requesting Camera Only When Needed

```javascript
async function startCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
    videoElement.srcObject = stream;
  } catch (error) {
    console.error('camera unavailable', error.name);
  }
}
```

Purpose: request camera access from a user-triggered function. `getUserMedia` triggers the prompt. `audio: false` avoids requesting the microphone unnecessarily. Dependencies: a secure context and a camera device in the lab. Expected behavior: the user sees a prompt when clicking a button. Security implication: do not request audio when the feature needs only video. Verification: confirm no prompt appears on page load.

### 5.3 A Restrictive Permissions Policy

```http
Permissions-Policy: geolocation=(), camera=(), microphone=(), fullscreen=(self)
```

Purpose: disable sensitive features for the document and all frames. Empty parentheses deny the feature. `fullscreen=(self)` allows only the top-level origin. Dependencies: a server that sends the header. Expected behavior: a frame requesting the camera is blocked before prompting. Verification: embed a test frame and inspect console warnings.

### 5.4 A Vulnerable and Secure Request Timing

The vulnerable example requests on load.

```javascript
navigator.mediaDevices.getUserMedia({ video: true, audio: true });
```

The secure example requests from a click handler with minimal capabilities.

```javascript
button.addEventListener('click', () => {
  navigator.mediaDevices.getUserMedia({ video: true, audio: false });
});
```

Purpose: reduce standing grants and avoid surprising prompts. Dependencies: a secure context. Expected behavior: no request occurs until the user clicks. Security implication: a grant obtained through a confusing prompt can be abused by injected script. Verification: load the page and confirm no prompt appears.

## 6. Advanced Topics

### 6.1 Permission Delegation to Frames

Permissions Policy can delegate a capability to specific origins. This is useful when a payment provider frame needs a feature. Delegation should be narrow and time-limited where possible.

### 6.2 Clipboard Security

Clipboard write access is often allowed after a user gesture. Clipboard read access is more restricted because it can expose copied secrets. Applications should avoid reading the clipboard unless the user explicitly asks.

### 6.3 Permissions and Incidents

After an XSS incident, review which permissions were granted to the affected origin. A grant may have been abused even if the injected script was short-lived. Users may need to revoke permissions and rotate related credentials.

## 7. Common Mistakes and Misconceptions

Believing permissions apply to all origins is wrong. They are per origin.

Requesting everything at startup increases risk and annoys users.

Assuming an HTTP page can use powerful APIs is incorrect in modern browsers.

Ignoring third-party frames leaves a delegation gap.

Treating a denial as permanent is wrong; users can change decisions.

## 8. Worked Example: Reviewing a Video Call Page

### 8.1 The Review

| Feature | Needed | Request method | Policy |
|---|---|---|---|
| Camera | Yes | Click handler | camera=(self) |
| Microphone | Yes | Same click | microphone=(self) |
| Location | No | None | geolocation=() |
| Notifications | Optional | Settings action | notifications=(self) |

### 8.2 The Secure Header

```http
Permissions-Policy: geolocation=(), camera=(self), microphone=(self), payment=()
```

Purpose: allow camera and microphone only for the site's own origin while denying other features. Dependencies: a server that sends the header. Expected behavior: embedded third parties cannot use those capabilities. Verification: check console warnings for blocked frames.

### 8.3 Checklist

- Is each permission necessary?
- Is the request tied to a user action?
- Is the context secure?
- Is a Permissions Policy present?
- Is denial handled gracefully?
- Are grants reviewed after incidents?

> [!important+] A permission is a standing capability
>
> Once granted, it remains available to script in that origin. Treat every grant as increasing the impact of future script flaws.

## 9. Applied Permission Review

### 9.1 Checking Status

```javascript
const names = ['geolocation', 'camera', 'microphone', 'notifications'];

async function statuses() {
  for (const name of names) {
    try {
      const result = await navigator.permissions.query({ name });
      console.log(name, result.state);
    } catch (error) {
      console.log(name, 'unsupported');
    }
  }
}
statuses();
```

Purpose: query the state of several permissions without prompting. `navigator.permissions.query` returns granted, denied, or prompt. Dependencies: a browser with the Permissions API. Expected output is illustrative states. Security implication: a granted permission is available to any script in the origin. Verification: change a permission in settings and re-run.

### 9.2 Permission by Feature

| Feature | Typical trigger | Risk if granted |
|---|---|---|
| Camera | getUserMedia | Visual surveillance through page script |
| Microphone | getUserMedia | Audio capture |
| Geolocation | getCurrentPosition | Location disclosure |
| Notifications | requestPermission | Deceptive messages |
| Clipboard read | readText | Theft of copied secrets |

### 9.3 User Gesture Requirement

Browsers often require a user gesture before a permission prompt. A click or key press establishes the gesture. Code that requests permission during page load may be ignored. This is a usability rule with a security benefit: it prevents silent capability requests.

### 9.4 Handling Denial

```javascript
navigator.geolocation.getCurrentPosition(
  position => console.log(position.coords.latitude),
  error => {
    if (error.code === error.PERMISSION_DENIED) {
      showMessage('Location is off. You can enable it in browser settings.');
    }
  }
);
```

Purpose: handle a denied permission gracefully. The error callback checks the code and shows a clear message. Dependencies: a browser. Expected behavior: no crash and a helpful message. Security implication: applications should not pressure users into changing browser settings. Verification: deny the permission and confirm the message.

### 9.5 Permissions and Third-Party Frames

A frame from another origin requests its own permissions. A Permissions Policy header can block the request before the user sees a prompt. Review every embedded third party and grant only what the integration truly needs.

> [!note+] A granted permission persists
>
> Unlike a one-time file dialog, a camera or location grant remains available. Review and revoke grants periodically.

## 10. Cross-Cutting Considerations

### 10.1 Permissions Raise the Stakes of XSS

A permission grant is available to every script in the origin. If injected script runs on a page that has camera access, the attacker may be able to use it. This is why permission review belongs in incident response. After an XSS finding, check which permissions the affected origin held and whether they were used.

### 10.2 User Consent Quality

A prompt that appears without context trains users to click allow. A good request explains what the feature does and why it is needed. Request at the moment of use, not at page load. If the user denies, the application should continue to work with reduced functionality rather than repeatedly prompting.

### 10.3 Secure Context Requirement

Powerful APIs require a secure context. HTTPS and localhost qualify. A mixed-content page may lose the secure context and fail to use a permission. This is another practical reason to eliminate mixed content. It also means that an HTTP deployment cannot rely on powerful APIs even if users grant them.

### 10.4 Enterprise and Kiosk Settings

Some deployments pre-grant permissions through policy, such as a kiosk that needs a camera. This removes the user's consent step, so the organization assumes responsibility for the grant. Restrict such policies to dedicated devices and document the rationale.

### 10.5 Review Checklist

- Is each requested permission necessary?
- Is the request tied to a user action?
- Is the page a secure context?
- Is a Permissions Policy present?
- Are third-party frames denied sensitive features?
- Are grants reviewed after incidents?

| Permission | Standing exposure |
|---|---|
| Camera and microphone | Continuous device access while granted |
| Geolocation | Location on request |
| Notifications | Ability to display messages |
| Clipboard read | Access to copied data |

> [!note+] Denial is a valid state
>
> Design the application so that refusing a permission does not break core functionality.

### 10.6 Worked Scenario: Adding a Video Feature

A support application wants to let agents show their camera during a call. The team plans the permission flow as follows.

1. Add a button labelled "Start camera" so the request has a clear user gesture.
2. Check permission state first and show an explanation if it is denied.
3. Request video only, because audio is not needed.
4. Set a Permissions Policy that grants camera to the site alone and denies it to all frames.
5. Stop the media tracks when the call ends so the camera indicator turns off.
6. After any XSS incident, review the camera grant and revoke it if it was not expected.

```javascript
function stopCamera(stream) {
  stream.getTracks().forEach(track => track.stop());
}
```

Purpose: release device resources when the feature ends. `getTracks` returns the tracks in the stream and `stop` releases each one. Dependencies: a browser with a granted camera permission. Expected behavior: the camera indicator turns off. Security implication: leaving tracks open keeps the device active longer than the user expects. Verification: confirm the indicator changes after the call ends.

### 10.7 Lessons from the Scenario

The scenario shows that permission management continues after the grant. Stopping tracks, handling revocation, and reviewing grants after incidents are all part of responsible use. A permission is a capability that remains available to script, so it should be treated as part of the application's security state.

Review permission usage during every feature release, because a new code path may request a capability the design did not intend. A short grep for permission API calls in each release is enough to reveal surprises. Pair that check with a review of browser-side grants so that capabilities no longer needed are revoked rather than left available to any future script in the origin.

## 11. Summary

Browser permissions gate powerful features such as camera, microphone, location, and notifications. They require a secure context and are stored per origin. Requests should be minimal and tied to user actions. Permissions Policy restricts which origins, including frames, may use a feature. Grants increase the impact of script injection.

## References

- [MDN: Permissions API](https://developer.mozilla.org/en-US/docs/Web/API/Permissions_API) — Mozilla. Accessed 2026-11-26.
- [Permissions Policy specification](https://w3c.github.io/webappsec-permissions-policy/) — W3C Web Application Security Working Group. Accessed 2026-11-26.
- [MDN: getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) — Mozilla. Accessed 2026-11-26.
- [OWASP Browser Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Browser_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
