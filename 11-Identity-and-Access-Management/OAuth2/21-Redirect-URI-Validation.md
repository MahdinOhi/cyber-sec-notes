---
title: Redirect URI Validation
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - redirect-uri
  - open-redirect
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Redirect URI Validation

> [!info]+ Key idea
>
> A redirect URI is the exact address where an authorization server may send a response. RFC 9700 requires exact string matching against a pre-registered URI. Wildcards, path prefixes, and user-supplied destinations turn the callback into an open redirector and allow an attacker to steal authorization codes.

## 1. Introduction

OAuth 2.0 (RFC 6749) uses a browser round trip to carry the authorization response back to the client. The client tells the authorization server where to send that response with the `redirect_uri` parameter. The authorization server then issues an HTTP redirect to that address, placing an authorization code or other response parameters in the query string or fragment.

This design creates a powerful primitive. The authorization server is willing to attach a credential to a URL. If an attacker can influence that URL, the credential goes to the attacker. Redirect URI validation is the control that keeps the destination under the client's control.

Historically, many implementations treated redirect URIs loosely. They allowed wildcards such as `https://example.com/*`, or they accepted any URI on a trusted host, or they compared only the scheme and host. Each of these shortcuts has produced real vulnerabilities. RFC 9700 (BCP 240, January 2025) states the rule clearly: the authorization server must require exact matching of the redirect URI against values registered in advance by the client. Clients must not register patterns.

> [!warning]+ Exact means exact
>
> `https://app.example.test/callback` and `https://app.example.test/callback/` are different strings. So are URLs that differ only in host case, port, percent encoding, or trailing slash. The server compares the whole string as registered. It does not normalise, and it does not guess.

## 2. Registration and request flow

During client registration, the client owner supplies one or more redirect URIs to the authorization server. The server stores them as exact strings. At authorization time, the client sends a `redirect_uri` parameter that must equal one of those strings.

```http
GET /authorize?response_type=code
    &client_id=lab-web-client
    &redirect_uri=https%3A%2F%2Fapp.example.test%2Foauth%2Fcallback
    &scope=read%3Aprofile
    &state=x9F2sK0pR8vT4wQ1mZ7cN6aE3bD5hJ1
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: as.example.test
```

If the parameter is absent and the client registered exactly one URI, the server may use it. If the client registered several URIs, the parameter is required. RFC 9700 recommends that clients register as few URIs as practical and that they always send the parameter explicitly, because explicit values make validation unambiguous.

```mermaid
flowchart TD
    A["Client registers exact redirect URI"] --> B["Authorization server stores string"]
    C["Client builds authorization request"] --> D["Client sends redirect_uri parameter"]
    D --> E{"Exact match with registered value"}
    E -->|"Yes"| F["Server redirects with code"]
    E -->|"No"| G["Server rejects request with error"]
    F --> H["Client validates state"]
    H --> I["Client exchanges code with PKCE verifier"]
```

The diagram shows that validation happens before any credential is attached. A rejected request never produces a code. This is the correct order: the authorization server must not issue a response to an unregistered destination and then hope the client cleans up.

## 3. What counts as a valid redirect URI

An exact string comparison is necessary but not sufficient. The registered string itself must be safe. A set of practical rules follows.

- Use HTTPS for web clients. Plain HTTP exposes the code to anyone on the network path.
- Use a dedicated path such as `/oauth/callback`, not a general page that also serves other content.
- Do not point the URI at a redirector, a URL shortener, or a path that forwards based on a query parameter.
- Do not register a wildcard. RFC 9700 prohibits pattern matching for client redirect URIs in the general case.
- For native applications, use a loopback address with an ephemeral port or a claimed HTTPS URI, following RFC 8252. Do not use a custom scheme that any application can register unless the platform gives the client exclusive control.
- Register separate redirect URIs for separate authorization servers when possible. This is one mitigation for mix-up attacks ([[27-Mix-Up-Attacks]]).

A loopback redirect URI for a desktop application looks like `http://127.0.0.1:49152/callback`. The port is chosen by the application at runtime and registered as a pattern only in the narrow, well-defined loopback case allowed by RFC 8252. This is an exception to the no-wildcard rule, and it exists because loopback traffic never leaves the host.

## 4. Attack mechanisms

