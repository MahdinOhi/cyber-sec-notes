---
title: Local Storage and Session Storage
aliases:
  - Web Storage API
  - localStorage and sessionStorage
tags:
  - web-security
  - browser-security
  - storage
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Local Storage and Session Storage

> [!info]+ Key idea
>
> Local Storage and Session Storage are simple key-value stores in the browser. Local Storage persists across sessions and tabs. Session Storage is per tab and cleared when the tab closes. Both are readable by any script on the origin, so they are unsafe for secrets.

## 1. Introduction and Fundamentals

Web Storage is the simplest browser storage mechanism. It gives JavaScript a place to keep string key-value pairs. The Application Programming Interface (API, a set of programming interfaces provided by the browser) is small: `setItem`, `getItem`, `removeItem`, `clear`, `key`, and the `length` property. Values are strings; applications stringify objects before storing them.

Two objects provide storage. `localStorage` persists until explicitly cleared. It survives browser restarts and is shared across all tabs and windows for the same origin. `sessionStorage` lasts for the lifetime of the tab. It survives page reloads and navigation within the tab, but a new tab gets a fresh store, and closing the tab removes it.

Both are scoped to an origin, which is the scheme, host, and port combination. A page at `https://app.example.com` cannot read storage from `https://api.example.com`. This is a stricter boundary than cookies, which are scoped by domain and can reach subdomains.

Unlike cookies, Web Storage values are not sent automatically with requests. The browser does not attach them to HTTP messages. JavaScript must read the value and include it in a request explicitly. That property is useful for some designs and dangerous for others: it means a secret placed here is not protected from script.

> [!important]+ Never store secrets in Web Storage
>
> Any script running on the origin can read Local Storage and Session Storage. A single cross-site scripting flaw can steal everything stored there. Cookies with `HttpOnly` are the correct place for session identifiers.

A `storage` event fires in other documents of the same origin when a value changes. This lets tabs coordinate. The event does not fire in the document that made the change. Session Storage does not fire storage events across tabs because each tab has an independent store.

## 2. Technical Internals

### 2.1 The API in Practice

```javascript
localStorage.setItem('theme', 'dark');
const theme = localStorage.getItem('theme');
localStorage.removeItem('theme');

sessionStorage.setItem('wizard-step', '2');
const step = sessionStorage.getItem('wizard-step');
sessionStorage.clear();
```

Purpose: demonstrate the six basic operations. `setItem` stores a string under a key. `getItem` returns the string or `null`. `removeItem` deletes one key. `clear` removes all keys for that origin. Dependencies: a browser with the page open. Expected result: values persist in Local Storage across reloads and in Session Storage only within the tab. Verification: reload the page and observe the values. Common error: storing an object directly; it becomes the string `[object Object]`. Use `JSON.stringify` and `JSON.parse`.

### 2.2 Storage Events

```javascript
window.addEventListener('storage', (event) => {
  if (event.key === 'theme') {
    console.log('Theme changed to', event.newValue);
  }
});
```

Purpose: react to changes made in another tab. The event carries the key, old value, new value, and storage area URL. Dependencies: two tabs open on the same origin. Expected result: changing the key in one tab logs a message in the other. Verification: open two tabs and change the value. Common error: expecting the event in the same tab that changed the value.

```mermaid
flowchart TD
  TAB1["Tab one calls localStorage.setItem"] --> STORE["Origin storage area updates"]
  STORE --> TAB2["Tab two receives a storage event"]
  STORE --> TAB1SELF["Tab one receives no event"]
  SESSION["Tab one uses sessionStorage"] --> ISO["Value isolated to that tab"]
```

The diagram shows cross-tab behavior for Local Storage and isolation for Session Storage.

### 2.3 Storage Limits and Quotas

Browsers typically allow a few megabytes per origin, with the exact limit varying. Exceeding it throws a `QuotaExceededError`. Applications should catch this error and handle it gracefully. Storage can also be cleared by the user or evicted under pressure, so any value stored here is advisory.

