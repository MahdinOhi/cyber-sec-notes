---
title: Authorization and Token Endpoints
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - authorization-endpoint
  - token-endpoint
  - client-authentication
  - pkce
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 RFC 6749
---

# Authorization and Token Endpoints

> [!info]+ Key idea
>
> The authorization endpoint authenticates the user through the browser. The token endpoint exchanges codes for tokens through a server-to-server channel. Keeping tokens on the back channel is the main security benefit of the Authorization Code flow.

## Two endpoints, two jobs

OpenID Connect inherits two endpoints from OAuth 2.0. They are easy to confuse because both are involved in login.

The authorization endpoint deals with the user. It receives a browser request, authenticates the user, obtains consent, and returns a response to the registered redirect URI. It never issues an access token in the Authorization Code flow.

The token endpoint deals with the client. It receives a server-to-server request, authenticates the client, exchanges a code or refresh token, and returns tokens in a JSON body. It never shows a login page.

This separation is the backbone of a safe login. The browser carries a short-lived code. The client carries the credentials needed to exchange it. An attacker who sees the browser traffic cannot redeem the code without client authentication and, in public clients, the PKCE verifier.

## The authorization endpoint

### Request handling

The authorization endpoint must support HTTP GET and POST. GET uses query string serialization. POST uses form serialization. TLS is mandatory.

The request carries the parameters described in [[05-Authentication-Request-and-Response]]. The most important ones are `scope` with `openid`, `response_type`, `client_id`, `redirect_uri`, `state`, and `nonce`.

The provider validates the request before it does anything else. It checks the client identifier. It checks the redirect URI with exact string comparison. It checks the response type against the client's registration. It checks the scope. A failure returns an error to the registered redirect URI when the redirect URI is valid, or shows an error at the provider when it is not.

### Authentication and consent

After validation, the provider authenticates the end user. The method is outside the protocol. It may be a password, a passkey, a certificate, or a multi-factor flow. The provider decides whether an existing session is sufficient.

`max_age` forces reauthentication when the last active authentication is too old. `prompt=login` asks for reauthentication. `prompt=none` forbids interaction. See [[05-Authentication-Request-and-Response]].

Consent is separate from authentication. A user may be logged in and still need to approve a new client. `prompt=consent` forces the consent step. When `offline_access` is requested, the provider must obtain consent for the refresh token. A previously saved consent is not always enough.

### Successful response

For `response_type=code`, the provider redirects to the registered URI with a code and state.

```http
HTTP/1.1 302 Found
Location: https://rp.example.test/callback?code=synthetic-code-7f3a&state=synthetic-state-991
```

The code is short-lived and single use. It is not a credential by itself.

For response types that contain tokens, the provider returns values in the URL fragment. The browser does not send the fragment to the server. JavaScript must read it. This is one reason those flows are discouraged.

### Error response

Errors go to the redirect URI as query parameters. Common codes are `invalid_request`, `unauthorized_client`, `access_denied`, `unsupported_response_type`, `invalid_scope`, `login_required`, `consent_required`, and `interaction_required`. The `state` value is echoed when present.

## The token endpoint

### Request handling

The token endpoint accepts HTTP POST. The body uses `application/x-www-form-urlencoded`. TLS is mandatory. The response should include `Cache-Control: no-store`.

For the Authorization Code grant, the body carries these values.

| Parameter | Purpose |
|---|---|
| `grant_type` | Must be `authorization_code`. |
| `code` | The authorization code from the callback. |
| `redirect_uri` | Must exactly match the value used at the authorization endpoint. |
| `client_id` | Required when the client does not authenticate another way. |
| `code_verifier` | Required when PKCE is used. |

### Client authentication

The provider must authenticate the client before it issues tokens. OpenID Connect Core defines several methods.

