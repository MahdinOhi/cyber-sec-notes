---
title: Third-Party Cookies
aliases:
  - Third Party Cookies
  - Cross-Site Cookies
tags:
  - web-security
  - browser-security
  - cookies
  - privacy
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Third-Party Cookies

> [!info]+ Key idea
>
> A third-party cookie is sent in a context where the top-level site differs from the cookie's site. Browsers increasingly restrict or partition these cookies. Applications that depend on them must migrate to partitioned cookies, storage access, or first-party designs.

## 1. Introduction and Fundamentals

The same cookie can be first-party or third-party depending on context. A cookie for `tracker.example` is first-party when the user is visiting `tracker.example` and third-party when it is loaded as an image or iframe on `news.example`. The classification depends on the top-level site, not on the cookie itself.

Third-party cookies enabled the early web advertising economy. A tracking script embedded on many sites could set a cookie and recognize the same browser across all of them. That capability also enables cross-site tracking, which privacy advocates and regulators have challenged for years. Browser vendors have responded with restrictions.

The security relevance is broader than advertising. Single sign-on across domains, embedded payment widgets, chat widgets, and analytics all used third-party cookies. Teams that relied on the old behavior must understand what still works and what has changed.

The terminology matters. The site for a URL is the registrable domain plus the scheme, sometimes called the schemeful site. Two hosts that share a registrable domain are same-site even if they are different origins. Cross-origin does not always mean cross-site. Cookies use site-level rules, while Web Storage uses origin-level rules.

> [!note]+ Verify current browser status
>
> Browser policies on third-party cookies have changed repeatedly. Safari blocks them by default through Intelligent Tracking Prevention. Firefox blocks known trackers through Enhanced Tracking Protection. Chrome's plans have shifted over time, and as of 2025 Chrome retained third-party cookies while offering user controls. Verify the current status before relying on a specific behavior. This note was checked on 2026-11-26.

## 2. Technical Internals

### 2.1 How a Third-Party Context Arises

```mermaid
flowchart TD
  USER["User visits news.example"] --> PAGE["Page embeds widget from widget.example"]
  PAGE --> REQ["Browser requests widget from widget.example"]
  REQ --> CTX{"Is top-level site same as widget site?"}
  CTX -->|"Yes"| FIRST["First-party context: cookie sent normally"]
  CTX -->|"No"| THIRD["Third-party context: restrictions apply"]
  THIRD --> BLOCK["Cookie may be blocked or partitioned"]
```

The diagram shows that context is determined by the top-level site. A resource loaded from another site enters a third-party context, and the browser applies its cookie policy there.

### 2.2 Browser Responses

Browsers use several strategies. They may block third-party cookies entirely. They may apply storage partitioning, giving each top-level site a separate cookie jar for third-party cookies. They may use heuristics such as requiring a user interaction before allowing access. They may cap cookie lifetime.

Chrome's Partitioned Cookies feature gives a third-party cookie a partition key based on the top-level site, so the widget sees a different cookie on each site. This preserves widget functionality while preventing cross-site tracking. It is described in `[[Partitioned-Cookies]]`.

The Storage Access API lets an embedded context request access to its first-party cookies after a user interaction. The browser may grant access for a limited period. This is a migration path for authentication flows that genuinely need third-party cookies.

### 2.3 SameSite Interaction

A cookie with `SameSite=Strict` is never sent in a third-party context. `Lax` is also withheld for subresource and iframe requests. Only `SameSite=None; Secure` is eligible to be sent cross-site. A team that discovers its widget cookie is missing should check the SameSite value before blaming browser policy.

### 2.4 Related Site Concepts

First-party sets and related website sets are mechanisms that let a group of related domains be treated as first-party for limited purposes. They require an explicit registration and review process. They are not a general workaround and should be treated as a narrow exception for genuinely related sites.

## 3. Security Analysis

