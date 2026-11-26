---
title: OAuth Implementation Mistakes
aliases:
  - OAuth 2.0 Mistakes
  - OAuth Misconfigurations
tags:
  - web-security
  - authentication
  - oauth
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OAuth Implementation Mistakes

> [!info]+ Key idea
>
> OAuth 2.0 is an authorization framework, not an authentication protocol. Mistakes such as missing state checks, loose redirect validation, absent PKCE, and accepting tokens without checking audience or issuer let an attacker steal codes or tokens and act as a user. OpenID Connect adds the identity layer that many applications actually need.

## 1. Definition and purpose

OAuth 2.0 (defined in RFC 6749) lets an application obtain limited access to a resource without handling the user's password. A user grants permission at an authorization server, which issues an authorization code. The application exchanges that code for an access token and calls the resource server.

The purpose is delegated authorization. A photo printing service can access photos without learning the user's password. OpenID Connect (OIDC), built on OAuth 2.0, adds an ID token that tells the client who the user is. Many developers use OAuth 2.0 for login even though they want authentication. That confusion causes several of the mistakes below.

> [!note+] Roles
>
>The resource owner is the user. The client is the application asking for access. The authorization server issues tokens. The resource server holds the protected data and accepts tokens. Proof Key for Code Exchange (PKCE, pronounced "pixy") is a protection for clients that cannot keep a secret, such as mobile and browser apps. The `state` value is a random string that ties a callback to the request that started it.

## 2. Fundamentals: the authorization code flow

The safest common flow is Authorization Code with PKCE.

1. The client creates a random `code_verifier` and derives a `code_challenge` from it.
2. The client sends the user to the authorization server with the challenge, a random `state`, the client identifier, and a redirect URI.
3. The user authenticates and consents at the authorization server.
4. The server redirects back to the registered redirect URI with a code and the same `state`.
5. The client checks `state`, then exchanges the code plus the verifier for tokens.
6. The authorization server checks the verifier against the challenge and issues tokens.
7. The client uses the access token at the resource server and validates it there.

```mermaid
sequenceDiagram
  participant U as User Browser
  participant C as Client App
  participant AS as Authorization Server
  participant RS as Resource Server
  C->>U: Redirect with state and code_challenge
  U->>AS: GET authorize with parameters
  AS->>U: Show login and consent
  U->>AS: Submit credentials
  AS->>U: Redirect to registered URI with code and state
  U->>C: Deliver callback
  C->>C: Compare state with stored value
  C->>AS: Exchange code plus code_verifier
  AS->>AS: Verify verifier against challenge
  AS->>C: Return access token and optional ID token
  C->>RS: Call API with access token
  RS->>RS: Verify signature issuer audience expiry scopes
  RS->>C: Return protected data
```

The diagram shows every validation point. The client checks `state`. The authorization server checks the verifier. The resource server checks the token. Missing any check creates an attack path.

## 3. Technical internals: where mistakes happen

### Missing or weak state

Without `state`, an attacker can start a flow for their own account and trick the victim's browser into completing it. The client then receives a code for the attacker's account and logs the victim in as the attacker. This is a login cross-site request forgery. Use a random value with at least 128 bits, bind it to the browser session, and compare it on callback with a constant-time check.

### Open redirect and loose redirect URI matching

If the authorization server accepts any redirect URI supplied by the client, an attacker can send the code to their own site. Register exact URIs and compare precisely. Avoid wildcard matching. See [[Open-Redirects]].

### Missing PKCE

An attacker who intercepts an authorization code can exchange it if no verifier is required. PKCE binds the code to the client that started the flow. Use it for all clients, including confidential server applications.

### Implicit flow

The implicit flow returns tokens directly in a URL fragment. Tokens in URLs leak through history and referrer headers. Modern guidance recommends Authorization Code with PKCE instead. Avoid the implicit flow in new applications.

### Token validation gaps

A resource server that accepts a token without checking signature, issuer, audience, expiry, and scopes will honour tokens meant for other services or issued by other parties. See [[JWT-Implementation-Mistakes]] for the verification gate.

### Confusing access tokens and ID tokens

An access token is for an application programming interface (API). An ID token is proof of identity for the client. Treating an access token as proof of login, or using an ID token to call an API, causes authorization errors. Validate each token for its purpose.

### Scope and consent abuse

