---
title: Browser Storage Lab
aliases:
  - Web Storage Inspection Lab
tags:
  - web-security
  - practical-lab
  - storage
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Storage Lab

> [!info]+ Key idea
>
> Browsers offer several storage APIs: cookies, localStorage, sessionStorage, IndexedDB, Cache Storage, and service worker registrations. Each has different scope and lifetime. In this lab you write dummy data to each one and inspect where it lives.

## Title

Browser Storage Lab. A local comparison of browser storage mechanisms and their security boundaries.

## Objective

You will store dummy values in cookies, localStorage, sessionStorage, and IndexedDB from a page on `127.0.0.1`. You will inspect each store in browser devtools. You will close the tab and observe which values survive. You will explain why secrets should not be stored in long-lived browser storage.

## Difficulty

Beginner to intermediate.

## Learning Outcomes

After finishing this lab, you can:

1. Write and read values in localStorage and sessionStorage.
2. Store a record in IndexedDB.
3. Compare the lifetime and scope of at least four storage mechanisms.
4. Explain why `document.cookie` cannot read an HttpOnly cookie.
5. Explain why tokens in localStorage are exposed to XSS.
6. Clear each store using devtools and script.

## Prerequisites

- Python 3.11 or newer.
- A browser with Application and Console developer tools.
- Basic JavaScript knowledge.
- Completion of [[Cookie-Inspection-Lab]] is helpful.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Serves the local lab page. |
| Browser devtools | Inspects and clears storage. |
| Text editor | Edits the lab page. |

## Software Versions

Use Python 3.11 and a current browser. No third-party packages are needed.

```bash
python --version
```

This command prints the Python version. Record your browser name and version in your notes too.

## Lab Architecture

One local page writes to several browser stores. Each store has a different lifetime and scope. Devtools shows all of them in one panel.

```mermaid
flowchart LR
  P["Local lab page 127.0.0.1 8093"] --> LS["localStorage"]
  P --> SS["sessionStorage"]
  P --> ID["IndexedDB"]
  P --> CK["Cookies"]
  LS --> D["Devtools Application panel"]
  SS --> D
  ID --> D
  CK --> D
```

The page is the only writer. Devtools is the observer. No server-side database is involved, so all data is dummy and local.

## Environment Setup

```html
<!-- storage.html - serve from 127.0.0.1:8093 -->
<!doctype html>
<html><body>
<h1>Browser storage lab</h1>
<pre id="out"></pre>
<script>
  // localStorage persists across tabs and restarts until cleared.
  localStorage.setItem("lab.local", "dummy-local");

  // sessionStorage lasts for the tab session only.
  sessionStorage.setItem("lab.session", "dummy-session");

  // A cookie created from script is readable and not HttpOnly.
  document.cookie = "lab.cookie=dummy-cookie; Path=/; SameSite=Lax";

  // IndexedDB needs an asynchronous open and a transaction.
  const req = indexedDB.open("lab-db", 1);
  req.onupgradeneeded = () => {
    req.result.createObjectStore("notes", { keyPath: "id" });
  };
  req.onsuccess = () => {
    const db = req.result;
    const tx = db.transaction("notes", "readwrite");
    tx.objectStore("notes").put({ id: 1, text: "dummy-indexeddb" });
    tx.oncomplete = () => {
      document.getElementById("out").textContent =
        "local=" + localStorage.getItem("lab.local") + "\n" +
        "session=" + sessionStorage.getItem("lab.session") + "\n" +
        "cookie=" + document.cookie + "\n" +
        "indexeddb=written";
    };
  };
</script>
</body></html>
```

This page writes one value to each store. IndexedDB is asynchronous, so the output appears after the transaction completes. All values are dummy strings.

```bash
python -m http.server 8093 --bind 127.0.0.1
```

Serve the folder containing `storage.html` on loopback. Open `http://127.0.0.1:8093/storage.html`.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Write only dummy values to storage for `127.0.0.1`. Do not script storage writes on any site you do not own.

- Never store real passwords, tokens, or personal data in this lab.
- Do not add the local site to any trusted origin list.
- Clear all lab storage at the end so later sessions start clean.
- Keep the server bound to loopback.

## Step-by-Step Procedure

1. Serve the page and open it in a browser.
2. Read the four values printed in the page.
3. Open devtools and go to the Application panel. Expand Storage to see Local Storage, Session Storage,IndexedDB, and Cookies.
4. Select each store and locate the dummy value you wrote.
5. Open a new tab to the same URL in the same browser. Confirm that localStorage and the cookie are present, while sessionStorage from the first tab is not.
6. Close the first tab and reload the second. Confirm that sessionStorage is gone for that tab.
7. In the console, run the clearing commands from the next section.
8. Reload and confirm the values are gone.
9. Close the server.

## Commands and Code

```javascript
// Read all stores from the console.
console.log("local:", localStorage.getItem("lab.local"));
console.log("session:", sessionStorage.getItem("lab.session"));
console.log("cookies:", document.cookie);
```

