---
title: Authentication Request and Response
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - authentication-request
  - response-type
  - prompt
  - nonce
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 Multiple Response Type Encoding Practices
---

# Authentication Request and Response

> [!info]+ Key idea
>
> An OpenID Connect authentication request is an OAuth 2.0 authorization request with the openid scope and extra parameters. The response type selects the flow. State and nonce bind the response to the client session and prevent injection and replay.

## Why the request carries so much meaning

The authentication request is the first message in every OpenID Connect login. It travels from the relying party through the browser to the authorization endpoint. It decides which flow runs. It decides which claims are requested. It also carries the values that the client will use to protect the callback.

A small mistake in this message causes a large failure. A wrong redirect URI stops the login. A missing `openid` scope turns the request into plain OAuth 2.0. A weak state value opens the callback to injection.

This note lists the request parameters, the response parameters, and the validation rules. It also shows the full authentication flow with message detail.

## What makes a request an OpenID Connect request

An authentication request is an OAuth 2.0 authorization request that asks the authorization server to authenticate the end user. The trigger is the `openid` scope value.

The specification states that OpenID Connect requests must contain the `openid` scope. If the value is absent, behaviour is entirely unspecified from the OpenID Connect point of view. Other scope values may be present.

The authorization endpoint must support both HTTP GET and POST. GET uses URI query serialization. POST uses form serialization. The communication must use TLS.

## Required and common request parameters

The following table lists the parameters used with the Authorization Code flow.

| Parameter | Requirement | Purpose |
|---|---|---|
| `scope` | Required | Must contain `openid`. May contain other scopes. |
| `response_type` | Required | Selects the flow. `code` selects Authorization Code. |
| `client_id` | Required | OAuth 2.0 client identifier registered at the OP. |
| `redirect_uri` | Required | Callback URI. Must exactly match a registered value. |
| `state` | Recommended | Opaque value bound to the browser session. |
| `nonce` | Optional but strongly advised | String copied into the ID token to stop replay. |
| `response_mode` | Optional | Mechanism for returning parameters. Rarely needed. |

### scope

The `openid` value is mandatory. `profile`, `email`, `address`, and `phone` request claim sets. `offline_access` requests a refresh token. Claims are described in [[04-Claims-and-UserInfo]].

### response_type

The response type selects the flow. OpenID Connect uses these values.

| Response type | Flow |
|---|---|
| `code` | Authorization Code |
| `id_token` | Implicit |
| `id_token token` | Implicit |
| `code id_token` | Hybrid |
| `code token` | Hybrid |
| `code id_token token` | Hybrid |

OAuth 2.0 also defines the `token` response type. OpenID Connect does not use it alone because no ID token would be returned. Current guidance discourages the implicit and hybrid response types. See [[17-Implicit-Flow-Legacy-Status]].

### client_id

The client identifier must be valid at the provider. It is public. It is not a secret.

### redirect_uri

The redirect URI must exactly match one of the values registered for the client. The specification requires simple string comparison as defined for URI comparison in RFC 3986. A wildcard or prefix match is not acceptable.

The URI should use HTTPS. HTTP is allowed only under narrow conditions for confidential clients or loopback native applications. Exact matching stops an attacker from redirecting a code to a site they control.

### state

State is an opaque value used to maintain state between the request and the callback. The common mitigation binds it to a browser cookie. The client must compare the returned value with the stored value before using anything else.

State protects against cross-site request forgery at the callback. It does not prove that the ID token is fresh. Nonce does that.

### nonce

Nonce is a string value used to associate a client session with an ID token. The provider passes it through unmodified from the request to the `nonce` claim in the ID token. Sufficient entropy is required.

If a nonce is present in the request, the provider must include the claim. If a nonce is present in the ID token, the client must verify that it equals the value sent. The provider should perform no other processing on the value.

### response_mode

Response mode tells the provider how to return parameters. The default for `code` is query. The default for response types that contain tokens is fragment. A client should not request a non-default mode without a reason.

## Additional OpenID Connect request parameters

These parameters control the user experience and the authentication context.

| Parameter | Purpose |
|---|---|
| `prompt` | Space-delimited list controlling reauthentication and consent prompts. |
| `display` | Requests a display mode such as page, popup, touch, or wap. |
| `max_age` | Maximum elapsed time in seconds since the last active authentication. |
| `ui_locales` | Preferred languages and scripts for the user interface. |
| `id_token_hint` | Previously issued ID token used as a hint about the current session. |
| `login_hint` | Hint about the login identifier to use. |
| `acr_values` |Requested authentication context class references in preference order. |
| `claims` | Requests individual claims from UserInfo or the ID token. |
| `request` | A signed request object passed by value. |
| `request_uri` | A URL that references a request object. |

