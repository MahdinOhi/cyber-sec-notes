---
title: Strict Transport Security
aliases:
  - HSTS
  - Strict-Transport-Security header
tags:
  - web-security
  - browser-security
  - http-headers
  - tls
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Strict Transport Security

> [!info]+ Key idea
>
> HTTP Strict Transport Security tells a browser to use HTTPS only for a host. After the browser sees the header over HTTPS, it upgrades later HTTP requests before they leave the device. This closes the first-request gap that a server redirect alone cannot cover.

## 1. Introduction and Fundamentals

A site that serves both HTTP and HTTPS usually redirects HTTP requests to HTTPS. That redirect protects users who type the HTTP address, but only if the attacker cannot interfere with that first request. An attacker on the network can strip the redirect and keep the user on HTTP, an attack known as SSL stripping. The user sees a working page, and credentials cross the network in plain text.

Strict Transport Security, abbreviated HSTS, closes this gap. The server sends a `Strict-Transport-Security` response header over HTTPS. The browser records the host in its HSTS list for a specified period. During that period, any attempt to reach the host over HTTP is upgraded to HTTPS locally, before a network request is made. There is no HTTP request for an attacker to strip.

HSTS is defined by RFC 6797. It applies to a host, not to a page. A policy sent by `https://app.example.com` applies to that host, and with `includeSubDomains` to all its subdomains.

A preload list goes further. Browser vendors ship a hard-coded list of hosts that are HTTPS only. A site owner can submit a domain for inclusion. Preloading protects even the first visit, because the browser already knows the rule. Removal from the list is slow, so preloading requires a long-term commitment.

> [!important]+ HSTS is honored only over HTTPS
>
> A browser ignores the header when it arrives over plain HTTP. This prevents an attacker from injecting HSTS for a host they control. The site must serve HTTPS correctly before enabling the header.

## 2. Technical Internals

### 2.1 Header Syntax

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

The `max-age` directive is required and gives the number of seconds the policy applies. One year is 31536000 seconds. `includeSubDomains` extends the rule to all subdomains. `preload` indicates that the owner intends to submit the domain to the browser preload list.

A shorter initial value is safer during rollout.

```http
Strict-Transport-Security: max-age=86400
```

Purpose: test with a one-day policy before committing to a year. If HTTPS is misconfigured, the policy expires quickly.

### 2.2 Browser Behavior

```mermaid
flowchart TD
  TYPE["User types http://app.example.com"] --> CHECK{"Host in HSTS list?"}
  CHECK -->|"Yes"| UPGRADE["Browser upgrades to https locally"]
  CHECK -->|"No"| PLAIN["HTTP request is sent"]
  PLAIN --> REDIRECT["Server redirects to HTTPS"]
  REDIRECT --> HEADER["Response sets HSTS header"]
  HEADER --> STORE["Browser stores the host"]
  UPGRADE --> SECURE["HTTPS request is sent"]
```

The diagram shows both paths. Without a stored rule the request starts as HTTP and relies on a redirect. With the rule the browser upgrades locally. The first successful HTTPS response seeds the list.

### 2.3 Scope and Interaction with Cookies

HSTS ensures that requests to the host use HTTPS. That matters for cookies marked `Secure`, because the browser will send them on the upgraded requests. A site that sets HSTS and `Secure` cookies together removes the plain-HTTP path for those credentials.

HSTS does not fix mixed content. A page served over HTTPS that references HTTP subresources still has mixed content, though browsers block most active mixed content. That topic is covered in `[[Mixed-Content-Browser]]`.

### 2.4 Preload Requirements

Submission to the preload list requires a valid certificate for all subdomains, `max-age` of at least one year, `includeSubDomains`, and the `preload` directive. The owner must confirm that every subdomain can serve HTTPS indefinitely. A subdomain that only works over HTTP will break completely for preloaded users.

## 3. Security Analysis

HSTS addresses downgrade and SSL stripping attacks. The prerequisite is that the attacker can influence the first request or observe network traffic. On a shared wireless network, stripping a redirect is straightforward without HSTS. With HSTS, the browser never sends the HTTP request after the policy is stored.