Private browsing modes may give ephemeral storage that disappears when the session ends. Storage partitioning in modern browsers can give each top-level site a separate view of third-party storage, which affects embedded frames. This is covered in `[[Storage-Isolation]]`.

## 3. Security Analysis

The primary risk is script access. Web Storage has no equivalent of `HttpOnly`. Any injected script, malicious extension, or compromised dependency can read every value. Session tokens, access tokens, and personal data should not be stored there. Token storage options are compared in `[[Secure-Token-Storage]]`.

Cross-site scripting is the main exploitation path. An attacker who injects script can read Local Storage and send it to their own server. Even a strictly scoped CSP may not help if the injected code runs inside an approved script through a DOM sink, which Trusted Types addresses in `[[Trusted-Types-CSP]]`.

Web Storage does not create cross-site request forgery risk by itself, because values are not attached automatically. But if an application reads a token from Local Storage and places it in a header, cross-site scripting becomes the way to steal it.

Data in Local Storage is not encrypted by the browser. It lives on disk in a profile directory. Anyone with access to the device can read it. Session Storage is somewhat less exposed because it is tied to a tab, but it is still accessible to script.

Origin scoping protects against other sites, but not against subdomains that share the origin. Subdomains with different ports are different origins. A compromised page on the same origin has full access.

Detection of misuse includes static analysis of source code for `localStorage.setItem` calls with sensitive key names, and browser inspection of stored values. A security review should ask whether each stored value would be harmful if disclosed.

## 4. Practical Implementation

### 4.1 Safe and Unsafe Usage

Unsafe code stores a token in Local Storage.

```javascript
localStorage.setItem('access_token', response.access_token);
fetch('/api/me', {
  headers: { Authorization: 'Bearer ' + localStorage.getItem('access_token') }
});
```

Secure alternative keeps the token in server-set cookies and never exposes it to script.

```javascript
fetch('/api/me', { credentials: 'same-origin' });
```

Purpose: contrast token exposure with a cookie-based design. In the secure version the browser attaches an `HttpOnly` cookie automatically and JavaScript never sees the token. Cross-site request forgery defenses are still required and are described in `[[Browser-CSRF-Defenses]]`. Verification: inspect requests in developer tools and confirm no token appears in Local Storage.

### 4.2 Handling Quota Errors

```javascript
try {
  localStorage.setItem('draft', JSON.stringify(largeObject));
} catch (error) {
  if (error.name === 'QuotaExceededError') {
    console.warn('Storage full; keeping only a short draft');
    localStorage.setItem('draft', '');
  }
}
```

Purpose: handle a full storage area without breaking the application. `QuotaExceededError` is the standard error name. Dependencies: a browser with a small quota for testing. Expected result: the application continues and stores a smaller value. Verification: fill the storage in a lab and confirm the fallback runs. Common error: assuming writes always succeed.

### 4.3 Viewing Storage in Developer Tools

Open the Application tab and expand the Local Storage and Session Storage sections for the lab origin. Each key and value is visible. This demonstrates that anyone with script access or physical access to the profile can read the data. No external system is involved.

### 4.4 A Cross-Tab Synchronization Example

```javascript
function setPreference(name, value) {
  localStorage.setItem(name, JSON.stringify(value));
}

window.addEventListener('storage', (event) => {
  if (event.key === 'preference' && event.newValue) {
    applyPreference(JSON.parse(event.newValue));
  }
});
```

Purpose: synchronize a harmless preference across tabs. The stored value is non-sensitive. Dependencies: two tabs. Expected result: a change in one tab updates the other. Common error: storing sensitive values in the same mechanism.

## 5. Advanced Topics

### 5.1 Choosing the Right Storage Mechanism

Use Session Storage for transient per-tab state such as a multi-step form. Use Local Storage for harmless preferences that must survive restarts. Use IndexedDB for structured or large data, described in `[[IndexedDB]]`. Use Cache Storage for network responses used by service workers, described in `[[Cache-Storage]]`. Use cookies with `HttpOnly` for session identifiers.

### 5.2 Deployment by Architecture