| Method | Description |
|---|---|
| `client_secret_basic` | HTTP Basic credentials. Default when metadata is omitted. |
| `client_secret_post` | Credentials in the request body. |
| `client_secret_jwt` | A JWT asserted with a client secret key. |
| `private_key_jwt` | A JWT signed with the client's private key. |
| `none` | No authentication. Only for public clients with PKCE. |

Private key JWT is stronger than a shared secret. The provider publishes the client's public key through registration. A stolen secret can be replayed. A stolen private key is harder to obtain.

Discovery advertises supported methods with `token_endpoint_auth_methods_supported`. Registration records the method for the client. See [[12-Client-Registration]].

### Successful response

The response is a JSON object.

```json
{
  "access_token": "synthetic-access-token-value",
  "token_type": "Bearer",
  "expires_in": 300,
  "id_token": "eyJhbGciOiJSUzI1NiJ9.synthetic-payload.synthetic-signature",
  "scope": "openid profile email"
}
```

The ID token is required for an OpenID Connect login using the code flow. The access token is normally present. A refresh token may be present when `offline_access` was requested.

### Error response

Errors use OAuth 2.0 error codes with HTTP 400. Common codes are `invalid_request`, `invalid_client`, `invalid_grant`, `unauthorized_client`, `unsupported_grant_type`, and `invalid_scope`.

## Endpoint comparison

| Property | Authorization endpoint | Token endpoint |
|---|---|---|
| Channel | Front channel through browser | Back channel server to server |
| HTTP method | GET and POST | POST |
| Main actor | End user | Client application |
| Authentication | Authenticates the user | Authenticates the client |
| Returns | Code or tokens in redirect | Tokens in JSON body |
| TLS | Required | Required |
| Typical risk | Code interception and injection | Token theft and replay |
| Main defence | Exact redirect URI and state | Client auth and PKCE |

## Architecture diagram

The following diagram shows the two endpoints in the system. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Client builds authentication request"] --> B["Browser visits authorization endpoint"]
  B --> C["Provider authenticates end user"]
  C --> D["Provider obtains consent"]
  D --> E["Redirect to callback with code and state"]
  E --> F["Client validates state"]
  F --> G["Client posts code to token endpoint"]
  G --> H["Provider authenticates client"]
  H --> I["Provider checks PKCE verifier when used"]
  I --> J["Provider returns ID token and access token"]
  J --> K["Client validates ID token"]
```

The diagram places client authentication after the callback. The provider authenticates the client before it releases tokens.

## Full authentication flow

The sequence diagram below shows the complete flow with both endpoints and all validation steps.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected page
  RP->>RP: Generate state nonce and PKCE values
  RP->>U: Redirect to authorization endpoint
  U->>OP: Request with openid scope code challenge state nonce
  OP->>OP: Validate client and redirect uri
  OP->>U: Authenticate user
  OP->>U: Obtain consent
  U->>RP: Callback with code and state
  RP->>RP: Verify state
  RP->>OP: POST code verifier and client credentials
  OP->>OP: Authenticate client and check code
  OP->>RP: ID token and access token
  RP->>RP: Validate signature and claims
  RP->>U: Create session
```

Note the two validation points at the provider. The authorization endpoint validates the request. The token endpoint validates the client and the code. Both are required.

## Security analysis

### Assets

The authorization code is a short-lived credential. The client secret or private key is a long-lived credential. The tokens are the final assets.

### Threats and mitigations

| Threat | Affected endpoint | Mitigation |
|---|---|---|
| Code interception | Authorization | Exact redirect URI, PKCE |
| Code injection | Token | PKCE, one-time codes, redirect URI in token request |
| Mix-up attack | Both | Exact issuer check, RFC 9207 iss parameter |
| Client impersonation | Token | Strong client authentication |
| Token leakage | Token | TLS, no-store, short lifetime |
| Consent phishing | Authorization | Registered client names and review |
| Replay of code | Token | Single-use enforcement |

Public clients must use PKCE. RFC 9700 states this requirement. PKCE is recommended for confidential clients too. The provider must support PKCE and must mitigate PKCE downgrade. See [[15-Authorization-Code-with-PKCE]].