Requesting overly broad scopes gives the client more power than needed. An attacker who compromises the client gains those scopes. Request the minimum and check the `scope` claim on the resource server.

### Missing nonce in OpenID Connect

The `nonce` value binds an ID token to the authentication request, like `state` binds the code. Omitting it allows replay of an ID token. Use a random nonce and compare it with the value in the ID token.

## 4. Root cause and affected components

The root cause is treating OAuth as a simple redirect rather than a security protocol with several bindings. Each parameter exists to stop a specific attack. Dropping a parameter removes that defence.

Affected components:

- Client callback handler: missing state or nonce validation.
- Authorization server: loose redirect URI registration and matching.
- Client token exchange: missing PKCE verifier or client secret.
- Resource server: incomplete token validation.
- Frontend: tokens stored in local storage where scripts can read them.
- Session layer: logging a user in based on an access token without verifying it.

## 5. Prerequisites and impact

The attacker needs a way to trigger or intercept a flow. That may be a crafted link sent to the victim, control of a malicious client registered with the same provider, or a script injection flaw. They do not need the victim's password.

Impact is account takeover in the client, access to protected APIs, or unauthorized access to a resource server. If the client is an administrative console, the impact can be full control.

## 6. Request and response flow

An illustrative authorization request:

```http
GET /authorize?response_type=code
&client_id=lab-client
&redirect_uri=http%3A%2F%2F127.0.0.1%3A3000%2Fcallback
&scope=openid%20profile
&state=random-128-bit-value
&code_challenge=derived-value
&code_challenge_method=S256 HTTP/1.1
Host: 127.0.0.1:8080
```

An illustrative callback:

```http
GET /callback?code=issued-code&state=random-128-bit-value HTTP/1.1
Host: 127.0.0.1:3000
```

The client must compare the returned `state` with the stored value before exchanging the code. These examples use a lab host and dummy identifiers.

## 7. Detection

Testing in an authorized lab:

1. Start a flow and alter the `state` in the callback. The client must reject it.
2. Register two redirect URIs and try to send the code to the unregistered one. The authorization server must reject it.
3. Perform a code exchange without the PKCE verifier. It must fail.
4. Replay a used authorization code. It must fail.
5. Send a token with the wrong audience to the resource server. It must be rejected.
6. For OIDC, alter the `nonce` in the ID token. It must be rejected.
7. Confirm tokens are not present in browser history or URLs after callback.

Illustrative state check in JavaScript:

```javascript
// CORRECTED - constant-time state comparison outline.
const crypto = require("crypto");

function safeEqual(a, b) {
  const x = Buffer.from(a);
  const y = Buffer.from(b);
  if (x.length !== y.length) return false;
  return crypto.timingSafeEqual(x, y);
}

app.get("/callback", (req, res) => {
  const expected = req.session.oauthState;
  if (!expected || !safeEqual(expected, req.query.state || "")) {
    return res.status(400).send("State mismatch");
  }
  delete req.session.oauthState;
  // safe to exchange the code now
});
```

The stored state should be random and bound to the session. `timingSafeEqual` avoids an obvious timing side channel. This is illustrative lab code.

## 8. Prevention and mitigation

### Prevention

- Use Authorization Code flow with PKCE for every client.
- Generate a random `state` with at least 128 bits and bind it to the browser session.
- Use a random `nonce` for OIDC and validate it in the ID token.
- Register exact redirect URIs and compare them byte for byte.
- Validate tokens fully: signature, algorithm, issuer, audience, expiry, and scopes.
- Separate access token and ID token handling.
- Request the minimum scopes.
- Store tokens away from scripts, preferably in HttpOnly cookies with CSRF protection.
- Reuse a maintained OAuth library rather than implementing the protocol by hand.

### Mitigation

If a flaw is found, rotate client secrets, revoke outstanding tokens and codes, correct redirect registration, and force re-authentication for affected users. Review logs for callbacks with mismatched state or unexpected redirect URIs.

## 9. Practical implementation

### Vulnerable Express.js callback

```javascript
// VULNERABLE - lab demonstration only.
app.get("/callback", async (req, res) => {
  const code = req.query.code;
  const tokens = await exchangeCode(code);      // no state check, no PKCE
  req.session.accessToken = tokens.access_token;
  req.user = decodePayload(tokens.id_token);    // decode without verify
  res.redirect("/dashboard");
});
```

The handler accepts any code and trusts an unverified ID token. An attacker can supply a code from their own session.

