---
title: Bearer Tokens
aliases:
  - Bearer Authentication
  - Authorization Bearer
tags:
  - web-security
  - authentication
  - tokens
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Bearer Tokens

> [!info]+ Key idea
>
> A bearer token is a credential that grants access to whoever holds it. The `Authorization: Bearer` header is the standard way to send one. Possession is enough, so protecting the token is essential.

## 1. Fundamentals

A bearer token is a secret value that gives its holder access to a resource. No additional proof is required. If an attacker copies the value, they can present it and be treated as the legitimate holder. This simplicity is why bearer tokens are common and why they demand careful handling.

The standard format is defined in RFC 6750 for OAuth 2.0. The client sends the token in an HTTP header:

```http
Authorization: Bearer mF9...dummy-token-value
```

The scheme name `Bearer` is followed by the token string. The server extracts the value and validates it. The token may be a JSON Web Token, an opaque string, or another format; the bearer scheme only describes how it is transported.

Bearer tokens are used because they are simple for clients and servers. A client can add a header to a request without cookies or special browser behavior. This fits APIs, mobile applications, and service-to-service calls. A browser application can also use them, though storage becomes a concern.

The term "bearer" is often contrasted with "proof of possession". A proof-of-possession token requires the holder to demonstrate a key, so copying the token alone is not enough. A bearer token has no such binding. [[Token-Theft-and-Storage]] covers ways to reduce theft risk.

Bearer tokens can be access tokens or opaque tokens. [[Access-and-Refresh-Tokens]] explains access tokens, and [[Opaque-Tokens-and-Introspection]] explains opaque values. The bearer scheme is independent of the token's internal format.

The lifetime of a bearer token should be short. Because possession alone grants access, a long-lived token is a valuable target. Short lifetimes limit the window of theft. Refresh mechanisms allow renewal without long-lived access tokens.

A helpful analogy is cash. Whoever holds a banknote can spend it. There is no signature check at the shop. That makes cash convenient and makes losing it serious. A bearer token behaves the same way in a digital system.

## 2. Architecture and Technical Internals

The following diagram shows a bearer token request.

```mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  C->>A: GET resource with Authorization Bearer token
  A->>A: Extract and validate token
  A->>A: Check expiry audience and scopes
  A-->>C: Resource or 401 with WWW-Authenticate
```

The client sends the token in the header. The server extracts it, validates it, and checks claims or scopes. On failure, the server returns 401 with a `WWW-Authenticate` header that names the Bearer scheme and may include an error code. RFC 6750 defines these response details.

The header is client-controlled input. The server must parse it strictly. Accept only the exact `Bearer` scheme, a single token value, and a reasonable length. Reject malformed values. Do not accept the token from a query string, because URLs are logged and cached. RFC 6750 permits a form parameter in limited cases, but the header is strongly preferred.

Verification depends on token type. A JWT bearer token is verified by checking the signature and claims. [[JWT-Verification]] lists the steps. An opaque bearer token is sent to an introspection endpoint or looked up in a shared store. [[Opaque-Tokens-and-Introspection]] covers that flow.

Scope checking happens after validation. A valid token may not grant access to the requested resource. The server compares the token's scopes or permissions with the requires of the endpoint. Missing checks here lead to function-level authorization flaws.

Transport security is mandatory. A bearer token sent over plain HTTP can be read by any observer. Servers should reject bearer tokens on non-TLS connections. HSTS helps browsers avoid downgrade. The TLS notes in Chapter 1 cover the protocol.

Logging must scrub the header. Many HTTP access logs record request headers by default. A log containing bearer tokens is a credential store. Configure scrubbing and log a hash of the token if correlation is needed. [[Session-Revocation-and-Monitoring]] discusses the general logging design.

Caching must account for the token. A shared cache that stores a response produced by a bearer token may serve it to another user. Responses should include `Cache-Control: private` or `no-store` when they contain user-specific data. `Web-Fundamentals/HTTP-Caching-and-Conditional-Requests.md` covers caching concepts in that chapter.