The first-visit gap remains unless the domain is preloaded. A brand-new user who has never visited the site has no stored rule. An attacker who controls that user's first request can still strip the redirect. Preloading closes this gap but creates a long-term commitment.

HSTS has serious operational risk. A `max-age` that is too long can lock users out if the certificate expires or HTTPS is misconfigured, because the browser refuses HTTP. `includeSubDomains` extends that risk to every subdomain, including internal or legacy hosts. Preloading makes the change effectively irreversible on a useful timescale.

HSTS does not protect against a compromised certificate authority, a malicious site with a valid certificate, or endpoint compromise. It secures transport scheme selection, not identity or application logic.

Detection includes checking the header on HTTPS responses and verifying that the host is on the preload list if intended. Browser developer tools and public preload checkers show the stored policy.

## 4. Practical Implementation

### 4.1 Nginx Configuration

```nginx
server {
    listen 80;
    server_name app.example.test;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name app.example.test;
    ssl_certificate     /etc/ssl/certs/app.example.test.crt;
    ssl_certificate_key /etc/ssl/private/app.example.test.key;
    add_header Strict-Transport-Security "max-age=86400" always;
}
```

Purpose: redirect HTTP to HTTPS and set a short HSTS policy on HTTPS responses. The `always` parameter adds the header on error responses. Dependencies: Nginx and a valid certificate. Expected result: an HTTPS response includes the header. Verification: use curl over HTTPS. Common error: setting the header in the HTTP block, where browsers ignore it.

### 4.2 Express Configuration

```javascript
const express = require('express');
const helmet = require('helmet');
const app = express();

app.use(helmet.hsts({
  maxAge: 86400,
  includeSubDomains: false,
  preload: false
}));

app.listen(443, '127.0.0.1');
```

Purpose: set HSTS through a maintained middleware with conservative initial values. `helmet.hsts` emits the header only over HTTPS by default. Dependencies: Express, helmet, and HTTPS. Verification: inspect the response header. Common error: enabling `preload` before the domain is ready, which complicates removal.

### 4.3 Verifying with curl

```bash
curl -sS -D - -o /dev/null https://127.0.0.1:8443/ | Select-String -Pattern 'Strict-Transport'
```

Purpose: confirm the header is present on an HTTPS response. The `-k` flag may be needed for a self-signed lab certificate and must never be used against a real site. Expected output: the header line. Verification: confirm `max-age` matches the intended value. Common error: checking over HTTP, where the header should not appear.

### 4.4 Testing Browser Upgrade

With the policy active in a local browser profile, type the HTTP address of the lab host. Observe in developer tools that the request goes directly to HTTPS. This confirms the browser is enforcing the stored policy. All hosts are local lab names.

## 5. Advanced Topics

### 5.1 Rollout Procedure

Start with a short `max-age` such as one day and no subdomain inclusion. Verify that every page and subdomain works over HTTPS. Increase to one week, then one month, then one year. Add `includeSubDomains` only after auditing all subdomains. Add `preload` only after the organization is ready for permanent HTTPS.

### 5.2 Deployment by Architecture

A single application behind a load balancer should set HSTS at the edge so it is uniform. A multi-subdomain estate needs a careful audit before `includeSubDomains`. An application with internal HTTP-only admin subdomains must not use `includeSubDomains` until they are fixed.

### 5.3 Detection and Monitoring

Monitor for certificate errors and HTTPS failures after enabling HSTS, because users can no longer fall back to HTTP. Track preload status through the public checker. Review the header after every TLS certificate renewal.

### 5.4 Worked Example: A Safe Rollout

A lab host serves both HTTP and HTTPS. The team sets `max-age=86400` on HTTPS responses and confirms the header with curl. They browse the site and verify the redirect. After a week with no issues, they raise `max-age` to 31536000. They audit subdomains and find an old staging host that only serves HTTP. They either upgrade it or decide not to use `includeSubDomains`. Only after all subdomains pass do they add the directive and submit the domain for preloading.

### 5.5 Relationship to Other Headers

