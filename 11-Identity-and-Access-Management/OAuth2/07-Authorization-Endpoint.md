---
title: Authorization Endpoint
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - authorization-endpoint
  - front-channel
  - pkce
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 7636
---

# Authorization Endpoint

> [!info]+ Key idea
>
> The authorization endpoint is the user-facing part of OAuth 2.0. It receives the browser, authenticates the resource owner, collects consent, and returns an authorization code. Because it operates on the exposed front channel, every parameter must be validated against the client registration.

> [!warning]+ Codes only, no tokens
>
> A modern authorization endpoint must not return access tokens in the redirect. RFC 9700 states that the implicit grant SHOULD NOT be used. Use `response_type=code` with PKCE.

## Introduction

RFC 6749 defines the authorization endpoint as the endpoint where the resource owner grants access. It is reached through the user agent, which is normally a browser. The client does not call this endpoint itself. It builds a URL and navigates the browser to it.

This arrangement has a purpose. The password, passkey, or multi-factor prompt is entered at the authorization server, not at the client. The client never sees the credential. The browser then carries the result back to the client's registered redirect URI.

The endpoint must do several jobs in sequence. It identifies the client from the request. It validates every parameter against the registration record. It authenticates the user. It obtains consent. It creates a single-use code. It redirects the browser with that code. Each job is a security check point.

[[08-Token-Endpoint]] covers the back-channel endpoint that redeems the code. [[21-Redirect-URI-Validation]] examines redirect validation in detail.

## Request parameters

An authorization request is an HTTPS GET with query parameters. The following table lists the parameters used in the recommended code flow.

| Parameter | Required | Meaning |
|---|---|---|
| `response_type` | Yes | `code` for the authorization code grant |
| `client_id` | Yes | Registered client identifier |
| `redirect_uri` | Conditionally | Exact callback address |
| `scope` | No | Space-separated requested permissions |
| `state` | Recommended | Client-generated binding value |
| `code_challenge` | For PKCE | Hash of the verifier |
| `code_challenge_method` | For PKCE | `S256` |
| `resource` | Recommended | Target resource per RFC 8707 |
| `nonce` | For OpenID Connect | Replay protection for the ID token |

The `nonce` parameter belongs to OpenID Connect, not to plain OAuth 2.0. A client that uses OpenID Connect should include it. [[01-OpenID-Connect-Fundamentals]] explains the difference.

## The response type

The `response_type` parameter selects what the authorization endpoint returns. The value `code` requests an authorization code. It is the only value a modern client should use.

The value `token` requests an access token in the redirect. That is the implicit grant, which RFC 9700 states SHOULD NOT be used. A value containing `id_token` belongs to OpenID Connect hybrid flows and also carries front-channel exposure concerns. A server that follows current practice rejects these values for ordinary OAuth 2.0 clients.

The authorization server must check the requested response type against the client's registration. A client registered for `code` only must be rejected if it asks for `token`. This prevents a downgrade from a safe flow to an unsafe one.

## Redirect URI validation

The `redirect_uri` parameter is the address where the browser will be sent. RFC 6749 requires it when multiple redirect URIs are registered. RFC 9700 requires the authorization server to compare the supplied value with a registered value using exact string matching.

Exact matching means byte-for-byte equality after the normal URL parsing used by the server. It must not allow a different path, a different host, an added query parameter, or a different case in the host name. It must not accept a prefix. A value of `https://app.synthetic.example/callback` must not match `https://app.synthetic.example/callback/evil`.

Wildcards are dangerous. A registered pattern such as `https://*.synthetic.example/callback` could match a host controlled by an attacker. A wildcard also makes the meaning of exact matching unclear. Register each callback address separately.

> [!important]+ Why exact matching matters
>
> An authorization code is a bearer-like value on the front channel. If an attacker can make the authorization server send it to a different address, the attacker can redeem it. Redirect validation is one of the most important checks in the whole protocol.

## Scope and resource

The `scope` parameter lists the permissions the client wants. The authorization server checks each requested scope against the set allowed for the client. Unknown scopes produce an `invalid_scope` error. The server may grant fewer scopes than requested, but it must not grant more.

The `resource` parameter from RFC 8707 names the target resource. The authorization server uses it to set the audience of the token that will later be issued. A client that calls several APIs should send a separate request for each one.

The authorization server should present the scopes to the user in understandable language. A raw scope string is not enough for a meaningful consent decision.

## State and PKCE

The `state` parameter is generated by the client before the request. The authorization server echoes it in the response. The client compares the returned value with the stored one. A mismatch means the response may have been injected by an attacker.