> [!important]+ Header, not query string
>
> A token in a URL appears in browser history, server logs, proxy logs, and referrer headers. Always use the `Authorization` header. If a legacy client cannot set headers, treat that as a design problem rather than moving the token into the URL.

## 3. Security Analysis

Token theft is the primary threat. Because possession is enough, an attacker who copies the token gains access. Sources include logs, browser storage, malware, and network interception. Controls include TLS, short lifetimes, secure client storage, and log scrubbing.

Replay is possible until expiry. A stolen token can be used repeatedly. Short lifetimes reduce the window. A deny list or token version can cut it short, at the cost of external state. [[Token-Revocation-and-Rotation]] covers revocation options.

Accidental leakage through URLs is common. A developer may append the token to a link for convenience. It then spreads through history and logs. Strict server parsing that ignores query tokens does not remove the exposure, so clients must be reviewed too.

Cross-site request forgery differs from the cookie case. An `Authorization` header is not attached automatically by the browser, so a cross-site form cannot include it. This makes bearer tokens in headers naturally resistant to CSRF. A token stored in a cookie loses that property. [[Cookie-Based-Sessions]] explains the cookie behavior.

Token substitution occurs when a server accepts a token from an unexpected location, such as a header when it expected a cookie, or vice versa. If two paths exist, an attacker may exploit the weaker one. Define one accepted location and reject the others.

Scope overreach is a token-specific authorization flaw. A token with broad scopes can access more than the user intends. Issue the narrowest scopes needed and check them on every endpoint. [[OAuth-Scopes-and-Consent]] covers the OAuth side.

Proof-of-possession designs address theft directly. Mutual TLS binds the token to a client certificate. Demonstration of Proof-of-Possession (DPoP) binds it to a public key with a signed proof on each request. A stolen token cannot be used without the key. These are more complex but valuable for high-risk APIs.

The table below compares bearer transport options.

| Transport | CSRF exposure | Leakage risk | Client complexity |
|---|---|---|---|
| Authorization header | Low | Low if scrubbing | Medium |
| Cookie | High | Medium | Low |
| Query string | Low | High | Low but unsafe |
| Proof of possession | Low | Low | High |

Detection includes logging token metadata such as the subject, issuer, and a hash of the value. Alert on a token used from a new location or on repeated use after revocation. Never log the token itself.

Impact analysis is direct. A stolen bearer token grants access until expiry or revocation. For an administrative token, the impact is application-wide. Short lifetimes and proof-of-possession reduce the impact.

Limitations matter. A bearer token does not fix authorization bugs. It does not protect a token stored insecurely in a client. It does not stop phishing that captures the token. Defense remains layered.

## 4. Practical Implementation

Examples use localhost and dummy tokens.

### Django

Django REST Framework validates bearer tokens through an authentication class.

```python
# settings.py — local lab configuration
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication"
    ]
}
```

`JWTAuthentication` reads the `Authorization` header and validates the token. Dependencies are Django REST Framework and Simple JWT. Expected behavior is that a request with a valid bearer token is authenticated. A common error is accepting the token from a query parameter. Verify locally with `curl -H "Authorization: Bearer <token>"`.

A strict header parser illustrates the validation:

```python
# auth.py — local lab example
def extract_bearer(header):
    if not header or not header.startswith("Bearer "):
        return None
    value = header[len("Bearer "):].strip()
    if not value or len(value) > 4096:
        return None
    return value
```

This function accepts only the exact scheme and a bounded token length. Dependencies are none. Expected input is an `Authorization` header value. Expected output is the token or `None`. A common error is case-insensitive matching that accepts odd schemes. Verify locally with a small test function.

### Express.js

Express middleware can extract and verify the header.