### Corrected Express.js callback

```javascript
// CORRECTED - state, PKCE, and verified tokens.
const { generators } = require("openid-client");

app.get("/login", (req, res) => {
  const state = generators.state();
  const verifier = generators.codeVerifier();
  const challenge = generators.codeChallenge(verifier);
  req.session.oauthState = state;
  req.session.codeVerifier = verifier;
  res.redirect(client.authorizationUrl({
    scope: "openid profile",
    state,
    code_challenge: challenge,
    code_challenge_method: "S256",
    redirect_uri: "http://127.0.0.1:3000/callback",
  }));
});

app.get("/callback", async (req, res) => {
  if (!safeEqual(req.session.oauthState, req.query.state || "")) {
    return res.status(400).send("State mismatch");
  }
  const params = client.callbackParams(req);
  const tokenSet = await client.callback(
    "http://127.0.0.1:3000/callback",
    params,
    { code_verifier: req.session.codeVerifier, state: req.session.oauthState }
  );
  const claims = tokenSet.claims();             // library verifies ID token
  req.session.userId = claims.sub;
  res.redirect("/dashboard");
});
```

The `openid-client` library performs token verification and nonce checks when configured. PKCE binds the code. State binds the callback. Install it with `npm install openid-client`. Use exact redirect URIs in the provider configuration.

### Django resource server check

```python
# CORRECTED - validate every access token at the API.
import jwt
from django.http import JsonResponse

def api_view(request):
    header = request.headers.get("Authorization", "")
    token = header.split(" ", 1)[1] if header.startswith("Bearer ") else None
    try:
        claims = jwt.decode(
            token, PUBLIC_KEY,
            algorithms=["RS256"],
            audience="lab-resource-api",
            issuer="http://127.0.0.1:8080",
            options={"require": ["exp", "iss", "aud", "scope"]},
        )
    except jwt.InvalidTokenError:
        return JsonResponse({"error": "invalid token"}, status=401)
    if "read:profile" not in claims["scope"].split():
        return JsonResponse({"error": "insufficient scope"}, status=403)
    return JsonResponse({"ok": True})
```

The resource server checks audience, issuer, expiry, and scopes. A token for another service fails the audience check.

## 10. Testing method

1. Run a local authorization server such as a containerised test provider. Use dummy clients and users only.
2. Complete a correct flow and confirm login works.
3. Repeat with a modified `state` and confirm rejection.
4. Attempt the code exchange without the verifier and confirm rejection.
5. Try an unregistered redirect URI and confirm rejection.
6. Call the local resource server with a token issued for a different audience and confirm rejection.
7. Confirm no token appears in browser history after the callback.

Illustrative local inspection:

```bash
curl -i -s "http://127.0.0.1:3000/callback?code=lab-code&state=wrong" | head -n 12
```

This sends a deliberately wrong state to the lab client. The expected result is a rejection. Never use a real provider in this test.

## 11. Advanced considerations

Browser-based applications cannot keep secrets. PKCE replaces the client secret for them. Do not ship a client secret in JavaScript. For server applications, keep the secret in a secret manager and rotate it.

Token exchange and delegated patterns introduce more audiences. When service A calls service B on behalf of a user, ensure that each token names the intended audience and that B enforces it. Confused deputy problems arise when a service accepts a token meant for a different caller.

Authorization server discovery and key rotation matter at scale. Use the published metadata document and JSON Web Key Set endpoint, cache keys with a bounded lifetime, and handle key identifiers that change during rotation. Never fetch a key from a URL inside a token.

> [!important]+ Key takeaway
>
>OAuth is a set of bindings. State binds the callback, PKCE binds the code, redirect registration binds the destination, and token claims bind the caller to the service. Drop one binding and an attacker gains a path. Use a maintained library and test each check in a local lab.

## 12. Summary

OAuth implementation mistakes include missing state, loose redirect matching, absent PKCE, implicit flow, incomplete token validation, and confusion between access and ID tokens. The root cause is treating the protocol as a simple redirect. Detect with crafted callbacks and tokens in a lab. Prevent with Authorization Code plus PKCE, exact redirects, full token checks, minimum scopes, and maintained libraries. Test only with local providers.

## Background and standards evolution