### 4.1 Open redirector on the client domain

Suppose a client registers `https://app.example.test/*`. An attacker finds a page on that host that redirects to a URL supplied in a query parameter, for example `https://app.example.test/redirect?to=https://evil.example.net`. The attacker asks the authorization server to send the code to that address. Because it matches the wildcard, the server complies. The page forwards the code to the attacker, who exchanges it at the token endpoint using the client's credentials or, for a public client, using a verifier the attacker also controls.

Even without a wildcard, an open redirector on an allowed path can be abused if the server accepts extra query parameters and the application forwards based on them. Exact matching removes the wildcard case, but the client must also ensure that the callback path itself does not redirect.

### 4.2 Prefix and suffix confusion

A server that checks `startswith("https://app.example.test")` accepts `https://app.example.test.evil.example.net/callback`. A server that checks `endswith("/callback")` accepts `https://evil.example.test/callback`. A server that compares host names case-insensitively but does not check the scheme accepts `http://app.example.test/callback`. Each variant has been exploited. The only robust comparison is equality of the complete registered string after parsing is disallowed.

### 4.3 Subdomain takeover

A client registers `https://old-app.example.test/callback`. Later the DNS record for `old-app.example.test` is removed, and an attacker points that name to their own host. The redirect URI still matches exactly, so the authorization server sends codes to the attacker. Exact matching cannot detect this, because the problem is in the client's operational hygiene. Monitor registered redirect URIs and remove them when an application is retired.

### 4.4 Custom URI schemes on mobile

Early mobile OAuth implementations used custom schemes such as `myapp://callback`. On some platforms any installed application can claim a scheme. An attacker application that registers the same scheme can receive the authorization response. Modern guidance (RFC 8252) prefers claimed HTTPS schemes on Android and universal links on iOS, or the loopback interface for desktop applications. This is an area where platform behaviour changes, so verify against current platform documentation before deployment.

## 5. Security analysis

| Threat | Root cause | Consequence | Primary mitigation |
|---|---|---|---|
| Code theft via wildcard | Pattern matching in registration | Attacker exchanges code for token | Exact string matching |
| Code theft via open redirector | Callback path forwards to arbitrary URL | Credential crosses trust boundary | Dedicated non-redirecting callback path |
| Host prefix confusion | Partial string comparison | Code delivered to attacker host | Full string equality |
| Subdomain takeover | Stale registration | Code delivered to attacker-controlled host | Lifecycle management of registrations |
| Custom scheme hijack | Unclaimed scheme | Mobile app receives another app's response | Platform-claimed schemes, RFC 8252 |
| Mix-up via shared redirect | Same URI used at several AS instances | Code sent to wrong server | Per-AS redirect URIs, `iss` check |

The residual risk after exact matching is mostly operational. The client owner must keep control of the registered host and path. A redirect URI is a durable asset that needs inventory management, like a certificate or a domain name.

## 6. Practical implementation

### 6.1 Rejecting user-supplied redirect URIs

A frequent mistake is to accept `redirect_uri` from a login link and pass it through to the authorization server. That turns the client into an open redirector helper. The client should use a fixed, configured value.

```python
import os
from urllib.parse import urlencode

CALLBACK = os.environ["OAUTH_REDIRECT_URI"]  # exact registered string
AS_AUTHORIZE = os.environ["OAUTH_AS_AUTHORIZE_URL"]


def build_authorization_url(state: str, challenge: str) -> str:
    params = {
        "response_type": "code",
        "client_id": os.environ["OAUTH_CLIENT_ID"],
        "redirect_uri": CALLBACK,
        "scope": "read:profile",
        "state": state,
        "code_challenge": challenge,
        "code_challenge_method": "S256",
    }
    return f"{AS_AUTHORIZE}?{urlencode(params)}"
```

Explanation: the redirect URI comes from configuration, never from the incoming request. An attacker who adds `?redirect_uri=https://evil.example.net` to the login URL has no effect, because `build_authorization_url` ignores it. The `urlencode` function applies correct percent encoding so the registered string is transmitted exactly.

Prerequisites: Python 3.10+, environment variables set from a secret store, and a registered client at the authorization server. Install no extra package for this snippet; it uses the standard library. This code is `NOT_TESTED` here.

### 6.2 Server-side exact validation