HSTS complements `Secure` cookies and CSP `upgrade-insecure-requests`. It does not replace a redirect, because users without a stored policy still need one. It does not replace correct TLS configuration.

### 5.6 Detailed Rollout Runbook

A safe rollout follows a fixed sequence with verification at each step. First, confirm that every page, asset, and API works over HTTPS without browser warnings. Fix mixed content before proceeding, because a browser that refuses a subresource may still show a working page. Second, set `max-age=86400` on HTTPS responses only. Verify with curl that the header appears on success and error responses.

Third, browse the site from a fresh browser profile and follow an HTTP link to the host. Confirm that the first request still uses HTTP, because no policy is stored yet, and that subsequent requests upgrade. Fourth, leave the short policy for several days and monitor for TLS errors. Fifth, raise `max-age` to 31536000. Sixth, audit every subdomain for HTTPS support before adding `includeSubDomains`. Seventh, consider preload only after the organization accepts the long-term commitment.

Each step has a rollback. A short `max-age` expires quickly if something breaks. A long policy cannot be undone from the server, because browsers keep the cached rule; the only remedy is to keep serving HTTPS correctly until it expires. This asymmetry is why the early steps matter.

### 5.7 Deployment by Architecture

A single application behind a load balancer should set HSTS at the edge so every response carries it. An estate with many subdomains needs an inventory before `includeSubDomains`. An application with internal-only HTTP hosts must exclude them or fix them. A static site needs a header rule at the host or a content delivery network, because the application cannot set headers itself.

A development environment should not use a long policy. A local lab host may use a short value or none at all. If a shared browser profile is used for both staging and production, a long production policy can force staging over HTTPS unexpectedly. Separate profiles avoid this.

### 5.8 Detection and Monitoring

Monitor certificate expiry closely after enabling HSTS. A browser with a stored policy will not fall back to HTTP, so an expired certificate becomes a complete outage rather than a warning. Track the preload status through the public checker. Review the header after any change to the reverse proxy or edge configuration, because a rewritten response may drop it.

A test that requests the host over HTTP from a fresh profile and checks the first response still confirms the redirect path. A second test from a profile that has seen the HTTPS response should show a local upgrade. Both paths must work.

### 5.9 Worked Example of a Failed Rollout

A team sets `max-age=31536000; includeSubDomains` without auditing subdomains. A legacy reporting host under the same domain only serves HTTP. Users who visit that host after seeing the header are upgraded to HTTPS and receive a connection error. Because the policy is cached for a year, the fix requires either enabling HTTPS on that host or waiting. The team restores service by adding a certificate, but the incident could have been avoided with a short initial value and a subdomain audit.

### 5.10 Summary

HSTS is a powerful but unforgiving control. Start short, verify HTTPS everywhere, extend duration gradually, audit subdomains before including them, and treat preload as permanent. It prevents scheme downgrade after the first visit but cannot protect the first visit without preloading. Combine it with correct TLS, redirects, and Secure cookies.

### 5.11 Detailed Preload Checklist

Before submitting a domain for preloading, confirm every condition. All subdomains must serve HTTPS with valid certificates. The header must contain `max-age` of at least one year, `includeSubDomains`, and `preload`. The redirect from HTTP must use the same host. The organization must accept that removal from the list is slow and that users will refuse HTTP connections during that time. Test the entire estate from a fresh profile.

A preload submission is a commitment by the domain owner, not just a configuration change. Treat it as an architectural decision with sign-off from whoever owns the most fragile subdomain.

### 5.12 Detailed Monitoring After Enabling

Watch TLS certificate expiry with automated alerts, because a stored HSTS policy turns an expired certificate into an outage. Monitor connection errors from clients. Track the preload list status. Review the header after any edge or proxy change. Confirm that error responses carry the header, because a missing header on an error page can leave a user without the policy for one request.

### 5.13 Summary of Trade-offs

HSTS trades flexibility for protection. A short value gives limited but reversible protection. A long value gives strong protection but makes HTTPS failure costly. `includeSubDomains` extends both benefits and risks. Preloading closes the first-visit gap at the price of slow removal. Choose each setting deliberately and document the decision.

### 5.14 Detailed Checklist for Header Review