### prompt

The `prompt` parameter accepts four defined values.

- `none`. The provider must not display any authentication or consent interface. An error is returned if the user is not already authenticated or consent is missing. Typical errors are `login_required`, `interaction_required`, or `consent_required`.
- `login`. The provider should prompt for reauthentication. If it cannot reauthenticate, it must return an error.
- `consent`. The provider should prompt for consent before returning information.
- `select_account`. The provider should prompt the user to select an account.

If `none` appears with any other value, an error is returned. `prompt=none` is useful for silent session checks. See [[33-OIDC-Session-Security]].

### display and max_age

`display` requests a rendering mode. `page` is the default. `popup`, `touch`, and `wap` are also defined. A provider may ignore an unknown value.

`max_age` sets the maximum authentication age in seconds. If the elapsed time since the last active authentication is greater, the provider must reauthenticate the user. When `max_age` is used, the ID token must include `auth_time`. See [[25-Nonce-and-Auth-Time]].

### id_token_hint and login_hint

`id_token_hint` carries a previously issued ID token as a hint about the current authenticated session. The provider uses it as a hint, not as proof. It is also used at logout. See [[19-RP-Initiated-Logout]].

`login_hint` suggests the identifier to use. The provider may prefill a login field. It must not be treated as authentication.

### acr_values

`acr_values` lists authentication context class references in preference order. The provider chooses one. The resulting ID token may include an `acr` claim. Parties must agree on the meaning of the values.

### claims

The `claims` parameter requests individual claims. It may request claims in UserInfo and in the ID token. Each request may be essential or voluntary. Discovery advertises support with `claims_parameter_supported`. See [[04-Claims-and-UserInfo]].

### Request objects

A request object is a JWT that contains request parameters as claims. It can be passed by value with `request` or by reference with `request_uri`. A signed request object gives integrity to the request. An encrypted request object can hide parameters from the browser.

Discovery advertises signing algorithm support with `request_object_signing_alg_values_supported`. The provider must validate the request object before it acts on the parameters.

## Full authentication flow with request and response detail

The following diagram shows the complete OpenID Connect authentication flow. It includes both the front-channel and back-channel messages.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected resource
  RP->>RP: Generate state and nonce
  RP->>U: Redirect to authorization endpoint
  U->>OP: GET with openid scope client id redirect uri state nonce
  OP->>OP: Validate request parameters
  OP->>U: Authenticate end user
  OP->>U: Obtain consent for requested claims
  U->>RP: Redirect to callback with code and state
  RP->>RP: Verify state matches stored value
  RP->>OP: POST token endpoint with code and client auth
  OP->>RP: Return ID token and access token
  RP->>RP: Verify signature issuer audience exp nonce
  RP->>U: Set local session cookie
