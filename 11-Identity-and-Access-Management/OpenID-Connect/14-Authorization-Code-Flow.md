---
title: Authorization Code Flow
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - authorization-code
  - authentication-flow
  - back-channel
  - pkce
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 RFC 6749
---

# Authorization Code Flow

> [!info]+ Key idea
>
> In the Authorization Code flow, the browser carries only an authorization code. The client exchanges that code at the token endpoint over a back channel and receives the ID token and access token. This keeps tokens out of the browser and is the recommended flow for OpenID Connect.

## Why this flow is preferred

OpenID Connect Core defines three authentication paths. The Authorization Code flow is the one that keeps tokens away from the user agent. The provider returns a code to the callback. The client then calls the token endpoint directly.

The benefit is exposure. A code in a browser URL is visible but short-lived and useless without client authentication. Tokens in a browser URL are visible and directly usable. By moving token issuance to the back channel, the design removes the most valuable secrets from the public channel.

The flow also lets the provider authenticate the client before it releases tokens. That is not possible when all tokens are returned through the browser.

Current OAuth security guidance recommends the Authorization Code flow with PKCE. PKCE is required for public clients and recommended for confidential clients. See [[15-Authorization-Code-with-PKCE]] and `OAuth2/30-RFC-9700-OAuth-Security-BCP.md`.

## When to use the flow

Use the Authorization Code flow when:

- the client can keep a callback endpoint reachable by the browser;
- the client can make a direct request to the token endpoint;
- the client wants tokens to stay out of the browser;
- the client may need a refresh token.

The flow suits server-side web applications. It also suits native applications when combined with PKCE. A browser-only single-page application can use it as a public client with PKCE, provided the provider supports cross-origin requests.

The flow is not a good fit when the client cannot make a back-channel call. A purely static page without a backend has no secure place to keep a code exchange. Such a client must be designed carefully as a public client.

## The eight steps

OpenID Connect Core lists eight steps for this flow.

1. The client prepares an authentication request.
2. The client sends the request to the authorization server.
3. The authorization server authenticates the end user.
4. The authorization server obtains consent.
5. The authorization server sends the end user back with an authorization code.
6. The client requests a response using the code at the token endpoint.
7. The client receives an ID token and an access token in the response body.
8. The client validates the ID token and retrieves the subject identifier.

Each step has a validation responsibility. Step one requires correct parameters. Step two requires a registered redirect URI. Step five requires state comparison. Step six requires client authentication. Step eight requires full ID token validation.

## Full flow diagram

The following sequence diagram shows the complete flow with all client-side validation. Node labels are quoted where used and the diagram contains no semicolons.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected page
  RP->>RP: Generate state and nonce
  RP->>U: Redirect to authorization endpoint
  U->>OP: Request with openid scope code state nonce
  OP->>OP: Validate client and redirect uri
  OP->>U: Authenticate user
  OP->>U: Obtain consent
  U->>RP: Callback with code and state
  RP->>RP: Verify state and consume it
  RP->>OP: Token request with code and client auth
  OP->>OP: Validate code and client
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token signature and claims
  RP->>OP: UserInfo request with access token
  OP->>RP: Claims
  RP->>U: Create session and show page
```

Read the diagram in three parts. The first part prepares and sends the request. The second part authenticates the user and returns a code. The third part exchanges the code and validates the result.

The state check happens before the token request. A client that exchanges the code first wastes a token exchange on an invalid callback.

## Step one: preparing the request

The client builds an authorization request with these parameters.

| Parameter | Value |
|---|---|
| `response_type` | `code` |
| `scope` | Must include `openid` |
| `client_id` | Registered client identifier |
| `redirect_uri` | Exact registered callback URI |
| `state` | Fresh unpredictable value |
| `nonce` | Fresh unpredictable value |
| `prompt` | Optional control over reauthentication |

An illustrative request follows. All values are synthetic.

```http
GET /connect/authorize?response_type=code&client_id=synthetic-rp-one&redirect_uri=https%3A%2F%2Frp.example.test%2Fcallback&scope=openid+profile+email&state=synthetic-state-991&nonce=synthetic-nonce-882 HTTP/1.1
Host: idp.example.test
```

The client stores state and nonce in the server-side session for this login. It must not rely on the browser to remember them without integrity protection.

## Steps two to five: authentication and callback

The browser follows the redirect. The provider validates the client identifier and the redirect URI. It authenticates the user. It obtains consent.

The provider then redirects to the registered callback.

```http
HTTP/1.1 302 Found
Location: https://rp.example.test/callback?code=synthetic-code-7f3a&state=synthetic-state-991
```

The client compares the returned state with the stored value. A mismatch stops the flow. The client consumes the state so it cannot be used again.

The code is short-lived and single use. If RFC 9207 is supported, the response also carries an `iss` parameter. The client compares it with the issuer used to start the flow.

## Steps six and seven: token exchange

The client posts the code to the token endpoint. It authenticates itself with its configured method.

```http
POST /connect/token HTTP/1.1
Host: idp.example.test
Content-Type: application/x-www-form-urlencoded
Authorization: Basic c3ludGhldGljLXJwLW9uZTpwbGFjZWhvbGRlcg==