```javascript
// bearer.js — local lab example
const jwt = require("jsonwebtoken");

function bearerAuth(req, res, next) {
  const header = req.headers.authorization || "";
  if (!header.startsWith("Bearer ")) {
    return res.status(401).set("WWW-Authenticate", "Bearer").json({ detail: "Unauthorized" });
  }
  const token = header.slice(7).trim();
  if (!token || token.length > 4096) {
    return res.status(401).set("WWW-Authenticate", "Bearer").json({ detail: "Unauthorized" });
  }
  try {
    req.user = jwt.verify(token, process.env.ACCESS_SECRET, {
      algorithms: ["HS256"],
      issuer: "lab-app"
    });
    return next();
  } catch (err) {
    return res.status(401).set("WWW-Authenticate", "Bearer error=invalid_token").json({ detail: "Unauthorized" });
  }
}
```

The middleware parses the header strictly and verifies the token with a fixed algorithm list. Dependencies are installed with `npm install jsonwebtoken`. Expected output is either a 401 with a challenge header or a populated `req.user`. A common error is omitting the algorithm list. Verify locally with a token created in the same lab.

The vulnerable pattern decodes without verifying:

```javascript
// VULNERABLE — do not use
const payload = JSON.parse(Buffer.from(token.split(".")[1], "base64").toString());
req.user = payload;
```

Any attacker can forge such a payload. The secure middleware above replaces it.

## 5. Advanced Topics

Proof of possession is the most important advanced topic. DPoP binds a token to a key pair held by the client. Each request carries a signed proof containing the method and URL. The server checks that the proof matches. A stolen token without the key is useless. Client support is growing but not universal.

Mutual TLS is another binding method. The client presents a certificate during the TLS handshake, and the token is bound to that certificate. This is common in service-to-service environments. It requires certificate management infrastructure.

Sender-constrained refresh tokens reduce theft of the most valuable credential. Combine rotation with a binding method where possible. [[Token-Revocation-and-Rotation]] covers rotation.

Token audience checking prevents a token issued for one service from being used at another. Every verifier must check that it is the intended audience. [[JWT-Claims]] explains the claim. A missing audience check is a common cross-service flaw.

Caching and bearer tokens need care. A shared proxy may cache a response that contains one user's data. Set `Cache-Control: private` or `no-store` on authenticated responses. Some systems include the token hash in cache keys, but that is fragile. Prefer not to cache authenticated responses.

Compliance frameworks may require short lifetimes and immediate revocation. Bearer tokens with a deny list or hybrid refresh design satisfy this. Show tests that revoke a token and confirm rejection.

Research on bearer alternatives is active. Proof-of-possession standards are maturing, and browser support for DPoP is improving. Until then, short lifetimes and careful storage are the practical controls.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify header parsing and verification with local requests. The token values shown are placeholders.

## Design Decisions and Trade-offs

The first decision is transport. An `Authorization` header is explicit and CSRF-resistant. A cookie is convenient for browsers but needs CSRF protection. A query string is convenient for legacy clients but leaks tokens everywhere. Prefer the header and fix clients that cannot use it.

The second decision is token lifetime. Short tokens reduce theft value but increase refresh traffic. Ten minutes is a common balance. Tie the value to how quickly you must revoke access.

The third decision is token format. A JWT is self-contained and fast to verify but exposes claims to the client. An opaque token hides claims but needs introspection. Choose based on whether services need to verify tokens locally.

The fourth decision is proof of possession. It strongly reduces theft value but adds client complexity. High-value APIs should adopt it when clients support it. For broad public APIs, short lifetimes remain practical.

The fifth decision is logging. A hash of the token supports correlation without exposing the value. Log claim metadata too. Define retention and restrict access to the logs.

The final decision is error responses. A 401 with a `WWW-Authenticate` header is standard. Do not reveal why the token failed in detail, because that helps an attacker probe. Keep the client message generic and log the reason internally.

## Practical Rules

- Send tokens in the `Authorization` header, never in URLs.
- Parse the header strictly and bound its length.
- Require TLS and reject tokens on plain HTTP.
- Scrub tokens from logs; log a hash instead.
- Check expiry, issuer, audience, and scopes on every request.
- Use short token lifetimes.
- Consider proof of possession for high-value APIs.
- Set `Cache-Control: private` on authenticated responses.