An authorization server or gateway that validates callbacks must compare the full string. Do not parse and compare parts unless the specification explicitly allows it for a narrow case.

```python
import hmac
from typing import Iterable


def redirect_uri_is_registered(candidate: str, registered: Iterable[str]) -> bool:
    for allowed in registered:
        if hmac.compare_digest(candidate, allowed):
            return True
    return False
```

Explanation: `hmac.compare_digest` compares two strings in constant time. The function returns true only when the candidate equals one of the registered strings exactly. It does not lowercase, trim, or decode. If a client registers `https://app.example.test/callback`, a candidate with an extra trailing slash is rejected.

A production authorization server should not be written from scratch. Use a maintained product such as Keycloak, ORY Hydra, or a managed identity provider, and configure its redirect URI policy. The snippet above illustrates the comparison principle for a gateway or a review tool, not a full server.

### 6.3 Express client with fixed callback

```javascript
import express from "express";
import { randomBytes, createHash } from "node:crypto";

const app = express();
const REDIRECT_URI = process.env.OAUTH_REDIRECT_URI;
const CLIENT_ID = process.env.OAUTH_CLIENT_ID;

app.get("/login", (req, res) => {
  const verifier = randomBytes(32).toString("base64url");
  req.session.pkceVerifier = verifier;
  req.session.oauthState = randomBytes(32).toString("base64url");
  const challenge = createHash("sha256").update(verifier).digest("base64url");
  const url = new URL(process.env.OAUTH_AUTHORIZE_URL);
  url.searchParams.set("response_type", "code");
  url.searchParams.set("client_id", CLIENT_ID);
  url.searchParams.set("redirect_uri", REDIRECT_URI);
  url.searchParams.set("scope", "read:profile");
  url.searchParams.set("state", req.session.oauthState);
  url.searchParams.set("code_challenge", challenge);
  url.searchParams.set("code_challenge_method", "S256");
  res.redirect(url.toString());
});
```

Explanation: `process.env.OAUTH_REDIRECT_URI` is the exact registered string. The handler never reads a redirect URI from `req.query`. The PKCE verifier and state are stored in a server-side session; the verifier is never sent to the browser. Dependencies are `express`, `express-session`, and Node 20 or newer. Install with `npm install express express-session`. Set secure session cookies in production. This example is `NOT_TESTED` in this environment.

Common errors: a reverse proxy that rewrites the callback path causes an exact-match failure; a frontend that builds its own callback URL with a different trailing slash fails; a load balancer that terminates TLS and forwards `http://` URLs can confuse URI construction in frameworks that derive the callback from the request.

## 7. Advanced considerations

### 7.1 Multiple redirect URIs

Registering several URIs is legitimate for an application with separate staging and production deployments, or with several authorization servers. Keep the list small and document why each entry exists. Prefer different paths per environment and per authorization server. A per-AS callback such as `/oauth/callback/provider-a` both narrows the trust boundary and helps detect mix-up attacks.

### 7.2 Dynamic client registration

Some ecosystems allow clients to register at runtime. RFC 7591 defines dynamic client registration. Even there, the redirect URI supplied at registration is stored as an exact string and compared exactly later. Do not interpret a registration-time URI as a template. If an attacker can register a client with an arbitrary redirect URI, the authorization server must still bind that value to the specific `client_id`, so one client's URI cannot be used with another client's identifier.

### 7.3 Loopback ports and desktop applications

Desktop applications that use a loopback redirect URI bind to `127.0.0.1` on a random high port. The authorization server must allow the port to vary. RFC 8252 describes this narrow exception. The application should bind only to the loopback interface, not to all interfaces, and should stop listening as soon as it receives the response. A long-running listener on a predictable port lets another local process inject a response.

### 7.4 Redirect URI and token leakage

Authorization codes in query strings can leak through browser history, server logs, and referrer headers. State is also in the URL, but it is short lived and not useful without the session. Access tokens must never appear in a redirect URI. The implicit grant (response_type=token) placed tokens in the fragment and is now deprecated by RFC 9700. See [[19-Legacy-Grant-Types-and-Status]] and [[30-RFC-9700-OAuth-Security-BCP]].

### 7.5 Validation order