These lines read the simple stores. IndexedDB requires an asynchronous request and cannot be read synchronously this way.

```javascript
// Clear each store from script.
localStorage.clear();
sessionStorage.clear();
document.cookie = "lab.cookie=; Path=/; Max-Age=0";

const del = indexedDB.deleteDatabase("lab-db");
del.onsuccess = () => console.log("indexeddb deleted");
```

`clear()` removes all same-origin entries for the two web storage APIs. Setting `Max-Age=0` expires the cookie. `deleteDatabase` removes the IndexedDB database. Devtools can also clear all of these with one button.

```javascript
// Demonstrate that XSS can read a non-HttpOnly token.
const tokenInStorage = "dummy-token";
localStorage.setItem("token", tokenInStorage);
console.log("script can read:", localStorage.getItem("token"));
```

This shows the core risk: any script on the page can read localStorage. A real XSS would do the same. Use HttpOnly cookies for session identifiers instead, and keep short-lived tokens in memory where possible. See [[Secure-Token-Storage]].

```python
# Optional server-side cookie comparison, added to a handler.
# self.send_header("Set-Cookie", "httponly=dummy; Path=/; HttpOnly; SameSite=Lax")
# Then confirm document.cookie does not show it.
```

Adding an HttpOnly cookie on the server gives you a direct comparison. The cookie appears in devtools and in the `Cookie` request header, but not in `document.cookie`.

## Expected Output

Illustrative page text, not captured evidence.

```text
local=dummy-local
session=dummy-session
cookie=lab.cookie=dummy-cookie
indexeddb=written
```

In devtools, Local Storage shows key `lab.local`, Session Storage shows `lab.session`, Cookies shows `lab.cookie`, and IndexedDB shows database `lab-db` with one record. After clearing, all four are empty.

## Technical Explanation

Web storage is designed for different jobs.

- localStorage stores string key-value pairs per origin. It persists until cleared. Any script on the origin can read it.
- sessionStorage has the same API but is scoped to a tab or browsing session. It is not shared with a new tab, even for the same origin, unless the tab was duplicated.
- Cookies are small and are sent to the server automatically on every matching request. They support HttpOnly, Secure, SameSite, and scope attributes.
- IndexedDB is a transactional database for larger structured data. It is asynchronous and scoped by origin.
- Cache Storage stores request and response pairs for service workers.
- Service worker registrations persist and can control future requests.

The origin is the scope for web storage and IndexedDB. The site is the scope for many cookie decisions. This difference matters with subdomains. A script on `a.example.com` cannot read localStorage of `b.example.com`, but a cookie scoped to `.example.com` is shared. See [[Storage-Isolation]] and [[Cookie-Scope]].

Storage also has security boundaries at the browser level. Site isolation places different sites in separate renderer processes. Cross-origin isolation adds further controls. See [[Site-Isolation]] and [[Spectre-and-Browser-Isolation]].

The practical rule for tokens is simple. Session identifiers belong in HttpOnly, Secure cookies. Short-lived access tokens can live in memory. Long-lived tokens in localStorage are available to any XSS, which is why modern guidance avoids them.

### Extended Storage Reference

Each browser store has a scope and a lifetime. localStorage and IndexedDB are scoped to an origin and persist until cleared. sessionStorage is scoped to an origin and a top-level browsing session. Cookies are scoped by domain, path, and scheme and are sent to servers automatically. Cache Storage is scoped to an origin and is used by service workers. A service worker registration is scoped to a path and persists until unregistered.

This table is worth memorizing because it determines attack impact. An attacker with script on the origin can read localStorage, sessionStorage, IndexedDB, and non-HttpOnly cookies. An attacker who controls a service worker can read Cache Storage and control requests. An HttpOnly cookie is the one store script cannot read directly, although script can still send requests that carry it.

### Storage Quotas and Eviction

Browsers set quotas per origin and may evict data under pressure. localStorage is usually limited to a few megabytes. IndexedDB can grow much larger. Cache Storage is subject to origin quotas. An application must handle quota errors rather than assuming writes always succeed. In the lab, write only a few bytes so eviction never interferes.

### Structured Data in IndexedDB

IndexedDB stores structured values, not just strings. It uses transactions, which keep related writes atomic. Object stores hold records keyed by a field or a generated key. Indexes allow efficient lookup by other fields. All operations are asynchronous and use events or promises. This makes the API more complex than localStorage but far more capable. A local lab with one record is enough to see the pattern.

### Storage and Privacy

Third-party storage is increasingly partitioned or blocked. A frame from another site may receive a separate storage partition keyed by the top-level site. This reduces cross-site tracking and breaks some legacy single sign-on patterns. Test embedded flows in current browsers. Do not assume a frame shares the top-level origin's localStorage.

### Self-Check Questions