The `code_challenge` and `code_challenge_method` parameters activate PKCE. The client generates a random verifier, computes a hash, and sends the hash as the challenge. The verifier stays on the client. At the token endpoint the client presents the verifier. The authorization server recomputes the hash and compares.

RFC 7636 defines the S256 method as BASE64URL of the SHA-256 digest of the verifier. RFC 9700 requires authorization servers to support PKCE and to mitigate downgrade attempts. It also states that the plain method MUST NOT be used and that S256 is the only method that does not expose the verifier. The endpoint must reject a request whose challenge method is `plain`.

## User authentication and consent

After validating the request, the endpoint must deal with the human. If no user session exists, the server authenticates the user. OAuth 2.0 does not prescribe how. A deployment may use a password, a passkey, a certificate, or a multi-factor method. [[01-Authentication-Fundamentals]] covers authentication concepts.

The endpoint then checks whether consent is needed. If a valid grant already covers the requested client and scopes, the server may skip the consent screen. Otherwise it presents a decision. The screen should show the client name from the registration record, not a name supplied in the request.

The endpoint must bind the consent decision to the specific request. A user approving a read-only scope must not thereby approve a write scope requested later. The server records the granted scopes and the time.

## Successful response

A successful response is an HTTP redirect to the registered redirect URI. The query string contains the code and the echoed state. If the server follows RFC 9207, it also contains the issuer identifier.

The code must be short-lived and single-use. RFC 6749 recommends a maximum lifetime of ten minutes. The server stores the code with a reference to the client, the redirect URI, the scopes, the challenge, and the user.

The browser follows the redirect. The client page reads the parameters. It checks state and issuer before it uses the code. It then switches to the back channel.

## Error responses

If the request fails, the server redirects to the redirect URI with error parameters. Standard values include the following.

- `invalid_request` for a malformed request.
- `unauthorized_client` for a client that is not allowed to use this response type.
- `access_denied` when the user refuses.
- `unsupported_response_type` when the response type is not supported.
- `invalid_scope` when a scope is invalid.
- `server_error` and `temporarily_unavailable` for server-side problems.

If the redirect URI itself is invalid, the server must not redirect. It should display an error page to the user instead. Redirecting to an unregistered address would itself be an open redirect vulnerability.

## Response modes

RFC 6749 defines query and fragment response modes. For the code grant, the query mode is the correct choice. A code in a fragment is not sent to the server and complicates the client. RFC 9700 recommends avoiding fragment encoding for authorization codes.

OpenID Connect adds a `form_post` response mode that returns parameters in an HTML form. Some clients use it to avoid exposing values in URLs. It is an extension and must be supported by both sides.

## The front-channel sequence

The diagram below shows how messages move through the browser. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  C["Client builds authorization request"] -->|"browser navigation"| B["User agent"]
  B -->|"GET with client id, code challenge, state, scope"| AZ["Authorization endpoint"]
  AZ -->|"validate client and redirect URI"| CHK["Registration checks"]
  AZ -->|"authenticate user"| U["Resource owner"]
  AZ -->|"collect consent for scopes"| U
  AZ -->|"redirect with code, state, issuer"| B
  B -->|"callback to registered URI"| C
  C -->|"check state and issuer"| V["Client validation step"]
```

The diagram shows why the front channel is exposed. Every arrow that touches the user agent can be observed. The design compensates by making the code useless without the verifier and by binding the response with state.

## Threats at the endpoint

Three attack families dominate endpoint security.

Open redirect. An attacker supplies a redirect URI under their control. Exact matching prevents it.

Authorization code interception. An attacker reads the code from browser history or logs. PKCE prevents redemption without the verifier.

Mix-up. An attacker manipulates the client so it sends the request to one authorization server and receives a response shaped by another. The issuer parameter from RFC 9207 lets the client detect this. RFC 9700 recommends its use.

A fourth issue is request parameter pollution. An attacker supplies two `client_id` values or two `redirect_uri` values and hopes different components read different ones. The endpoint should reject requests with duplicate critical parameters.

## Practical example: constructing a request

The example below builds an authorization URL in JavaScript for a browser client. It uses Web Crypto to create the PKCE verifier and challenge. No external dependency is required for the hash.

```javascript
function base64UrlEncode(bytes) {
  let binary = "";
  for (const byte of bytes) binary += String.fromCharCode(byte);
  return btoa(binary).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
}

async function createPkce() {
  const random = new Uint8Array(32);
  crypto.getRandomValues(random);
  const verifier = base64UrlEncode(random);
  const digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(verifier));
  return { verifier, challenge: base64UrlEncode(new Uint8Array(digest)) };
}