A robust client validates in this order: exact redirect URI (by using a fixed value), state match, issuer parameter when available, then code exchange with PKCE. An authorization server validates client identity, exact redirect URI, scope, and PKCE challenge before issuing a code. Skipping a step cannot be repaired by a later step, because each control covers a different attack.

## 8. Common mistakes and misconceptions

- Registering a wildcard and assuming the host part is safe.
- Accepting `redirect_uri` from the login link "for convenience".
- Comparing only the host name, or using a regular expression with an unanchored match.
- Forgetting that percent-encoded characters in the registered string are part of the string.
- Reusing one callback path for several applications on the same host without isolation.
- Leaving a staging redirect URI registered after the staging host is retired.
- Assuming HTTPS alone fixes redirect abuse. It protects transport, not destination.

## 9. Summary

Exact redirect URI matching is a short rule with a long history of violations. Register a small set of exact HTTPS strings, send the parameter explicitly, never accept it from user input, and keep the callback path free of redirects. Combine this control with state, PKCE, client authentication, and issuer checks. Treat each registered URI as a managed asset with an owner and a retirement process.

## 8. Background: how the rule evolved

Redirect URI handling is a good example of security guidance that changed after deployment experience. RFC 6749, published in 2012, already said that the authorization server should require exact matching and that the redirect URI must not include a fragment. It also allowed the server to use other means to validate the URI, which some implementers read as permission for pattern matching. Over the following years, researchers and incident responders found the attacks described above, and the guidance hardened.

RFC 9700, published in January 2025 as BCP 240, removed the ambiguity. It states exact string matching as a requirement and explicitly warns against pattern matching and open redirectors. It also connects redirect URI handling to other controls: PKCE, state, client authentication, and issuer identification. The practical effect is that a modern authorization server should reject any authorization request whose `redirect_uri` is not byte-for-byte equal to a registered value.

For a learner, the important lesson is that a protocol specification can be necessary but incomplete. RFC 6749 defined the mechanics of OAuth 2.0 correctly for its time, but the security ecosystem needed a separate best current practice document to describe how to deploy those mechanics safely. When you read an older tutorial that recommends wildcard redirect URIs, you are reading pre-BCP guidance.

> [!important]+ Version awareness
>
> Always check whether a deployment follows RFC 9700. A product that supports only wildcard redirect matching needs configuration changes or replacement, not a careful explanation of why the wildcard is harmless.

## 9. Worked example of an open redirector attack

The following walkthrough uses synthetic names and an isolated lab. It shows why exact matching matters more than any other single callback control.

Setup: a client registers `https://lab-app.example.test/*`. The host `lab-app.example.test` serves a page at `/go?next=` that reads the `next` query parameter and issues a redirect to it. This is a common pattern in web applications that want to return a user to a previous page after login.

Step 1: the attacker registers their own client at the same authorization server, or obtains a code from the target client for an account they control. The attacker wants the target client to accept a code that belongs to them.

Step 2: the attacker asks the authorization server to send the response to `https://lab-app.example.test/go?next=https://attacker.example.net/collect`. Because the registered value is a wildcard, the server accepts it and appends the code to that URL.

Step 3: the `/go` page on the client host forwards the browser to `https://attacker.example.net/collect?code=...`. The code now sits in the attacker's server logs.

Step 4: the attacker exchanges the code. If the client is confidential and the attacker cannot obtain its secret, this step may fail. If the client is public, or if the attacker also steals the secret, the attacker obtains an access token bound to the target client's identity.

If the client had registered only `https://lab-app.example.test/oauth/callback`, step 2 would fail at the authorization server. No code would be issued, and the `/go` page would never be involved. This is why the registration rule is the primary control and the open redirector is a secondary finding.

Detection in a lab: review the authorization server's authorization request logs for `redirect_uri` values that contain an unexpected query parameter or path. Review web server logs for requests to redirector paths with external destinations. A well-configured server records rejected requests with a reason code, which makes this review straightforward.

## 10. Detailed validation checklist

Use this checklist during design review and penetration testing of an OAuth client or authorization server.