A server-rendered application can keep most state on the server and use Session Storage only for interface state. A single-page application often uses Local Storage for caching non-sensitive data; it must ensure a token is not mixed in. A microfrontend architecture should namespace keys by team to avoid collisions, because all modules share one origin storage area.

### 5.3 Detection and Governance

Scan code for storage calls and classify each stored value. Alert when a key name suggests a credential. In the browser, inspect storage in a test account and confirm no token appears. Include storage review in the checklist for every release that adds client-side state.

### 5.4 Worked Example: A Draft Form

A form autosaves its contents to Session Storage so a reload does not lose progress. The data is non-sensitive. The team adds a cleanup step on successful submission. They also ensure that a session token is never placed in the same store. After a security review, the only stored values are form fields and a timestamp. This is an appropriate use because loss of the data is harmless and disclosure reveals nothing sensitive.

### 5.5 Storage Partitioning

Embedded third-party frames may see a partitioned view of Local Storage and IndexedDB keyed by top-level site. This limits cross-site tracking but also means an embedded widget cannot share storage across host sites. Design embedded components to treat each top-level site as a separate installation.

### 5.6 Detailed Decision Table

Use Session Storage when a value is needed only while a tab remains open, such as a multi-step form draft or a temporary filter setting. It disappears when the tab closes, which is a useful automatic cleanup. Use Local Storage when a harmless preference must survive a browser restart, such as a theme or language choice. Use neither when the value is sensitive or authoritative.

For an offline data set, use IndexedDB described in `[[IndexedDB]]`. For HTTP responses used by a service worker, use Cache Storage described in `[[Cache-Storage]]`. For a session credential, use an `HttpOnly` cookie described in `[[Cookie-Attributes]]`. Each mechanism exists for a different purpose, and choosing the wrong one usually creates either a security problem or a reliability problem.

### 5.7 Detailed Walkthrough of a Token Theft Path

An application stores an access token in Local Storage and attaches it to API requests from JavaScript. An attacker finds a DOM injection in a comment field that executes script in the page. The injected script reads `localStorage.getItem('access_token')` and sends it to an external host. The attacker then calls the API directly with the token. The token is valid until expiry, and the application has no way to distinguish the attacker from the user.

The fix has layers. Move the token into an `HttpOnly` cookie so script cannot read it, as described in `[[Secure-Token-Storage]]`. Add SameSite and CSRF defenses because the cookie is sent automatically. Add Trusted Types described in `[[Trusted-Types-CSP]]` so the DOM injection is blocked. Add a strict CSP described in `[[Strict-CSP]]` so injected script elements do not execute. Shorten token lifetime and add rotation. Each layer removes one part of the path.

### 5.8 Testing and Governance

Inspect storage in a test account after login and after using each feature. Confirm that no value resembles a token or credential. Add a static analysis rule that flags writes to storage APIs whose key name contains words such as token, secret, password, or session. Review the findings at each release. Document the purpose of every key in a small inventory so obsolete values are removed.

### 5.9 Browser Behavior Differences

Storage limits and eviction rules differ between browsers. Private browsing modes may make storage ephemeral. Third-party frames may see a partitioned view keyed by the top-level site. Applications must handle a missing key gracefully and rebuild from the server. Treat everything in client storage as advisory data that can disappear without warning.

### 5.10 Operational Details

Storage writes are synchronous from the application's perspective but the browser may perform disk work asynchronously. A rapid sequence of writes can block the main thread, so applications should batch updates. Serializing large objects on every keystroke is a common performance mistake. Debounce writes and store only what is needed.

Key naming matters in shared origins. Prefix keys with the module or team name so two components do not overwrite each other. Document the value type and version in a small schema note. When the format changes, migrate old values on read rather than discarding them silently.

### 5.11 Detailed Example of a Safe Preference Store

An application stores a theme and a language choice. Both are harmless. The code writes JSON with a version field and reads it with a validation check that falls back to defaults if the shape is unexpected. No token or identifier is included. A test opens two tabs and confirms that a theme change in one is reflected in the other through the storage event.

A separate multi-step form stores its draft in Session Storage. The draft contains only form fields the user typed. It is cleared on successful submission. When the tab closes, the browser removes it. A review confirms that neither store contains authentication data.