grant_type=authorization_code&code=synthetic-code-7f3a&redirect_uri=https%3A%2F%2Frp.example.test%2Fcallback
```

The redirect URI in the token request must exactly match the one used in the authorization request. This is a requirement, not a recommendation.

The response follows.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "synthetic-access-token-value",
  "token_type": "Bearer",
  "expires_in": 300,
  "id_token": "eyJhbGciOiJSUzI1NiJ9.synthetic-payload.synthetic-signature",
  "refresh_token": "synthetic-refresh-token-value",
  "scope": "openid profile email offline_access"
}
```

A refresh token appears only when offline access was requested and granted. Its handling is described in [[18-Refresh-Token-Usage]].

## Step eight: ID token validation

The client validates the ID token before it creates a session. The checks are listed below.

1. Decrypt the token if it is encrypted.
2. Verify the signature with a key from the discovered `jwks_uri`.
3. Check that `iss` equals the expected issuer.
4. Check that `aud` contains this client identifier.
5. Check that `exp` is in the future, with small bounded leeway.
6. Check `iat` for impossible values.
7. Compare `nonce` with the stored value.
8. Check `auth_time` and `acr` when required.
9. Retrieve UserInfo claims when needed and compare subjects.

The full checklist is in [[27-ID-Token-Validation-Steps]]. Decoding the token is not validation.

## Component view

The following flowchart shows the components used by this flow. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Client prepares request"] --> B["Store state and nonce"]
  B --> C["Browser visits authorization endpoint"]
  C --> D["Provider authenticates user"]
  D --> E["Provider obtains consent"]
  E --> F["Callback with code and state"]
  F --> G["Client checks state"]
  G --> H["Client posts code to token endpoint"]
  H --> I["Provider validates client and code"]
  I --> J["Tokens returned in body"]
  J --> K["Client validates ID token"]
  K --> L["Client creates session"]
```

The diagram makes the state check a separate step. It happens before the token exchange. That ordering is deliberate.

## Security analysis

### Assets

The code, the client credentials, the ID token, the access token, and the refresh token are assets. Each has a different exposure window.

The code lives briefly in the browser. The client credential lives in client storage. Tokens live in client memory or a short-lived store.

### Threats and mitigations

| Threat | Mitigation |
|---|---|
| Code interception | Exact redirect URI and PKCE |
| Code injection | State comparison and single-use codes |
| Mix-up attack | Issuer check and RFC 9207 response issuer |
| Client impersonation | Strong token endpoint authentication |
| Token leakage | TLS and no-store response |
| ID token replay | Nonce comparison |
| Redirect URI manipulation | Exact string matching |

RFC 9700 states that exact redirect URI string matching is required. It also states that public clients must use PKCE and that PKCE is recommended for confidential clients.

Residual risk remains. A compromised client can redeem codes issued to it. A compromised provider can issue tokens for any user. Short token lifetimes and monitoring reduce impact.

> [!warning]+ A code is not a token
>
> An authorization code is a one-time exchange value. It is not proof of authentication and it must not be used to call an API. Only the ID token proves authentication. Only the access token authorizes API access.

## Practical example: end-to-end client logic

The following Python example shows the client side of the flow. It uses the standard library. It uses synthetic values and environment variables. It does not implement signature verification, which requires a maintained JOSE library.

Purpose. Show state handling, code exchange, and token response checks.

Prerequisites. Python 3.9 or later. A local provider that supports the code flow.

Dependencies. Standard library only. Production clients should use Authlib or PyJWT with cryptography.

Installation. No install step.

```python
import json
import os
import urllib.parse
import urllib.request
import base64
import hmac

STATE_STORE = {}

def random_value():
    return base64.urlsafe_b64encode(os.urandom(32)).decode("ascii").rstrip("=")

def start_login(session_id):
    state = random_value()
    nonce = random_value()
    STATE_STORE[session_id] = {"state": state, "nonce": nonce}
    params = {
        "response_type": "code",
        "client_id": "synthetic-rp-one",
        "redirect_uri": "https://rp.example.test/callback",
        "scope": "openid profile email",
        "state": state,
        "nonce": nonce
    }
    return "https://idp.example.test/connect/authorize?" + urllib.parse.urlencode(params)