1. Registration contains exact strings with scheme, host, port, and path. No `*` and no regular expressions.
2. Every authorization request from the client sends `redirect_uri` explicitly, and the value is taken from configuration, not user input.
3. Every callback path is dedicated to OAuth processing and performs no forwarding based on query parameters.
4. The authorization server compares the full string using exact equality and rejects all other values before issuing a code.
5. The client validates state on the callback and deletes it after use.
6. The client validates the `iss` parameter when the authorization server supports RFC 9207.
7. The client uses PKCE with the S256 method and verifies the code challenge binding during exchange.
8. Confidential clients authenticate at the token endpoint with a method that does not place secrets in URLs.
9. Native clients use loopback or platform-claimed HTTPS URIs, not unclaimed custom schemes.
10. Each registered URI has an owner and is removed when the application is decommissioned.
11. TLS is enforced on all HTTPS redirect URIs, and HSTS is configured on the client host.
12. Logs record rejected redirect URI attempts without recording full codes or tokens.

A client that fails item 2 cannot be rescued by item 4 if the authorization server is permissive. Both sides must enforce the rule. In a federated environment where the client does not control the authorization server, item 2 is the control the client team can guarantee.

## 11. Multi-tenant and multi-provider clients

A software-as-a-service application that serves many tenants often connects to many customer-managed authorization servers. In that situation, the client cannot pre-register a static callback at every server unless the customer does it manually. Two patterns are common.

The first pattern uses one callback path that encodes the tenant or provider identifier, for example `https://saas.example.test/oauth/callback/tenant-42`. Each authorization server receives its own exact URI. When a callback arrives, the client extracts the tenant from the path, then validates state and issuer against that tenant's configuration. This limits cross-provider confusion because a response intended for one tenant cannot be delivered to another tenant's callback.

The second pattern uses dynamic client registration per tenant, with exact redirect URIs supplied at registration time. The client stores the registered URI and the issuer together. On callback, it looks up the transaction by state and confirms that the issuer and redirect URI match the stored record.

Both patterns require that the client never chooses the callback from data in the callback request itself. The callback path is part of the transaction record created before the redirect. If the client derives the provider from a query parameter in the callback URL, an attacker can change that parameter and route the response to a different configuration.

## 12. Token lifecycle perspective

Redirect URI validation is the first link in the token lifecycle. It controls where the authorization code is delivered. The rest of the lifecycle continues with code exchange, access token issuance, refresh token storage, revocation, and expiry. A flaw at the redirect stage cannot be corrected later: once a code reaches an attacker, the attacker needs only the client credentials or PKCE verifier to obtain a token.

```mermaid
flowchart TD
    A["Register exact redirect URI"] --> B["Send authorization request"]
    B --> C["Validate exact match at AS"]
    C --> D["Issue authorization code"]
    D --> E["Validate state and issuer at client"]
    E --> F["Exchange code with PKCE and client auth"]
    F --> G["Issue access and refresh tokens"]
    G --> H["Use access token at resource server"]
    H --> I["Refresh or revoke tokens"]
```

The diagram places redirect validation before code issuance. A later section of this domain covers the full token lifecycle in [[11-Token-Lifecycle]], and the related security controls are collected in [[30-RFC-9700-OAuth-Security-BCP]].

## 13. Testing redirect URI validation

In an authorized lab, test both sides of the rule.

Client tests:

1. Append an extra `redirect_uri` parameter to the login URL and confirm that the client ignores it.
2. Confirm that the authorization request captured in the browser network panel contains the configured callback exactly, including encoding.
3. Confirm that the callback handler performs no redirect when extra query parameters are present.
4. Confirm that state is checked before any token exchange.

Authorization server tests:

1. Submit an authorization request with a redirect URI that differs only by a trailing slash. Expect rejection.
2. Submit a URI with a different port. Expect rejection.
3. Submit a URI with a wildcard. Expect rejection.
4. Submit a URI with a valid prefix and malicious suffix. Expect rejection.
5. Submit a URI from another registered client. Expect rejection, because URIs are bound to a client identifier.

Record the request and the response status, not the full code. These checks are `NOT_TESTED` here; they are a procedure for a local lab such as [[Local-Authorization-Server-Lab]].

## References

- [RFC 6749 — The OAuth 2.0 Authorization Framework, Section 3.1.2.3](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8252 — OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF. Accessed 2026-11-27.
- [RFC 7591 — OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591) — IETF. Accessed 2026-11-27.
- [RFC 9207 — OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [OWASP — Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