Third-party cookies create two kinds of risk. From the user's perspective, they enable cross-site tracking and profiling. From the application's perspective, depending on them creates fragility when browser policy changes.

The cross-site request forgery risk is related but distinct. A cookie sent on a cross-site request can be used by an attacker to trigger state-changing actions. SameSite mitigates this. Third-party cookie blocking reduces the risk further, but applications must not rely on browser policy alone; origin checks and tokens are described in `[[Browser-CSRF-Defenses]]`.

The prerequisite for a successful migration is knowing every place the application relies on cross-site cookies. Common cases are embedded authentication, payment iframes, analytics, and chat widgets. Inventory them before changing policy. A cookie that silently stops being sent can break login without producing an obvious error.

Detection includes monitoring authentication failure rates on embedded flows and checking browser console warnings about cookie blocking. Browser developer tools show whether a cookie was blocked and why.

The limitation of third-party cookie restrictions is that they do not stop all tracking. Fingerprinting and other techniques remain possible. They are also not a substitute for application security. A site that depends on cross-site cookies for session state has a design that browsers are actively moving away from.

## 4. Practical Implementation

### 4.1 Inspecting Cookie Context

Open browser developer tools on a local page that embeds an iframe from a different local host. The Network tab shows requests from the iframe. The Application tab shows cookies and their SameSite values. Observe whether a cookie with `SameSite=Lax` is sent in the iframe request. All hosts are local lab names. No external service is contacted.

### 4.2 Setting a Cross-Site Cookie Correctly

```http
Set-Cookie: widget=abc123; Path=/; Secure; HttpOnly; SameSite=None; Partitioned
```

Purpose: set a cookie intended for a third-party iframe. `SameSite=None` permits cross-site sending. `Secure` is required with `None`. `Partitioned` isolates the cookie per top-level site. Dependencies: HTTPS and a browser that supports partitioning. Verification: embed the page in a local iframe from another host and confirm the cookie is sent. Common error: using `SameSite=None` without `Secure`, which causes rejection.

### 4.3 Express Configuration for a Widget

```javascript
app.get('/widget-session', (req, res) => {
  res.cookie('widget', 'illustrative-value', {
    secure: true,
    httpOnly: true,
    sameSite: 'none',
    partitioned: true,
    path: '/'
  });
  res.send('ok');
});
```

Purpose: configure the cookie options that support a third-party widget. Express passes these options to the cookie library, which emits the corresponding attributes. Dependencies: a recent Express and cookie library version that supports `partitioned`. Verification: inspect the `Set-Cookie` header. Common error: using an older library that silently drops an unknown option.

### 4.4 A Vulnerable and a Better Design

A fragile design stores the user's authentication state only in a third-party cookie read by an embedded widget. When browsers block the cookie, the widget logs the user out. A better design passes a short-lived, scoped token from the top-level site to the widget through a postMessage handshake, and the widget establishes its own first-party session. The message origin is validated, as described in `[[PostMessage-Vulnerabilities]]`.

## 5. Advanced Topics

### 5.1 Migration Paths

Teams have four options. Partitioned cookies preserve a per-top-level-site session for widgets. The Storage Access API allows a user-approved return to first-party cookies. A BFF pattern moves token handling to a server and gives the browser a first-party session cookie. A postMessage handshake passes a limited token to an embedded frame.

Each option has trade-offs. Partitioning prevents cross-site tracking but means separate sessions per site. Storage Access requires a user interaction and may expire. A BFF adds server complexity. postMessage requires careful origin validation.

### 5.2 Deployment by Architecture

An analytics provider moves to partitioned cookies and accepts separate identifiers per site. A payment provider uses a top-level redirect so its cookie becomes first-party during checkout. A chat widget uses partitioned cookies for its session and a storage access request when the user explicitly opens the widget. A single sign-on system uses redirects between first-party contexts rather than a third-party cookie.

### 5.3 Detection and Monitoring