def finish_login(session_id, returned_state, code):
    pending = STATE_STORE.pop(session_id, None)
    if not pending:
        raise RuntimeError("No pending login")
    if not hmac.compare_digest(pending["state"], returned_state):
        raise RuntimeError("State mismatch")

    body = urllib.parse.urlencode({
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": "https://rp.example.test/callback"
    }).encode("utf-8")
    basic = base64.b64encode(b"synthetic-rp-one:placeholder-not-a-secret").decode("ascii")
    req = urllib.request.Request(
        "https://idp.example.test/connect/token",
        data=body,
        headers={
            "Content-Type": "application/x-www-form-urlencoded",
            "Authorization": "Basic " + basic
        },
        method="POST"
    )
    with urllib.request.urlopen(req, timeout=10) as response:
        tokens = json.load(response)

    if not tokens.get("id_token"):
        raise RuntimeError("No ID token returned")
    return pending["nonce"], tokens

url = start_login("synthetic-session-1001")
print("authorization URL ready:", url.startswith("https://"))
```

Explanation of the code.

- `start_login` generates state and nonce and stores them in a server-side dictionary.
- The authorization URL includes `openid` and the exact redirect URI.
- `finish_login` consumes the state before it compares. This prevents reuse.
- A constant-time comparison reduces timing leakage.
- The token request uses HTTP Basic client authentication with a placeholder credential.
- The presence of an ID token is required. A plain OAuth token response is not enough.
- The returned nonce must still be compared with the ID token claim by a validator.

Execution.

```bash
python3 code_flow_client.py
```

Expected output format. One line. Illustrative output follows. It is not captured output.

```text
authorization URL ready: True
```

Error handling. A state mismatch raises an error. A missing ID token raises an error. HTTP errors stop the flow. A production client converts these to a failed login without leaking details.

Security considerations. Never log the authorization URL with state and nonce. Never log tokens. Use a real secret manager for client credentials.

Limitations. The example omits PKCE. It does not verify the ID token. It does not call UserInfo. Code status: NOT_TESTED in this note.

Testing. Call `finish_login` twice with the same session and confirm the second attempt fails. Supply a wrong state and confirm rejection.

## Comparison with the other flows

The following table places the Authorization Code flow next to the alternatives. It is based on the non-normative comparison in OpenID Connect Core.

| Property | Authorization Code | Implicit | Hybrid |
|---|---|---|---|
| All tokens from authorization endpoint | No | Yes | No |
| All tokens from token endpoint | Yes | No | No |
| Tokens hidden from user agent | Yes | No | No |
| Client can be authenticated | Yes | No | Yes |
| Refresh token possible | Yes | No | Yes |
| One round trip | No | Yes | No |
| Mostly server-to-server | Yes | No | Varies |

The table explains the recommendation. The code flow gives up one round trip in exchange for token privacy and client authentication. That trade is almost always worth it.

The Hybrid flow was designed for clients that wanted an early ID token from the front channel while still using the back channel for other tokens. That early token brought exposure and extra validation work. Modern guidance favours the code flow. The Hybrid flow remains in the specification for compatibility. See [[16-Hybrid-Flow]].

The Implicit flow returns all tokens through the browser. It cannot authenticate the client and does not support refresh tokens. Current guidance says the implicit grant should not be used. See [[17-Implicit-Flow-Legacy-Status]].

## Request parameter details

The request in step one deserves a closer look. Each parameter has a specific contract.

`response_type` must be exactly `code`. The provider selects the flow from this value. A space-separated value selects a hybrid flow.

`scope` must contain `openid`. Other scopes request claim sets. `offline_access` requests a refresh token. A scope the provider does not understand should be ignored by the client and may be ignored by the provider.

`client_id` is public. It identifies the registration. It does not authenticate the client.

`redirect_uri` is optional in OAuth 2.0 when only one URI is registered. OpenID Connect Core marks it required. A client should always send it. The value must exactly match a registered URI.

`state` is recommended by the specification. A secure implementation treats it as required. It should carry at least 128 bits of entropy. It must be bound to the browser session in server-side storage.

`nonce` is optional in the code flow. A secure implementation sends it anyway. It binds the ID token to this request. Without it, a captured ID token from an earlier session may be replayed if other checks are weak.

`prompt` controls interaction. `prompt=none` is useful for silent session checks. `prompt=login` forces reauthentication. `prompt=consent` forces consent.

`max_age` limits authentication age. When used, the ID token must include `auth_time`. The client must check that value.

`claims` requests individual claims. The provider may not support it. Discovery advertises support.

## Worked scenario: callback from the wrong issuer

Consider a synthetic relying party that supports two providers. A login starts with issuer A. The client stores issuer A, state, and nonce in the pending session.

An attacker injects a callback that carries a code from issuer B and the correct state for issuer A. How could the attacker know the state? Suppose the state was stored in a client-side cookie without a signature. The attacker changed it. A server-side state store prevents this.

If the client uses issuer A's token endpoint with a code from issuer B, the exchange fails. The code is bound to issuer B. If the client did not track the issuer at all, it might fetch metadata from the issuer named in the callback. That is a mix-up attack.

The defences are layered. State must be server-side and unpredictable. The issuer must be stored at login start. The `iss` parameter from RFC 9207 must be compared with the stored issuer when present. The token endpoint must be the one from the stored metadata. The ID token issuer must match the stored issuer.

A second variant uses a valid code from issuer A but a state from a different login at the same issuer. Server-side state binding stops it. A state value stored in a cookie without a signature can be swapped by an attacker who controls a subdomain.

A third variant uses an error response. The attacker supplies `error=access_denied` with a valid-looking state. The client must validate state on errors too. It then shows a generic message. It must not redirect to a URL from the response.

These scenarios show why the client keeps a small, server-side record of each pending login. That record is the reference for every callback decision.

## Common mistakes and misconceptions

Mistake one. Using the code as an access token. The code is only an exchange value.

Mistake two. Skipping the state check. This opens code injection.

Mistake three. Sending a different redirect URI at the token endpoint. Exact matching is required at both endpoints.

Mistake four. Treating a successful token response as a completed login. The ID token must be validated.

Mistake five. Reusing nonce across logins. Generate a fresh value every time.

Mistake six. Choosing the implicit flow for a browser-only client. Modern guidance prefers the code flow with PKCE.

## Advanced considerations

Pushed Authorization Requests shorten and protect the request. The client posts parameters to a dedicated endpoint and receives a request URI. The browser carries only that URI. See the PAR extension specifications.

JWT-Secured Authorization Response Mode signs the authorization response. It gives integrity to front-channel parameters. It is useful when the client needs stronger guarantees about the callback.

Sender-constrained tokens bind an access token to a client key. DPoP and mutual TLS are the standard approaches. See `OAuth2/29-Sender-Constrained-Tokens-DPoP-mTLS.md`.

High-volume clients keep pending state in a shared store with a short expiry. All callback instances must read the same store. A code redeemed on one instance must be marked used everywhere.

Audit records should include issuer, client identifier, subject, response type, and validation outcome. Do not record codes, tokens, state, or nonce.

## The role of each validation step

A reader can memorise the steps of the flow. Understanding why each step exists is more useful. This section explains the reasoning behind the controls a client applies.

The state comparison protects the callback. A callback is a request from the browser to the client. Anyone can craft such a request. The client needs a way to know that this callback belongs to a login it started. State is that way. It is generated before the redirect. It is stored in server-side session state. It is compared when the callback arrives.

The nonce comparison protects the ID token. A state value proves that the callback belongs to the request. It does not prove that the ID token was created for this request. A provider or an attacker might replay an old token. The nonce is copied into the token by the provider. Comparing it with the stored value proves freshness.

The redirect URI comparison protects the code. The authorization request names a destination. The token request repeats it. The provider checks that both values match registration and each other. A mismatch means the code may have been redirected.

Client authentication protects the token endpoint. Without it, anyone with a code could request tokens. A confidential client uses a secret or a signed assertion. A public client uses PKCE.

ID token validation protects the client from false identity claims. Signature verification proves that the provider issued the token. Issuer and audience checks prove that it was issued for this client. Time checks prove that it is current.

Together these controls address the whole path. No single control is enough. A client that implements only some of them has a gap.

## What can go wrong in deployment

Real integrations fail in predictable ways. Recognising them speeds diagnosis.

A login that returns no ID token usually means the `openid` scope was missing. The request was treated as plain OAuth 2.0. The client should check the scope string before it redirects.

A callback that arrives with `error=invalid_scope` means a requested scope was not accepted. The client should request fewer scopes.

A callback with `error=access_denied` means the user declined consent. This is normal. The client should offer a way to try again.

A token request that fails with `invalid_grant` means the code is expired, used, or bound to a different redirect URI. The client should restart the flow. It must not reuse the code.

A token request that fails with `invalid_client` means client authentication failed. The client should check its credential configuration and the authentication method registered at the provider.

An ID token that fails signature validation usually means the client used the wrong key or the wrong issuer. The client should check its issuer selection and refresh keys.

An ID token that fails audience validation means the token was issued for another client. The client should check the client identifier in the request.

Each of these failures should be visible in logs without exposing tokens. A log line with issuer, client identifier, error code, and timestamp is enough.

## Summary

The Authorization Code flow keeps tokens on the back channel. The browser carries only a short-lived code. The client validates state before it exchanges the code. The token endpoint authenticates the client and issues tokens. The client validates the ID token before it creates a session. This flow is the recommended choice, ideally with PKCE.

The next note adds PKCE to the flow.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [Authorization Response Issuer Identifier Parameter, RFC 9207](https://www.rfc-editor.org/rfc/rfc9207) — IETF. June 2022. Accessed 2026-11-27.
- [OAuth 2.0 Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. October 2012. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