```

The diagram has three important boundaries.

The first boundary is the redirect into the OP. The RP controls the request. The OP validates it. The second boundary is the callback. The browser returns a code and state. The RP validates state before it trusts the callback. The third boundary is the token endpoint. The RP authenticates itself and receives tokens over a server-to-server channel.

## Successful response parameters

For the Authorization Code flow, the provider redirects to the callback with these parameters.

| Parameter | Meaning |
|---|---|
| `code` | The authorization code. Single use and short lived. |
| `state` | The exact value sent in the request. |
| `iss` | Issuer identifier. Present when RFC 9207 is supported. |

The `iss` parameter in the authorization response helps the client detect mix-up attacks. RFC 9207 defines it. The client should compare it with the issuer used to start the flow.

For flows that return tokens from the authorization endpoint, the response may also contain `id_token`, `access_token`, `token_type`, and `expires_in`. Those values arrive in the URL fragment. Fragment handling needs JavaScript in the browser. This is one reason the Authorization Code flow is preferred.

## Authentication error responses

The provider returns an error to the redirect URI when the request or the authentication fails. Common error codes are listed below.

| Error code | Meaning |
|---|---|
| `invalid_request` | A required parameter is missing or malformed. |
| `unauthorized_client` | The client is not authorised for this response type. |
| `access_denied` | The user or provider denied the request. |
| `unsupported_response_type` | The response type is not supported. |
| `invalid_scope` | A requested scope is invalid or unknown. |
| `server_error` | An unexpected server condition occurred. |
| `temporarily_unavailable` | The provider is temporarily unavailable. |
| `login_required` | Reauthentication is required. |
| `consent_required` | Consent is required. |
| `account_selection_required` | The user must select an account. |
| `interaction_required` | Some interaction is required. |

The response also carries `state` when it was supplied. The client must validate the error response state in the same way as a success response.

> [!important]+ Errors can be attacker-controlled
>
> An error parameter arrives through the browser. A client must not render it as trusted HTML. It must not redirect to a URL taken from the response. It should show a generic message and log the code for support.

## Validation of the authentication response

The client performs these steps.

1. Confirm that the request came from a redirect to a registered URI.
2. Confirm that the `state` value matches the stored value.
3. Confirm the `iss` value when RFC 9207 is present.
4. Reject the response if an error parameter is present.
5. Exchange the code at the token endpoint with client authentication.
6. Validate the ID token completely.
7. Retrieve UserInfo claims if needed.
8. Create the local session.

State must be consumed once. A client should delete the stored state before it processes the rest of the response. This prevents reuse if the callback is replayed.

## Request parameters by flow

Not every parameter is used in every flow. The following table gives a practical view.

| Parameter | Authorization Code | Hybrid | Implicit |
|---|---|---|---|
| `scope` with `openid` | Required | Required | Required |
| `response_type` | `code` | Combined value | `id_token` or `id_token token` |
| `redirect_uri` | Required | Required | Required |
| `state` | Recommended | Recommended | Recommended |
| `nonce` | Optional but advised | Required in practice | Required in practice |
| `response_mode` | Usually omitted | May be needed | May be needed |
| `prompt` | Optional | Optional | Optional |
| `claims` | Optional | Optional | Optional |
| `request` object | Optional | Optional | Optional |

Nonce becomes more important when an ID token is returned from the authorization endpoint. In the Authorization Code flow, the token comes from the back channel and state already protects the callback. Using nonce in both cases is still good practice.

The `at_hash` and `c_hash` claims appear when tokens or codes are returned from the authorization endpoint. A client that uses the Authorization Code flow should not expect them.

## Worked example: silent authentication with prompt none

A common pattern checks whether a user already has a session at the provider. The client sends `prompt=none` and `response_type=code`. All values below are synthetic. The exchange is illustrative.

```http
GET /connect/authorize?response_type=code&client_id=synthetic-rp-one&redirect_uri=https%3A%2F%2Frp.example.test%2Fcallback&scope=openid&state=synthetic-state-991&nonce=synthetic-nonce-882&prompt=none HTTP/1.1
Host: idp.example.test
```

If a valid session and prior consent exist, the provider redirects immediately.

```http
HTTP/1.1 302 Found
Location: https://rp.example.test/callback?code=synthetic-code-114&state=synthetic-state-991
```

If no session exists, the provider returns an error to the same callback.

```http
HTTP/1.1 302 Found
Location: https://rp.example.test/callback?error=login_required&state=synthetic-state-991
```

Explanation of the exchange.

- The client still sends state. The error response must be validated too.
- No login page is shown. This makes the pattern suitable for a background frame.
- The code is still exchanged at the token endpoint. The client does not skip validation.
- The client must handle `interaction_required` and `consent_required` as well as `login_required`.
- A client must not treat the absence of a session as an authentication failure for the whole application. It is a signal to show the normal login button.

Third-party cookie blocking can prevent this pattern from working in some browsers. A fallback to a full redirect is required.

## Security analysis

### Assets in the request

State, nonce, and any request object are sensitive to tampering. The redirect URI is a trust anchor. The client identifier is public.

### Threats

| Threat | Mitigation |
|---|---|
| Cross-site request forgery at callback | Unpredictable state bound to session |
| Authorization code injection | PKCE and single-use codes |
| Mix-up attack | Exact issuer check and RFC 9207 iss parameter |
| Open redirect through error handling | Never trust a URL in the response |
| Request parameter tampering | Signed request object where supported |
| Nonce guessing | At least 128 bits of entropy |
| Replay of a callback | Consume state once and reject reused codes |

Residual risk remains when a provider does not support signed requests. The client then relies on TLS and strict redirect URI validation.

## Practical example: building an authorization URL

The following Python example builds a request URL from environment values. It uses the standard library. It shows correct encoding and parameter selection.

Purpose. Produce a well-formed authorization request URL with state and nonce.

Prerequisites. Python 3.9 or later. A registered client identifier and redirect URI at a synthetic provider.

Dependencies. Standard library only.

Installation. No install step.

```python
import base64
import os
import urllib.parse

authorization_endpoint = os.environ.get(
    "OIDC_AUTH_ENDPOINT", "https://idp.example.test/connect/authorize"
)
client_id = os.environ.get("OIDC_CLIENT_ID", "synthetic-rp-one")
redirect_uri = os.environ.get(
    "OIDC_REDIRECT_URI", "https://rp.example.test/callback"
)

def random_token():
    return base64.urlsafe_b64encode(os.urandom(32)).decode("ascii").rstrip("=")

state = random_token()
nonce = random_token()

params = {
    "response_type": "code",
    "client_id": client_id,
    "redirect_uri": redirect_uri,
    "scope": "openid profile email",
    "state": state,
    "nonce": nonce,
    "prompt": "select_account",
}