Monitor for a rise in session creation events on embedded flows. That pattern indicates cookies are no longer being recognized. Check console messages for cookie blocking. Track the proportion of requests that carry the expected widget cookie. Test in each major browser because policies differ.

### 5.4 Worked Example: A Payment Widget

A checkout page embeds a payment iframe from `pay.example`. Historically the iframe read a third-party cookie to identify the merchant session. After browser restrictions, the cookie is no longer sent and the widget fails. The provider migrates to a partitioned cookie keyed by the merchant's top-level site. Each merchant now has a separate widget session, which is acceptable because sessions were never shared between merchants. A short test in a local iframe confirms the cookie is sent on the merchant site and blocked on an unrelated site.

### 5.5 Inventory of Third-Party Dependencies

Begin migration with an inventory. List every cross-site cookie the application sets or reads and every embedded context that depends on one. Common entries are the authentication callback from an identity provider, a payment iframe, an analytics tag, a chat widget, and a single sign-on refresh cookie carried in an iframe. For each entry record the purpose, the cookie name, the SameSite value, and what breaks if the cookie disappears.

Classify each entry as essential or incidental. Incidental tracking cookies can simply be removed. Essential flows need a migration path. An authentication callback usually works without third-party cookies because it is a top-level navigation. A payment iframe may genuinely need a partitioned cookie. A chat widget can use a partitioned guest session.

The inventory also reveals cookies that should never have been third-party. A session cookie with `SameSite=None` set on a top-level first-party page is often a configuration mistake from an old debugging session. Removing the attribute restores first-party behavior.

### 5.6 Testing Across Browsers

Test each flow in at least three browser families. One may block third-party cookies entirely, another may partition them, and another may allow them with a user control. Build a local test page that embeds a widget from another local host and records whether the expected cookie arrives. Repeat the test after each browser upgrade, because policies change between releases.

In developer tools, inspect both the Application tab and the network requests from the embedded frame. A blocked cookie may appear in the store but not be sent, or may not be stored at all. Distinguishing these cases determines whether the issue is SameSite, partitioning, or outright blocking.

### 5.7 Detailed Migration Walkthrough

Consider an embedded analytics script that uses a third-party cookie to count returning visitors. The team first replaces the cross-site identifier with a partitioned cookie, accepting that each site now sees a separate visitor. The API is updated to key analytics records by the partition rather than by a global identifier. A report-only period confirms that events still arrive. The old cookie is then removed.

A payment provider takes a different path. It moves the authorization step to a top-level redirect so the cookie becomes first-party during checkout, then redirects back to the merchant. This avoids the third-party context entirely. The trade-off is a visible navigation, which the product team accepts for reliability.

A single sign-on system uses neither approach. It relies on short-lived codes carried in top-level redirects between first-party contexts. Each domain sets its own session cookie. No cross-site cookie is required, so browser policy changes cannot break login.

### 5.8 Detection and Monitoring After Migration

Watch for a rise in session creation and a drop in successful embedded flows. These indicate cookies are no longer persisting. Add a health check that embeds the widget on a test page and verifies that its session cookie is present. Alert when the check fails. Because browser behavior differs by vendor, run the check in each supported browser family.

### 5.9 Governance

Document every remaining `SameSite=None` cookie with its justification and owner. Review the list quarterly. Require approval for new cross-site cookies. As browser policy tightens, the list should shrink rather than grow.

### 5.10 Detailed Example of an Inventory Entry

An entry in the inventory might read: "Payment widget session, cookie `pay_sid`, set by `pay.example` in a frame on `shop.example`, SameSite=None Secure Partitioned, breaks checkout if absent, owner payments team, migration complete." Each field has a purpose. The context explains why the cookie is third-party. The attributes show whether it follows current guidance. The impact statement priorities the work. The owner makes follow-up possible.