### 5.12 Incident Response

If a token is found in client storage during an incident, treat it as exposed. Revoke it server-side, not only by clearing the browser value. Identify how it was written and remove that code path. Review other storage keys for the same pattern. Add a regression test that logs in and asserts that no credential appears in any client store.

### 5.13 Summary

Web Storage is simple, fast, and completely readable by script on the origin. It is useful for harmless preferences and per-tab state. It is unsafe for credentials and authoritative data. Choose between Local and Session Storage based on the required lifetime, validate values on read, handle quota errors, and review stored keys regularly.

### 5.14 Detailed Comparison Table Expanded

Consider six axes when choosing a store: lifetime, tab sharing, script access, automatic transmission, capacity, and eviction risk. Local Storage scores persistent, shared, readable, not transmitted, small, and moderate. Session Storage scores per-tab, not shared, readable, not transmitted, small, and high. An `HttpOnly` cookie scores configurable, shared by scope, not readable, transmitted, tiny, and low. IndexedDB scores persistent, shared, readable, not transmitted, large, and moderate.

The right choice follows from the data. A theme preference is harmless and can use Local Storage. A wizard draft is per-tab and can use Session Storage. A session identifier needs transport and script protection, so it uses a cookie. A large offline dataset uses IndexedDB.

### 5.15 Detailed Governance Example

A team lists every key used by Local Storage and Session Storage in a small document. Each entry has the key name, the value type, the writer, the reader, and the consequence of disclosure. The review finds one key holding a user email for personalization. The team decides the disclosure consequence is acceptable because the email is already displayed on the page, but they remove it from storage anyway to reduce profiling surface. The document is reviewed quarterly.

### 5.16 Final Review Sequence

Open a test account in a browser and enumerate Local Storage and Session Storage. For each key, identify the writer and the consequence of disclosure. Confirm no token or credential appears. Confirm that a reload preserves what should persist and clears what should not. Confirm a second tab sees the expected Local Storage values and not the Session Storage values. Record the results in the storage inventory.

### 5.17 Final Design Note

Web Storage is convenient precisely because it is simple and visible to script. That same simplicity is why it cannot protect secrets. Use it for preferences and transient state, and let cookies with `HttpOnly` carry credentials. A design that treats client storage as a cache rather than a vault avoids most of the security problems in this note.

### 5.18 Detailed Scenario: A Cross-Tab Preference

A user changes the language in one tab. The page writes the new value to Local Storage. A storage event fires in every other tab on the origin, and each updates its interface. The event does not fire in the tab that made the change, so that tab updates directly. The value is a harmless enum with a validation check on read. A test with two tabs confirms the behavior. This is an appropriate use of Local Storage because disclosure of the value has no security consequence.

### 5.19 Detailed Scenario: A Forgotten Token

A developer stores an access token in Local Storage during a feature branch. A security review reads every key in a test account and finds it. The token is revoked server-side, the code is changed to use an `HttpOnly` cookie, and a test is added that fails if any key name contains the word token. The old value is removed on the next application start. The incident is recorded so the same pattern is recognized in future reviews.

## 6. Common Mistakes and Misconceptions

Assuming Local Storage is private because it is not sent in requests is wrong. Script on the origin can read it.

Storing JWTs there is a common and dangerous pattern.

Expecting Session Storage to be shared across tabs is wrong. Each tab has its own.

Assuming writes always succeed ignores quota errors.

Treating storage as a secure session mechanism ignores the lack of HttpOnly.

## 7. Summary

Local Storage persists per origin across tabs and restarts. Session Storage is isolated per tab and cleared when the tab closes. Both are string key-value stores with a small API and no automatic network transmission. Their defining weakness is that any script on the origin can read them, so they must not hold secrets. Use cookies with `HttpOnly` for sessions and IndexedDB for structured data. The next note covers IndexedDB.

## References

- [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [HTML Living Standard: Web Storage](https://html.spec.whatwg.org/multipage/webstorage.html) — WHATWG. Accessed 2026-11-26.
- [Using the Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Storage Access API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