url = authorization_endpoint + "?" + urllib.parse.urlencode(params)
print(url)
```

Explanation of the code.

- The endpoint and identifiers come from environment variables with synthetic defaults.
- `random_token` produces 256 bits of randomness encoded in 43 URL-safe characters.
- `response_type=code` selects the Authorization Code flow.
- The scope includes `openid` first. This is required.
- `prompt=select_account` asks the provider to let the user choose an account.
- `urlencode` handles percent encoding. Manual string concatenation would break special characters.

Execution.

```bash
python3 build_auth_request.py
```

Expected output format. One long URL. Illustrative output follows. It is not captured output.

```text
https://idp.example.test/connect/authorize?response_type=code&client_id=synthetic-rp-one&redirect_uri=https%3A%2F%2Frp.example.test%2Fcallback&scope=openid+profile+email&state=...&nonce=...&prompt=select_account
```

Error handling. A missing environment value falls back to a synthetic default. In production, require the values and fail at startup if they are absent.

Security considerations. The script prints state and nonce in the URL. That is acceptable for a teaching example. A production system stores them server-side and does not print them.

Limitations. The script does not send the request. It does not validate discovery metadata. It does not implement PKCE. See [[15-Authorization-Code-with-PKCE]].

Testing. Run the script twice and confirm that state and nonce differ. Confirm that the redirect URI is correctly encoded. Code status: NOT_TESTED in this note.

## Common mistakes and misconceptions

Mistake one. Omitting `openid` from the scope. The request becomes plain OAuth 2.0 and no ID token is issued.

Mistake two. Using a predictable state such as a counter. State must be unpredictable and bound to the session.

Mistake three. Reusing the nonce across logins. A reused nonce weakens replay protection.

Mistake four. Assuming `prompt=none` never fails. It fails whenever interaction is needed. The client must handle the error.

Mistake five. Treating `login_hint` as an assertion of identity. It is only a hint.

Mistake six. Returning tokens in query parameters by choice. Fragment or form post is safer for front-channel token delivery. The Authorization Code flow avoids the issue.

Mistake seven. Ignoring `iss` in the response. That value exists to stop mix-up attacks in federated clients.

## Advanced considerations

Signed request objects are valuable in high-security deployments. They let the provider detect changes to the request. They also allow the client to send claims as a signed unit. The provider validates the signature before it uses any parameter.

Request objects by reference use `request_uri`. The provider fetches the object from the URL. The URL must be reachable by the provider. Registration may require pre-registered request URIs. Discovery advertises this with `require_request_uri_registration`.

Silent authentication uses `prompt=none` inside a hidden frame. The provider returns a code if a session exists and an error otherwise. This pattern needs care because third-party cookie blocking can break it.

Multi-provider clients must track the issuer at the start of the flow. When the callback arrives, the client uses that issuer's keys and endpoints. A callback from a different issuer must be rejected. This prevents cross-provider confusion.

Audit records should include a request identifier, issuer, client identifier, response type, and final validation result. Do not record state, nonce, or tokens.

## Error handling at the client

The client receives three kinds of failure. Each kind needs a different response.

A request error happens before the user leaves the client. The client may have failed to build the URL, or the state store may be unavailable. The client must not redirect. It shows a service error and keeps the user on the current page.

A provider error arrives at the callback with an `error` parameter. The client validates state first. It then maps the code to a user-facing action. `login_required` and `interaction_required` mean the user should start a normal login. `access_denied` means the user declined. `invalid_scope` is a client bug. `server_error` and `temporarily_unavailable` are retry candidates with backoff.

A validation error happens after the callback. The state value does not match, the issuer is wrong, or the ID token fails validation. The client must discard the whole response. It must not create a session. It should record an event for security review. The user sees a generic failure message.

A useful rule is to never let an error response change application state. No session, no account creation, no claim storage. Only a successful, fully validated flow may do those things.

## Final note on request objects

A signed request object is worth the extra work when the request can influence a security decision. It protects parameters from change between the client and the provider. It also gives the provider a verifiable record of what the client asked for. Keep the object small and validate it before any parameter is used.

## Summary

The authentication request is an OAuth 2.0 authorization request with `openid` scope. The response type selects the flow. State protects the callback. Nonce protects the ID token. Extra parameters control prompts, display, authentication age, and claims. The client must validate the response before it exchanges the code. The recommended flow keeps tokens on the back channel.

The next note covers discovery and dynamic registration.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Multiple Response Type Encoding Practices](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html) — OpenID Foundation. February 2014. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [Authorization Response Issuer Identifier Parameter, RFC 9207](https://www.rfc-editor.org/rfc/rfc9207) — IETF. June 2022. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