A final rule is to scan the codebase for token values in URLs and logs. A simple search for token variable names near logging calls catches many accidental leaks. Add the check to code review.

## Transport and Handling in Depth

The `WWW-Authenticate` header is part of the bearer specification. When a request lacks a token or presents an invalid one, the server returns status 401 and includes a challenge. The header names the scheme and may include an error code such as `invalid_token` or `insufficient_scope`. A well-formed challenge helps standards-compliant clients respond correctly. Keep the detail minimal: a client does not need to know whether the signature or the expiry failed.

Header parsing must handle real-world variation. Some clients send the scheme in different case, which the specification allows. Others add extra spaces. A strict parser can reject a legitimate client, while a loose parser can accept malformed values. Follow the specification: the scheme is case-insensitive, and the token is a single value after whitespace. Reject a header with two tokens rather than choosing one.

Token size limits matter. A JWT with many claims can be large, and a malicious client can send an enormous header. Set a maximum header size at the server or proxy. A value of a few kilobytes is ample for normal tokens. Reject larger requests before parsing.

Proxy and gateway configuration often determines what reaches the application. A reverse proxy may strip the `Authorization` header by default or log it verbatim. Review both behaviors. The header must reach the application, and its value must not reach the logs. Test through the real proxy, not only against the application directly.

Browser clients need special handling. JavaScript can attach a header to a fetch request, but it must first obtain the token. Storing that token in local storage exposes it to any script on the page. An `HttpOnly` cookie avoids script access but is sent automatically, which changes the CSRF properties. A common compromise keeps the access token in memory and the refresh token in a secure cookie. The refresh endpoint then needs CSRF protection.

Mobile clients should use platform storage. Both major mobile operating systems provide a keychain or keystore with access controls. Store the refresh token there and keep the access token in memory. On application restart, use the refresh token to obtain a new access token. Avoid writing tokens to application files or preferences.

Service-to-service clients often obtain tokens through the client credentials grant. The client secret itself is a long-lived credential and must be stored in a secret manager. The resulting access token is short-lived. Rotate the client secret on a schedule and restrict which workload identity can read it.

Request correlation is useful during incidents. Log a hash of the token along with the subject, issuer, and audience. Use a consistent hash so the same token maps to the same value across services. A token family identifier that survives refresh helps responders follow a session through several tokens. Never include the raw header in an error message or a support ticket.

Token revocation at scale needs a design. A deny list of token hashes works but requires a lookup on every request until tokens expire. A version claim checked against user state also adds a lookup. Short access token lifetimes keep both windows small. Choose the mechanism that matches the revocation requirement, and measure the added latency.

Finally, consider clock skew. A token with an expiry time is validated against the verifier's clock. If servers disagree by minutes, a token may be accepted too long or rejected too early. Use synchronized time and allow a small tolerance when validating time claims. Document the tolerance so it is not mistaken for a weakness. A tolerance of one or two minutes is common; a tolerance of hours effectively extends the token lifetime and should be treated as a design flaw. Add a test that issues a token with an expiry just inside the tolerance and confirms the verifier behaves as documented. This catches a configuration that was copied without review. Keep the same tolerance across all services that verify the same token, since a mismatched value creates inconsistent decisions that are hard to reproduce in testing and confusing during an incident when responders need clear answers.

## Summary

A bearer token grants access to whoever holds it. The `Authorization: Bearer` header is the standard transport. Because possession is enough, TLS, short lifetimes, log scrubbing, and careful storage are essential. Proof-of-possession designs reduce theft value. The next note covers [[JWT-Structure]].

## References

- [RFC 6750: The OAuth 2.0 Authorization Framework — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, 2012. Accessed 2026-11-26.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, 2012. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django REST Framework Authentication](https://www.django-rest-framework.org/api-guide/authentication/) — Django REST Framework project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