OAuth 2.0 was published as RFC 6749 in 2012. It replaced earlier ad-hoc delegation schemes and quickly became the standard for letting an application access another service without handling a password. The original specification included several grant types. Over time, the security community learned that some of those grants were risky in practice.

The implicit flow returned tokens in a URL fragment. Tokens in URLs leak through history, logs, and referrer headers. Modern guidance recommends the authorization code flow with PKCE even for browser and mobile applications. RFC 7636 defines PKCE, which binds the authorization code to the client that started the flow.

OpenID Connect adds an identity layer on top of OAuth 2.0. It introduces the ID token and the `nonce` value. Confusion between access tokens and ID tokens remains common. An access token is for an API; an ID token is for the client to learn who the user is. Each must be validated for its own purpose.

RFC 9700 collects current best practices. It reflects years of incident experience and is a useful reference when reviewing an implementation. Maintainers of OAuth libraries update their defaults as guidance changes, which is another reason to use a maintained library rather than hand-written protocol code.

## Worked example in a local lab

A lab authorization server and a lab client are run in containers on localhost. The student completes a correct authorization code flow with PKCE and a random state. The login works. The student then repeats the flow with a modified state in the callback. The client rejects it. A third attempt omits the PKCE verifier at the token exchange and the authorization server rejects it.

Next the student registers a second redirect URI and tries to send the code there. The server rejects the unregistered destination. Finally the student presents a token issued for a different audience to the lab resource server. The resource server rejects it.

Illustrative state comparison in JavaScript:

```javascript
// Illustrative lab code using a constant-time comparison.
const crypto = require("crypto");
function same(a, b) {
  const x = Buffer.from(String(a));
  const y = Buffer.from(String(b));
  return x.length === y.length && crypto.timingSafeEqual(x, y);
}
console.log(same(req.session.oauthState, req.query.state || ""));
```

A secure client prints false for a modified state. This is illustrative lab code.

## Token validation in the resource server

The resource server is the last line of defence. It must verify the access token on every request. The checks include signature, algorithm, issuer, audience, expiry, and scopes. A token that is valid for another service fails the audience check. A token that is old fails expiry. A token with insufficient scope fails the scope check.

Many implementations validate only the signature. That is not enough. An attacker with an account on the same identity provider can obtain a properly signed token and present it to a service that does not check audience. Reference [[JWT-Implementation-Mistakes]] for the full verification gate.

Key discovery should use the published metadata and JSON Web Key Set. Cache keys with a bounded lifetime and handle key identifiers that change during rotation. Never fetch a key from a URL contained in a token.

## Client types and secrets

Confidential clients run on a server and can keep a secret. Public clients run in a browser or on a device and cannot. PKCE exists so that public clients can use the authorization code flow safely. Do not ship a client secret inside a JavaScript bundle or a mobile application.

Server clients should store their secret in a secret manager and rotate it. A secret embedded in source code will eventually leak through a repository or a backup. Rotation should be overlap-based so that a deployment does not break in-flight flows.

## Comparison of flows

| Flow | Token location | Secret required | Current guidance |
|---|---|---|---|
| Authorization code with PKCE | Back channel exchange | No for public clients | Recommended |
| Implicit | URL fragment | No | Avoid in new systems |
| Client credentials | Back channel | Yes | Service-to-service only |
| Resource owner password | Back channel | Yes | Avoid; exposes password to client |

The table shows why flow selection is a security decision. Choosing the implicit flow for a modern browser application reintroduces token leakage that PKCE avoids.

## Common mistakes and misconceptions

- Treating OAuth 2.0 as an authentication protocol. Use OpenID Connect for login.
- Omitting state or reusing a predictable value.
- Omitting the nonce in OpenID Connect.
- Accepting any redirect URI supplied by the client.
- Using the implicit flow in a new application.
- Accepting an access token without checking audience and scopes.
- Storing tokens in local storage where scripts can read them.

## Defence in depth checklist

1. Use authorization code with PKCE for every client.
2. Generate random state and nonce values bound to the session.
3. Register and compare exact redirect URIs.
4. Validate signature, algorithm, issuer, audience, expiry, and scopes.
5. Keep access tokens short-lived and rotate refresh tokens.
6. Use a maintained OAuth library with current defaults.
7. Store secrets in a secret manager.
8. Test modified callbacks and wrong-audience tokens in the lab.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-26.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-26.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-26.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [openid-client documentation](https://github.com/panva/node-openid-client) — openid-client project. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT project. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