> [!warning]+ Exact redirect URI matching
>
> The specification requires simple string comparison between the request value and a registered value. A provider that accepts a different path, a different port, or a prefix match has a code theft path.

### Residual risk

A browser with malware can observe the callback. PKCE limits the value of the captured code. A compromised client can use its own credentials to redeem codes. Client credential storage is therefore critical.

## Practical example: token exchange with the standard library

The following Python example posts a code to the token endpoint. It uses the standard library. It uses a placeholder secret from an environment variable. No real credential appears.

Purpose. Show a well-formed token request with client authentication.

Prerequisites. Python 3.9 or later. A local provider that accepts the request. A synthetic client identifier and secret.

Dependencies. Standard library only.

Installation. No install step.

```python
import json
import os
import urllib.parse
import urllib.request
import base64

token_endpoint = os.environ.get(
    "OIDC_TOKEN_ENDPOINT", "https://idp.example.test/connect/token"
)
client_id = os.environ.get("OIDC_CLIENT_ID", "synthetic-rp-one")
client_secret = os.environ.get("OIDC_CLIENT_SECRET", "placeholder-not-a-secret")
code = os.environ.get("SYNTHETIC_CODE", "synthetic-code-7f3a")

body = urllib.parse.urlencode({
    "grant_type": "authorization_code",
    "code": code,
    "redirect_uri": "https://rp.example.test/callback"
}).encode("utf-8")

basic = base64.b64encode((client_id + ":" + client_secret).encode("utf-8")).decode("ascii")
request = urllib.request.Request(
    token_endpoint,
    data=body,
    headers={
        "Content-Type": "application/x-www-form-urlencoded",
        "Authorization": "Basic " + basic
    },
    method="POST"
)

with urllib.request.urlopen(request, timeout=10) as response:
    result = json.load(response)

print("has id_token:", "id_token" in result)
print("token_type:", result.get("token_type"))
print("expires_in:", result.get("expires_in"))
```

Explanation of the code.

- The endpoint and credentials come from environment variables with synthetic defaults.
- The body uses form encoding. This is required by OAuth 2.0.
- The redirect URI in the token request matches the one used in the authorization request. This stops code injection.
- HTTP Basic credentials are built from the client identifier and secret.
- The script prints flags and metadata, not token values.
- A production client should use a maintained HTTP library and validate the response.

Execution.

```bash
export OIDC_CLIENT_SECRET="placeholder-not-a-secret"
python3 exchange_code.py
```

Expected output format. Three lines. Illustrative output follows. It is not captured output.

```text
has id_token: True
token_type: Bearer
expires_in: 300
```

Error handling. An HTTP error from `urlopen` should be inspected. OAuth errors arrive as JSON with status 400. A production client must parse the `error` field and stop the login.

Security considerations. Never log the Authorization header. Never log the body. Never print token values. Store the secret in a secret manager.

Limitations. The example omits PKCE. It does not validate the ID token. It does not check the `iss` parameter from the authorization response. Code status: NOT_TESTED in this note.

Testing. Run with an invalid code and confirm the HTTP error path. Run with a missing secret and confirm that the request fails.

## The code grant in detail

The Authorization Code flow is defined in OAuth 2.0 and profiled by OpenID Connect. Understanding the code lifecycle explains both endpoints.

The provider creates a code after it authenticates the user and obtains consent. The code is bound to a client identifier, a redirect URI, a scope, a user session, and an expiry time. Good providers also bind a PKCE challenge when one was supplied.

The code travels through the browser in a redirect. It is visible to the user agent and to anything that can observe the URL. It is not a bearer credential with long value. Its usefulness depends on redemption at the token endpoint with client authentication.

Redemption happens once. The provider marks the code used as part of the transaction. A second request with the same code fails with `invalid_grant`. Single use is the main defence against replay.