1. Which store survives closing the tab? localStorage, IndexedDB, cookies, and Cache Storage.
2. Which store is scoped to a tab? sessionStorage.
3. Why can script not read an HttpOnly cookie? The browser excludes it from `document.cookie`.
4. Why is IndexedDB asynchronous? It uses transactions and can block on disk operations.
5. Which store does a service worker use? Cache Storage.

### Extending the Lab

Add a second key to localStorage and reload. Confirm it persists. Duplicate the tab and observe that sessionStorage is copied on duplication but not on a fresh navigation. Add an HttpOnly cookie on the server and confirm it is absent from `document.cookie`. These three small extensions turn the lab into a complete comparison.

## Security Analysis

Storage flaws usually combine with script injection.

- XSS can read localStorage and sessionStorage and send values to an attacker.
- XSS can add a cookie or create an IndexedDB record that changes application behavior.
- A malicious service worker can read Cache Storage and respond with altered content. See [[Service-Worker-Abuse]].
- Third-party scripts on the page share the same storage access as first-party scripts.
- Subdomain takeover can expose cookies that were scoped too broadly.

Defenses include a strict CSP, Trusted Types, careful cookie attributes, minimal use of localStorage, and dependency review for third-party scripts. See [[Browser-XSS-Defenses]] and [[Storage-Isolation]].

### Further Practice

Write the same key to localStorage from two tabs on the same origin and confirm that each sees the other's value. Repeat with sessionStorage and confirm the values are isolated by tab. Add a value with a very long string to localStorage and observe the size behavior. Add an IndexedDB record with two fields and query it with an index. Each exercise reinforces a different property of the store.

### Storage Threat Model

Ask what an attacker gains from each store. With script on the origin, they gain everything except HttpOnly cookies. With a malicious service worker, they gain request control and Cache Storage. With a compromised sibling subdomain, they may gain cookies scoped to the parent domain but not localStorage of the target origin. With physical access to the device, they gain all persistent stores. This model explains why token placement is a design decision.

### Incident Response for Browser Storage

When a client-side compromise is confirmed, clearing storage is part of recovery. Remove malicious service workers, delete caches, clear localStorage entries the attacker created, and rotate sessions. A fresh browser profile is the most reliable way to verify that no persistent state remains. Document each step and the evidence that it succeeded.

### Common Errors

A frequent mistake is treating sessionStorage as secret storage. It is readable by any script in the tab. Another is storing a refresh token in localStorage because it is convenient for a single-page application. A third is assuming a new tab shares sessionStorage; only duplication does. A fourth is forgetting that browser extensions with page access can read storage. None of these are fixed by HTTPS.

### Self-Check

List the stores that survive a tab close. List the stores script can read. Explain the difference between origin scope and site scope. Explain why IndexedDB uses transactions. Explain how a service worker changes the storage threat model. Keep the answers with your lab evidence.

### Final Review

Summarize the round trip in your own words. A script writes a value. The browser applies scope and lifetime rules. The value persists in a store tied to an origin or a site. A later script on the same origin reads it. The server may never see it, except for cookies, which travel automatically. This distinction explains why localStorage is a client-side store and cookies are a session credential. Keep the summary with your clearing commands so the cleanup procedure has context. Also record which browser and version you used, because storage behavior changes between releases.

## Verification

You completed the lab when:

1. All four stores show the dummy values in devtools.
2. A new tab shares localStorage and cookies but not the original sessionStorage.
3. Closing the first tab removes its sessionStorage.
4. Console clearing commands remove all four values.
5. An HttpOnly cookie is visible in devtools but absent from `document.cookie`.
6. Every value was dummy and every operation stayed on `127.0.0.1`.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| IndexedDB output never appears | Transaction error or unsupported browser | Check the console for errors. |
| sessionStorage appears in a new tab | Tab was duplicated | Open a fresh tab instead. |
| Cookie not cleared | Path or Domain mismatch | Clear with the same Path used to set it. |
| Devtools shows old values | Page not reloaded | Reload after clearing. |
| Storage denied | Browser privacy setting | Use a normal profile for the lab. |

## Cleanup

1. Run the clearing commands from the console.
2. Use the Clear site data button in devtools as a second check.
3. Close the browser tabs for the lab page.
4. Stop the Python server with Ctrl+C.
5. Confirm no lab values remain in any store.

## Review Questions

1. Which store survives a browser restart by default?
2. Which store is scoped to a tab session?
3. Why can JavaScript not read an HttpOnly cookie?
4. Why is localStorage risky for long-lived tokens?
5. How does IndexedDB differ from localStorage?
6. Which scope applies to localStorage: origin or site?
7. Which devtools panel shows all storage types at once?

## References

- [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Browser Storage Boundaries](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy#storage_access) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Client Side Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#local-storage) — OWASP. Accessed 2026-11-26.
- [Storage for the web](https://developer.chrome.com/blog/storage-for-the-web) — Google Chrome Developers. Accessed 2026-11-26.