async function buildAuthorizationUrl(config) {
  const pkce = await createPkce();
  const state = base64UrlEncode(crypto.getRandomValues(new Uint8Array(32)));
  sessionStorage.setItem("oauth_verifier", pkce.verifier);
  sessionStorage.setItem("oauth_state", state);

  const url = new URL(config.authorizationEndpoint);
  url.searchParams.set("response_type", "code");
  url.searchParams.set("client_id", config.clientId);
  url.searchParams.set("redirect_uri", config.redirectUri);
  url.searchParams.set("scope", config.scope);
  url.searchParams.set("state", state);
  url.searchParams.set("code_challenge", pkce.challenge);
  url.searchParams.set("code_challenge_method", "S256");
  url.searchParams.set("resource", config.resource);
  return url.toString();
}
```

Purpose: produce a compliant authorization request with S256 PKCE and state.

Prerequisites: a browser with Web Crypto, an HTTPS authorization endpoint, and a registered redirect URI. Store the verifier and state in session storage only for the duration of the flow.

Dependencies: none.

Explanation: `createPkce` generates 32 random bytes, encodes them as a URL-safe string, and hashes them with SHA-256. The challenge is the encoded hash. `buildAuthorizationUrl` stores the verifier and state, then sets every required parameter. The `S256` method is used because the plain method exposes the verifier.

Expected output format: a URL string that navigates the browser to the authorization endpoint.

Error handling: `crypto.subtle` is available only in a secure context. A missing configuration value should fail before the redirect.

Security considerations: never store the verifier in a cookie that is sent to a different site. Clear both values after the callback. Do not reuse a verifier.

Limitations: the example does not implement the callback handler. It was not executed while writing this note, so no result is claimed. Treat the output description as illustrative.

## Operational considerations

The authorization endpoint is a high-value target. It should be monitored for request volume, failed validations, and unusual redirect URI values. Repeated `invalid_scope` errors may indicate a misconfigured client or a scanning attempt.

Session management at the endpoint matters. A session that lasts too long allows an attacker with device access to approve requests silently. A session that is too short annoys users. Many providers require re-authentication for sensitive scopes.

The endpoint should support safe error pages. Displaying raw parameter values can leak information. Displaying a generic message with a request identifier is safer.

## Request validation in detail

Validation at the authorization endpoint happens before any user interaction. This order prevents an attacker from using the server to display a convincing consent screen for a malicious request.

The endpoint first parses the request and rejects duplicate critical parameters. Two `client_id` values or two `redirect_uri` values are treated as an attack. Many web frameworks merge duplicate parameters silently, so the endpoint code must inspect the raw parameter list.

The endpoint then looks up the client identifier. An unknown identifier produces an error page, not a redirect. A redirect to an unverified address would be unsafe.

The endpoint checks the redirect URI with exact string matching. It also verifies that the URI uses HTTPS. A plain HTTP callback exposes the code to anyone on the network path. Native applications may use loopback addresses or registered custom schemes under stricter rules.

The endpoint checks the response type against the registration. It checks that every requested scope is known and allowed for this client. It checks the code challenge method and rejects `plain`.

Finally, if the request includes a resource indicator, the endpoint verifies that the client is allowed to target that resource. A client that can name any audience may obtain tokens for services it was never approved to use.

Only after all checks pass does the endpoint authenticate the user.

## Session management at the authorization endpoint

The endpoint maintains its own session with the user. This session is separate from the client's session. Confusing the two is a common design error.

The authorization server session proves that the user authenticated at that server. It may persist across many client requests. A user who signs in once can approve several applications without entering a password each time. The client session proves that the user has an account at the client. The two sessions have different lifetimes and different purposes.

A sensitive scope may require fresh authentication even when a valid server session exists. The authorization server can check the time since authentication and prompt again. OpenID Connect exposes this as `auth_time` in the ID token.

The session cookie at the authorization endpoint should be scoped to the authorization server domain. It should use secure and HTTP-only attributes. A client must never be able to read it.

## Mix-up attacks and the issuer parameter

A mix-up attack manipulates the client into treating one authorization server as another. The attacker may control one of several servers the client supports. The client sends a request to the attacker's server but receives a response that causes it to call the honest server, or the reverse.

RFC 9207 defines the `iss` parameter in the authorization response. The client compares it with the issuer it expected for that request. A mismatch stops the flow. RFC 9700 recommends that authorization servers send this parameter and that clients check it.

The issuer value must be an HTTPS URL that exactly matches the value in the server metadata. A client that accepts a similar-looking value is still vulnerable. Compare strings exactly.

The issuer check complements state. State binds a response to a request. The issuer check identifies which server produced the response. Both are needed when a client works with more than one authorization server.

## Practical example: checking the callback

The example below shows a callback handler in JavaScript. It reads the parameters and checks state and issuer before it uses the code.

```javascript
async function handleCallback(expectedIssuer, tokenEndpoint, clientId, redirectUri) {
  const params = new URLSearchParams(window.location.search);
  const code = params.get("code");
  const state = params.get("state");
  const issuer = params.get("iss");
  const savedState = sessionStorage.getItem("oauth_state");
  const verifier = sessionStorage.getItem("oauth_verifier");

  if (!code || state !== savedState) {
    throw new Error("Authorization response failed validation");
  }
  if (issuer && issuer !== expectedIssuer) {
    throw new Error("Authorization response came from an unexpected issuer");
  }
  sessionStorage.removeItem("oauth_state");
  sessionStorage.removeItem("oauth_verifier");

  const body = new URLSearchParams({
    grant_type: "authorization_code",
    code: code,
    redirect_uri: redirectUri,
    client_id: clientId,
    code_verifier: verifier
  });

  const response = await fetch(tokenEndpoint, {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: body
  });
  if (!response.ok) throw new Error("Token exchange rejected");
  return response.json();
}
```

Purpose: validate the authorization response and exchange the code.

Prerequisites: a browser client that completed the request builder, and a token endpoint that accepts public clients with PKCE.

Dependencies: none beyond browser APIs.

Explanation: the handler compares state with the stored value. It checks the issuer when present. It clears both stored values so they cannot be reused. It posts the code and verifier to the token endpoint.

Expected output format: the parsed token response object.

Error handling: validation failures throw before any token request is sent.

Security considerations: never place the code or verifier in analytics or logs. Do not store the resulting access token in local storage where script can read it indefinitely.

Limitations: this handler does not validate the returned token. It was not executed while writing this note, so no captured output is claimed.

## Common mistakes

A common mistake is accepting a redirect URI from the request without checking registration. Another is using the plain PKCE method. A third is returning an access token in the fragment because an old tutorial recommended it.

A fourth mistake is trusting the client name from the request on the consent screen. The name must come from the registration record. A fifth is omitting state and relying only on PKCE. PKCE protects the code exchange, while state binds the redirect to the user's session. Use both.

## Endpoint hardening checklist

A deployment should confirm the following controls. HTTPS is enforced and certificate validation is correct. Duplicate critical parameters are rejected. Redirect URIs are matched exactly against the registration. Unknown scopes are rejected. The response type is checked against the registration. PKCE is required for public clients and the plain method is rejected. State is echoed. The issuer parameter is included when supported. Error pages never display raw parameter values. Request volume and validation failures are monitored.

## Review questions

1. Which checks happen before user authentication?
2. Why must duplicate parameters be rejected?
3. What does the issuer parameter protect against?
4. Why should error pages avoid raw parameter values?
5. Which response type should a modern client use?

## Relationship to user authentication

OAuth 2.0 does not define how the endpoint authenticates a user. An organization can use a password, a passkey, a certificate, or a multi-factor method. The choice belongs to the authentication domain, not to the OAuth protocol. [[01-Authentication-Fundamentals]] explains the available factors.

A strong authentication method at this endpoint benefits every client that uses it. A client cannot bypass the method by changing its code. This is one reason the authorization endpoint is a valuable central control.

## Endpoint availability and scaling

The authorization endpoint handles interactive traffic. A failure affects every user trying to sign in. A deployment should scale it independently of the token endpoint and should monitor latency and error rates. Session state must be shared across instances so a user is not forced to authenticate again after a load balancer moves the request.

## Full request and response checklist

A client developer can use the following checklist before shipping. The request must use HTTPS. The response type must be `code`. The client identifier must be registered. The redirect URI must match exactly. The scope set must be minimal. State must be unpredictable and stored. A PKCE challenge must use S256. A resource indicator should be included when the token targets one API. The callback must check state and the issuer before using the code. The verifier must be sent only on the back channel. All temporary values must be cleared after the exchange.

A missing item in this list maps to a specific attack. Omit HTTPS and the request can be intercepted. Omit exact redirect matching and codes can be stolen. Omit state and a forged response can be accepted. Omit PKCE and a code can be redeemed by an observer. Omit the issuer check and a mix-up may go unnoticed.

## Summary

The authorization endpoint authenticates the user, collects consent, and issues a code. It validates every parameter against the registration record. Exact redirect URI matching, S256 PKCE, state, and issuer identification are the core defences. Never return access tokens from this endpoint.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Response Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