The redirect URI appears twice. It is sent in the authorization request and again in the token request. The provider must check that the two values are identical and that both match registration. This check stops an attacker from swapping the redirect URI at redemption time.

Client authentication is the next gate. A confidential client proves its identity with a secret or a signed JWT. A public client proves possession of the PKCE verifier. PKCE is required for public clients by RFC 9700 and recommended for confidential clients.

The token response usually contains an ID token and an access token. The ID token proves authentication. The access token is for resources. The client must validate the ID token before it uses anything from the response.

A code has a short life. Typical values are tens of seconds to a few minutes. A client that delays redemption risks failure. A client that stores codes in logs creates a replay opportunity.

## Endpoint discovery and endpoint behaviour

The client never guesses these endpoints. It reads them from validated provider metadata. The authorization endpoint value is required. The token endpoint value is required unless the provider only uses implicit flow.

Metadata also tells the client how to authenticate at the token endpoint. `token_endpoint_auth_methods_supported` lists the options. If the value is omitted, the default is `client_secret_basic`. A client should not assume support for private key JWT unless the provider advertises it.

Discovery also advertises `request_uri_parameter_supported` and `claims_parameter_supported`. These affect what the authorization endpoint will accept. A client that sends an unsupported parameter may get an error.

The two endpoints have different availability needs. The authorization endpoint is user facing. A slow response is visible to the user. The token endpoint is machine facing. A slow response delays login completion. Both need monitoring.

CORS matters differently at the two endpoints. Discovery recommends CORS for endpoints directly accessed by JavaScript. The authorization endpoint is redirected to and does not need CORS. The token endpoint may be called directly by a browser client and should support CORS when the provider allows such clients.

## Worked scenario: an attempted code injection

Consider a synthetic RP at `rp.example.test` and a synthetic OP at `idp.example.test`. The victim has a browser session at the RP. The attacker wants the RP to create a session for the attacker's account.

Step one. The attacker registers a client at the same OP and completes a login. The attacker obtains a code for their own session.

Step two. The attacker crafts a link to the RP callback with the attacker's code. The link contains no valid state value for the victim's session.

Step three. The victim clicks the link. The RP callback receives a code.

Step four. A correct RP compares the returned state with the stored value. There is no match. It rejects the request. No token exchange happens. The attack fails.

Now assume the RP skipped the state check. It posts the code to the token endpoint. The redirect URI in the token request matches the RP registration. The code is valid for the attacker's client. Client authentication succeeds for the RP's own credentials only if the code was issued to that RP. If the attacker's code belongs to a different client, the token endpoint rejects it. If the attacker used the RP's client identifier through a separate attack, PKCE stops redemption because the verifier is missing.

The layered defences are state at the RP, client binding at the token endpoint, and PKCE at the token endpoint. Each layer covers a different gap.

A second scenario involves a legitimate code captured in a browser log. The attacker tries to redeem it. The code is already used. The provider returns `invalid_grant`. If the code was not yet redeemed, PKCE and client authentication still apply.

A third scenario involves a callback with an `error` parameter. The attacker supplies a crafted error message containing markup. A correct RP validates state and renders a fixed message. It does not echo the error text as HTML.

## Common mistakes and misconceptions

Mistake one. Using GET at the token endpoint. The endpoint requires POST.

Mistake two. Sending the client secret in the URL. Credentials belong in the Authorization header or the form body.

Mistake three. Sending a different redirect URI at the token endpoint. The value must match exactly.

Mistake four. Assuming the authorization endpoint returns tokens in the code flow. It returns only a code.

Mistake five. Ignoring token endpoint errors. An `invalid_grant` means the code is dead. The client must restart the flow.

Mistake six. Treating the token endpoint as a general API. It has specific grant types and strict input rules.

## Advanced considerations

Pushed Authorization Requests, shortened to PAR, move request parameters to a back-channel call before the browser redirect. The browser then carries only a request URI. This reduces request tampering and URL length limits. It is an extension, not part of base OpenID Connect.