Confirm the header appears only on HTTPS responses. Confirm `max-age` matches the intended rollout stage. Confirm `includeSubDomains` is present only after a subdomain audit. Confirm `preload` is present only if the domain is submitted. Confirm the HTTP-to-HTTPS redirect remains in place for first-time visitors. Confirm edge layers do not strip the header. Repeat after any certificate or proxy change.

### 5.15 Detailed Note on Mixed Content

HSTS upgrades the top-level request but does not fix a page that references subresources over HTTP. Browsers block most active mixed content, but passive content may be upgraded or blocked depending on the browser. A page that appears fine in one browser may be broken in another. Fix the URLs at the source rather than relying on browser behavior. Mixed content is described in `[[Mixed-Content-Browser]]`.

### 5.16 Final Design Note

HSTS is a commitment to HTTPS for a host and possibly its subdomains. Roll it out in stages, keep the redirect for first-time visitors, and monitor TLS health after enabling it. Preload only when the whole estate is ready. The protection is strong precisely because users cannot opt out, which is why the configuration must be correct before it is cached.

### 5.17 Detailed Scenario: A Safe Four-Stage Rollout

Stage one sets `max-age=86400` on HTTPS responses and confirms the redirect from HTTP. Stage two raises the value to `31536000` after a week without TLS errors. Stage three adds `includeSubDomains` after an inventory confirms every subdomain serves HTTPS. Stage four adds `preload` and submits the domain. Between stages the team monitors certificate expiry and client errors. Each stage is a separate change with a rollback plan, because a long policy cannot be recalled quickly.

### 5.18 Detailed Scenario: An Unaudited Subdomain

A team adds `includeSubDomains` without checking a legacy reporting host. That host only serves HTTP. Users who have seen the policy are upgraded to HTTPS and receive a connection error. The team restores service by adding a certificate, but the cached policy persists. They document the incident as a reason to keep the subdomain inventory current and to stage the rollout. A preload submission would have made the recovery slower still.

### 5.19 Review cadence

Verify the header after any edge or certificate change. Confirm the preload status once a quarter. Keep the subdomain inventory current, because a new host added under an `includeSubDomains` domain inherits the policy immediately. A new HTTP-only host is an incident waiting to happen.

### 5.20 Closing note

HSTS is a trust commitment made to the browser on behalf of every future visitor. The browser remembers it longer than any deployment ticket. Treat the configuration as permanent, validate the whole estate first, and roll out in stages. The protection is worth it, but it rewards patience.

### 5.21 Final reminder

A stored HSTS rule outlives the server configuration that set it. Stage the rollout, keep HTTPS healthy, and audit subdomains before extending scope. The header is strong precisely because it is persistent.

### 5.22 Closing summary

Roll out in stages, keep the redirect, audit subdomains, and monitor TLS health. HSTS rewards careful preparation and punishes shortcuts. The browser will remember the decision far longer than the deployment window, so treat every setting as a long-term commitment.

## 6. Common Mistakes and Misconceptions

Setting the header over HTTP has no effect.

Using a long `max-age` before validating HTTPS can lock users out.

Adding `includeSubDomains` without auditing subdomains breaks legacy hosts.

Treating preload as easily reversible is wrong.

Assuming HSTS fixes mixed content or certificate problems is wrong.

## 7. Summary

HSTS makes a browser use HTTPS only for a host after it sees the header over HTTPS. `max-age` controls duration, `includeSubDomains` extends scope, and `preload` supports a built-in browser list. It prevents SSL stripping after the first visit, with operational risk if HTTPS is not ready. Roll out gradually and audit subdomains. The next note covers X-Content-Type-Options.

## References

- [RFC 6797: HTTP Strict Transport Security](https://www.rfc-editor.org/rfc/rfc6797) — IETF. 2012. Accessed 2026-11-26.
- [Strict-Transport-Security header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [HSTS preload list submission](https://hstspreload.org/) — Google. Accessed 2026-11-26.
- [Helmet hsts middleware](https://helmetjs.github.io/#hsts) — Helmet contributors. Accessed 2026-11-26.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