A second entry might read: "Analytics visitor id, cookie `_ga`, set by analytics host, SameSite=None, breaks nothing if absent because counts are approximate, owner marketing, removal approved." Incidental cookies like this should be removed rather than migrated, because every cross-site cookie is a privacy and security liability.

A third entry might read: "SSO refresh cookie, set by identity host, SameSite=None, used in hidden iframe on partner sites, essential, migration via Storage Access pending." This is the hardest class and deserves a design review rather than a quick attribute change.

### 5.11 Trust Boundaries in a Third-Party Context

A third-party frame is a separate document with its own origin. It does not share the top-level page's DOM, but it can receive messages and navigate itself. The top-level page controls which frames it embeds and what data it passes. Both sides must validate messages, as described in `[[PostMessage-Vulnerabilities]]`.

Cookies are not the only state available to the frame. It may also use IndexedDB or Local Storage, which are subject to partitioning. A design that moves state from cookies to storage to evade restrictions will encounter the same partitioning boundary. The sound response is to accept per-site state or move identity into first-party redirect flows.

### 5.12 Looking Ahead

The direction of browser policy is toward less cross-site state, not more. Designs that assume third-party cookies will continue to work should be considered fragile. Prefer first-party sessions, top-level redirects, and partitioned per-site state. Review the design when browser vendors announce changes, and keep a fallback that degrades gracefully rather than breaking a core flow.

### 5.13 Final Design Principles

Treat cross-site state as a dependency to be minimized. Prefer first-party sessions and top-level redirects. When a third-party context is unavoidable, use partitioned cookies for per-site state and document why the state cannot be moved. Avoid storing credentials in a third-party frame. Validate every message exchanged with that frame. Test in multiple browsers because policy changes independently.

### 5.14 Summary of Migration Options

Four paths cover most cases. A partitioned cookie preserves a session per site. A storage access request restores first-party cookies after interaction. A backend for frontend keeps state on the server behind a first-party session. A postMessage handshake passes a short-lived value to an embedded frame. Each has a cost in complexity or user experience. Choose the simplest one that preserves the required function, and record the decision.

### 5.15 Summary of Defensive Value

Third-party cookies are not inherently a vulnerability, but they expand the set of contexts in which a credential is sent and the set of parties that can observe cross-site state. Reducing their use lowers risk even before browser policy forces the issue. Prefer first-party sessions, narrow SameSite values, and partitioned state. Keep an inventory so a future browser change does not become an outage.

### 5.16 Final Test Plan

Test login, embedded widgets, analytics, and payment flows in three browser families. For each, record whether the required cookie is present and sent. Test after each browser update. Use local hosts for the tests. Document the expected values so a failure is obvious. This plan turns a changing browser landscape into a manageable maintenance task.

## 6. Common Mistakes and Misconceptions

Assuming all browsers treat third-party cookies the same is wrong. Policies differ and change.

Using `SameSite=None` without `Secure` causes the cookie to be rejected.

Believing partitioning solves every case is wrong. It isolates sessions per top-level site.

Depending on third-party cookies for core authentication is fragile. Prefer first-party designs.

Assuming the browser's current behavior will persist is risky. Design for change.

## 7. Summary

A third-party cookie is sent when the top-level site differs from the cookie's site. Browsers block, partition, or condition these cookies, and policies vary by vendor. SameSite must be `None` with `Secure` for cross-site sending. Migration options include partitioned cookies, storage access, BFF patterns, and postMessage handshakes. The next note explains partitioned cookies in detail.

## References

- [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Third-party cookies](https://developer.mozilla.org/en-US/docs/Web/Privacy/Third-party_cookies) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [CHIPS (Cookies Having Independent Partitioned State)](https://github.com/privacycg/CHIPS) — Privacy Community Group. Accessed 2026-11-26.
- [Storage Access API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [draft-ietf-httpbis-rfc6265bis](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [SameSite cookies explained](https://web.dev/articles/samesite-cookies-explained) — Google Web Fundamentals. Accessed 2026-11-26.