JWT-Secured Authorization Response Mode, shortened to JARM, signs the authorization response. It gives integrity to front-channel parameters. It is useful when a client must receive data from the authorization endpoint.

Sender-constrained tokens bind an access token to a client key. DPoP and mutual TLS are the standard approaches. A stolen token cannot be used without the key. See `OAuth2/29-Sender-Constrained-Tokens-DPoP-mTLS.md`.

High-volume providers scale the two endpoints differently. The authorization endpoint is user-facing and stateful. The token endpoint is machine-facing and stateless apart from code storage. Both must share code state and keys.

Audit logs should record endpoint, client identifier, issuer, response type, and outcome. Codes and tokens must never appear in logs.

## Endpoint error taxonomy

Both endpoints return errors. The way a client handles them determines whether a failure is recoverable.

Authorization endpoint errors are delivered to the callback. The client validates state first. `access_denied` is a user decision. The client shows a friendly message and offers to try again. `login_required`, `consent_required`, `interaction_required`, and `account_selection_required` mean the client should restart with a suitable prompt. `invalid_scope` and `unauthorized_client` are client configuration errors. They need a developer fix, not a user retry. `server_error` and `temporarily_unavailable` are retry candidates with backoff.

Token endpoint errors arrive in JSON with HTTP 400. `invalid_grant` means the code or refresh token is no longer valid. The client must restart the flow. `invalid_client` means authentication failed. The client must check its credential configuration. `unauthorized_client` means the grant type is not allowed for the client. `invalid_request` means a parameter is missing or malformed. `unsupported_grant_type` means the provider does not support the requested grant.

A client should not treat all errors the same. A configuration error repeated for every user needs an alert. A user denial is normal. A temporary server error needs backoff.

Error messages from the provider should never be rendered as HTML. They are strings from an external system. Show a fixed message to the user and log the code.

## Final guidance

Treat the two endpoints as different systems with different threats. Protect the browser redirect with state and exact redirect URI matching. Protect the back-channel exchange with client authentication and PKCE. Never let an error response create application state. Monitor both endpoints separately, because their failure modes differ. A deployment that follows these rules keeps the strongest properties of the Authorization Code flow.

## Why the two-endpoint split matters

OAuth 2.0 could have returned tokens directly from the authorization endpoint. The implicit grant does exactly that. The reason it is discouraged is visible when you compare the two paths.

A browser redirect is a public channel. The URL passes through the address bar, the browser history, the referrer header, and possibly proxy logs. Any token placed there has many copies. An access token in a fragment is not sent to the server, but JavaScript must read it and then forward it. That JavaScript becomes a high-value target.

The two-endpoint design removes tokens from that path. The authorization endpoint returns an opaque code. The code has value only when combined with client authentication and, for public clients, a verifier. The client exchanges it over a direct connection. Tokens appear once, in a response body that can be marked no-store.

The split also creates two places to enforce policy. The authorization endpoint decides whether the user and consent are valid. The token endpoint decides whether the client and code are valid. A failure at either point stops the flow. A design with one endpoint would have to combine these decisions.

The cost is an extra round trip. That cost is small compared with the reduction in token exposure. Current security guidance recommends the Authorization Code flow with PKCE for this reason. The guidance applies to OpenID Connect as well as OAuth 2.0, because OpenID Connect inherits the flow.

## Summary

The authorization endpoint authenticates the user and returns a code. The token endpoint authenticates the client and exchanges the code for tokens. Both require TLS. The redirect URI must match exactly at both endpoints. Client authentication and PKCE protect the exchange. Current guidance recommends the Authorization Code flow with PKCE for new applications.

The next note covers the UserInfo endpoint.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. October 2012. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [Authorization Response Issuer Identifier Parameter, RFC 9207](https://www.rfc-editor.org/rfc/rfc9207) — IETF. June 2022. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
