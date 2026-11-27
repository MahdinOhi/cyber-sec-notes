---
title: Token Endpoint
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - token-endpoint
  - back-channel
  - client-authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 7591
---

# Token Endpoint

> [!info]+ Key idea
>
> The token endpoint is the back-channel service that exchanges an authorization code, a refresh token, or client credentials for an access token. It never involves the browser and it is where client authentication and PKCE verification take place.

> [!warning]+ Back channel only
>
> A token request must be a direct server-to-server HTTPS request over TLS. Never expose a flow in which the browser supplies the client secret or the PKCE verifier to a third party.

## Introduction

RFC 6749 defines the token endpoint as the endpoint where a client obtains an access token. It accepts POST requests with form-encoded parameters. The authorization endpoint deals with the human. The token endpoint deals with the application.

This separation is the core of the authorization code pattern. The browser carries a code that is useless alone. The client then contacts the token endpoint directly, where it can authenticate and reveal its PKCE verifier. The authorization server checks both before issuing a token.

The endpoint also serves other grants. It processes refresh token requests, client credentials requests, device code polling, and extension grants. In each case it applies the same general rules: identify the client, validate the evidence, apply policy, issue a narrow token, and log the decision.

[[07-Authorization-Endpoint]] covers the front-channel counterpart. [[22-Client-Authentication]] examines client authentication methods in depth.

## Request format

A token request is an HTTP POST to the token endpoint. The content type is `application/x-www-form-urlencoded`. The body contains a `grant_type` parameter and grant-specific fields.

| Parameter | Used by | Meaning |
|---|---|---|
| `grant_type` | All grants | Selects the grant procedure |
| `code` | Authorization code | The received code |
| `redirect_uri` | Authorization code | Must match the earlier request |
| `code_verifier` | Authorization code with PKCE | The original verifier |
| `refresh_token` | Refresh grant | The renewal credential |
| `scope` | Some grants | Requested permissions |
| `client_id` | Public clients | Client identifier |
| `client_secret` | Confidential clients | Client credential |

The endpoint must reject a request that contains conflicting or duplicated critical parameters. A request with two `grant_type` values is malformed.

## Client authentication

A confidential client authenticates at the token endpoint. RFC 6749 defines HTTP Basic authentication with the client identifier as the user name and the client secret as the password. The client identifier and secret must be form-encoded before they are combined, because they may contain reserved characters.

Stronger methods exist. RFC 8705 defines mutual TLS client authentication, where the client presents a certificate. A client can also send a signed JSON Web Token assertion. These methods avoid sending a reusable shared secret. RFC 8414 publishes the supported methods in the `token_endpoint_auth_methods_supported` field so clients can discover them.

A public client cannot authenticate reliably. It sends its client identifier in the body and relies on PKCE for the code grant. RFC 9700 requires public clients to use PKCE and requires authorization servers to support it.

> [!important]+ Secrets belong on the back channel
>
> A client secret must never appear in an authorization request URL. A URL is stored in browser history and logs. Send the secret only in the token request over TLS.

## Processing the authorization code grant

When `grant_type` is `authorization_code`, the endpoint performs several checks in order.

1. Identify and authenticate the client.
2. Confirm that the client is registered for this grant.
3. Look up the code record.
4. Confirm the code has not expired and has not been used.
5. Confirm the code was issued to this client.
6. Compare the supplied redirect URI with the value stored with the code.
7. If PKCE was used, recompute the hash from the verifier and compare it with the stored challenge.
8. Determine the granted scopes and audience.
9. Issue an access token and, if appropriate, a refresh token.
10. Mark the code as used.

Order matters. Cheap checks should come before expensive ones. A request from an unknown client should be rejected without a code lookup. A code that was already used should be rejected before cryptographic work.

Step seven is the PKCE check. The authorization server computes BASE64URL of SHA-256 of the verifier and compares it with the challenge. If the challenge method was `plain`, RFC 9700 requires rejection. If no challenge was stored but the client is public, the server must reject the request to prevent downgrade.

## Processing other grants

For the refresh token grant, the endpoint identifies the client, finds the refresh token, confirms it belongs to that client, and checks whether it was already used. Under RFC 9700, a public client's refresh token must be sender-constrained or rotated. With rotation, the endpoint issues a replacement and invalidates the old value.

For the client credentials grant, the endpoint authenticates the client and checks that this grant is registered. No user consent is involved. The token subject is the client.

For the device authorization grant, the endpoint accepts a device code that has been approved by a user. It rejects polling that arrives before approval with an `authorization_pending` error.

For token exchange and other extension grants, the endpoint applies rules defined by the extension. All grants still share the requirement for a narrow scope and a clear audience.

## Token response

A successful response is a JSON document. Common fields are `access_token`, `token_type`, `expires_in`, `scope`, and `refresh_token`. The token type is normally `Bearer`. RFC 6750 defines how the client presents that token later.

The response must set headers that prevent caching. A cached token response is a credential stored in an unintended place. Use `Cache-Control: no-store` and `Pragma: no-cache`.

The authorization server should include the issuer in metadata, but RFC 9207 places the issuer in the authorization response, not the token response. The client checks the authorization response before it reaches this endpoint.

## Error response

Errors use HTTP 400 and a JSON body with `error` and `error_description`. Standard values include the following.

- `invalid_request` for a malformed body.
- `invalid_client` for failed client authentication.
- `invalid_grant` for an expired, used, or mismatched code, or a failed PKCE check.
- `unauthorized_client` for a grant the client may not use.
- `unsupported_grant_type` for a grant the server does not implement.
- `invalid_scope` for a disallowed scope.

`invalid_grant` deserves careful handling. A client should not retry the same code. It should start a new authorization request. Repeated `invalid_grant` events may indicate an attack and should be logged.

## The back-channel sequence

The diagram below shows the token exchange after the browser returns a code. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  C["Client holds code and verifier"] -->|"POST over TLS with grant type, code, verifier"| TE["Token endpoint"]
  TE -->|"authenticate client"| CA["Client authentication check"]
  TE -->|"recompute hash from verifier"| PK["PKCE comparison"]
  TE -->|"check expiry, reuse, redirect URI"| CODE["Code state checks"]
  CODE -->|"all checks pass"| ISS["Token issuance"]
  ISS -->|"JSON with access token and optional refresh token"| C
```

The diagram shows that client authentication, PKCE, and code state are separate checks. A failure in any one of them stops issuance.

## Practical example: a token request

The example below uses `curl` to exchange a code. All host names and values are synthetic.

```bash
curl --request POST \
  --url https://auth.synthetic.example/token \
  --header "Cache-Control: no-cache" \
  --user "$OAUTH_CLIENT_ID:$OAUTH_CLIENT_SECRET" \
  --data-urlencode "grant_type=authorization_code" \
  --data-urlencode "code=$OAUTH_CODE" \
  --data-urlencode "redirect_uri=https://app.synthetic.example/callback" \
  --data-urlencode "code_verifier=$OAUTH_VERIFIER"
```

Purpose: redeem an authorization code at the token endpoint.

Prerequisites: a registered confidential client, a fresh code, the original verifier, and four environment variables. Use a lab authorization server.

Dependencies: the `curl` tool.

Explanation: `--user` performs HTTP Basic client authentication. Each `--data-urlencode` adds one form field. The redirect URI must match the value used in the authorization request exactly. The verifier must match the earlier challenge under S256.

Expected output format: a JSON object with `access_token`, `token_type`, `expires_in`, and optionally `refresh_token` and `scope`.

Error handling: HTTP 400 with an error object. `invalid_grant` is the most common result of a stale code or failed PKCE check.

Security considerations: use TLS, do not log the command with expanded variables, and clear the code and verifier after use.

Limitations: this is a lab example. It was not executed while writing this note, so no captured response is claimed.

## Security considerations

The token endpoint is a high-value target because it mints credentials. Protect it with rate limiting and monitoring. Repeated authentication failures may indicate credential stuffing against client secrets. Repeated `invalid_grant` events may indicate code injection attempts.

Require TLS. A token request over plain HTTP exposes the client secret, the code, and the token. Reject such requests at the server and at the network boundary.

Never accept a token request through a browser redirect. The endpoint should require the form content type and reject a GET request.

Bind the code to the client, the redirect URI, and the PKCE challenge. Without all three bindings, an attacker who obtains a code from any source may redeem it.

## Operational considerations

Authorization servers usually issue many tokens per second. The endpoint should be designed for horizontal scaling. Code state must be shared across instances, either through a common store or through a self-contained signed structure with a replay check.

Logging should record a request identifier, client identifier, grant type, outcome, and timing. It must not record the code, verifier, secret, or token. A request identifier lets support staff find an event without exposing credentials.

Key rotation affects token issuance for signed tokens. The server publishes new keys at its JWKS endpoint and keeps old keys available until all tokens signed with them have expired. [[26-Key-Rotation]] describes the OpenID Connect version of this process.

## Token issuance internals

Issuance is more than generating a random string. The authorization server must decide what the token means before it creates it.

The subject comes from the grant. A user-delegated code flow produces a token whose subject is the resource owner. A client credentials flow produces a token whose subject is the client. The subject is often placed in a `sub` claim when the token is a JWT.

The audience comes from the resource indicator or from a configured default. An audience that names a single API is safer than a broad audience. A resource server that checks audience can reject tokens intended elsewhere.

The scope set comes from the consent decision. The endpoint must not add scopes that the user did not approve. A refresh request must not add scopes that were not originally granted.

The expiry is chosen from policy. A sensitive API gets a shorter lifetime. The value is returned to the client as `expires_in` in seconds.

For JWT tokens, the server signs with a private key and includes a key identifier. For opaque tokens, the server stores a record that introspection can later resolve. Both formats are valid. The choice does not change the grant protocol.

## Replay detection and one-time codes

Authorization codes must be single-use. Implementations enforce this with a database flag, a distributed lock, or a signed token with a replay ledger. A simple delete-on-read pattern works when the store is atomic. Two simultaneous requests must not both succeed.

Refresh tokens with rotation also need replay detection. When a token is presented twice, the server sees that the old value was already exchanged. The correct response is to revoke the entire token family and require re-authentication. This turns a stolen token into a detectable event rather than a silent compromise.

A code that is replayed should produce `invalid_grant`. The endpoint should log the event with the client identifier and request identifier. A burst of replay attempts may indicate an automated attack.

## Practical example: checking a token response

The Python example below validates the shape of a token response. It does not validate the token itself. That must happen at the resource server.

```python
import json
import urllib.request

def describe_token_response(raw_body):
    data = json.loads(raw_body)
    required = ("access_token", "token_type")
    missing = [field for field in required if field not in data]
    if missing:
        raise ValueError("Missing fields: " + ", ".join(missing))
    if data["token_type"].lower() != "bearer":
        raise ValueError("Unexpected token type")
    return {
        "has_refresh": "refresh_token" in data,
        "expires_in": data.get("expires_in"),
        "granted_scope": data.get("scope", "")
    }

sample = '{"access_token":"synthetic","token_type":"Bearer","expires_in":600,"scope":"photos.read"}'
print(describe_token_response(sample))
```

Purpose: check that a token response has the expected structure without printing secret values.

Prerequisites: Python 3.

Dependencies: none beyond the Python standard library. The `urllib.request` import is shown for context but is not used in this small function.

Explanation: the function parses JSON, checks required fields, verifies the token type, and returns only non-sensitive metadata. A real client would pass the access token to a protected store, not print it.

Expected output format: a dictionary with three keys describing refresh presence, lifetime, and granted scope.

Error handling: malformed JSON raises a decoding error. A missing field raises `ValueError`.

Security considerations: never log the raw response body. Do not treat this shape check as token validation.

Limitations: the example uses a synthetic literal. It was not executed while writing this note, so no output is claimed.

## Mistakes seen in real integrations

Several integration errors appear repeatedly.

One client sent the authorization code as a query parameter to the token endpoint instead of a POST body. The endpoint rejected it with `invalid_request`. A code in a URL also leaks to logs.

Another client used the redirect URI from the current page rather than the exact string registered. A trailing slash caused a mismatch. Exact matching is intentional and must be respected.

A third client requested scopes during refresh that had never been granted. The server correctly returned `invalid_scope`. The fix was a new authorization request with user consent.

A fourth client omitted PKCE from the token request while sending a challenge in the authorization request. The server returned `invalid_grant`. The developer had assumed PKCE was optional for a confidential client.

## Review questions

1. Why must the token endpoint be a back-channel service?
2. Which checks are performed on an authorization code before a token is issued?
3. How does HTTP Basic client authentication encode the client identifier and secret?
4. What does `invalid_grant` usually mean for an authorization code?
5. Why must token responses set `Cache-Control: no-store`?

## Common mistakes

A common mistake is placing the client secret in the authorization request because the developer wants a single URL. Another is skipping the redirect URI check at the token endpoint. RFC 6749 requires the redirect URI in the token request when it was included in the authorization request, and the two values must match.

A third mistake is accepting the plain PKCE method for compatibility. RFC 9700 prohibits it. A fourth is returning a refresh token to a public client without rotation or sender constraining.

## Synthetic case study: a failed exchange

A synthetic confidential client named ChartBot redeems a code. It sends the code, its client credentials, the exact redirect URI, and the PKCE verifier. The token endpoint authenticates the client and looks up the code.

In the first attempt, ChartBot sends a redirect URI with a trailing slash that was not registered. The endpoint rejects the request with `invalid_grant`. The code is marked as consumed so it cannot be retried with a corrected value. ChartBot starts a new authorization request.

In the second attempt, everything matches. The endpoint recomputes the hash from the verifier and compares it with the stored challenge. The code is marked as used and tokens are issued. The response sets `Cache-Control: no-store`.

A later attempt by an attacker to reuse the code fails immediately. The code record no longer exists in the active store. The endpoint logs a reuse event with the client identifier and a request identifier. No code or verifier appears in the log.

## Security analysis with STRIDE

Spoofing. An attacker may present a stolen code. Client authentication and PKCE prevent redemption.

Tampering. An attacker may modify the grant type or add parameters. The endpoint rejects duplicate critical parameters and unknown values.

Repudiation. Log the client identifier, grant type, outcome, and request identifier. Do not log credentials or tokens.

Information disclosure. A token response in a cache or log is a disclosure. Set no-store headers and forbid response logging.

Denial of service. Code lookups and cryptographic checks consume resources. Apply rate limits before expensive work.

Elevation of privilege. A client may request a grant it is not registered for. Check the registration record before processing.

## Operational runbook

Deploy the token endpoint behind TLS with certificate validation enforced. Require form-encoded POST bodies and reject GET requests.

Keep code state in a shared store with atomic single-use consumption. Set a maximum code lifetime of ten minutes or less.

Configure client authentication methods from the registration. Reject a public client that attempts to use a secret.

Set no-store headers on every response. Forbid token values in application logs.

Monitor invalid client and invalid grant rates per client. Investigate bursts as possible attacks.

## Review questions

1. Why was the code consumed after the first failed attempt?
2. Which two mechanisms protect a code at the token endpoint?
3. Why must responses set `Cache-Control: no-store`?
4. How should a server handle a code replay event?
5. Which check should happen before code lookup?

## Comparing endpoint behaviours

The authorization endpoint and token endpoint have different security models. The authorization endpoint is reached through a browser and must tolerate observation. It therefore returns only a code and uses state and PKCE to bind the response. The token endpoint is reached directly by the client and can support authentication. It returns tokens and must prevent caching.

A client developer should never try to merge the two. A token request sent through a browser redirect would expose the secret and the verifier. A code sent only to the back channel would prevent the user from granting consent.

The token endpoint also differs across grants. The code grant requires a code and verifier. The refresh grant requires a refresh token. The client credentials grant requires only client authentication. The device grant requires a device code that has been approved. A robust endpoint dispatches on the grant type and applies the correct checks rather than sharing a single permissive path.

Error handling also differs. An authorization endpoint can redirect an error to the client because the redirect URI has been validated. A token endpoint returns a JSON error body because there is no browser to redirect. A client must be prepared for both shapes.

## Reviewing token endpoint logs

A useful log entry contains a request identifier, client identifier, grant type, outcome, and duration. It must not contain the code, verifier, secret, refresh token, or access token. A support team can use the request identifier to find a specific transaction without handling credentials.

A review should look for unusual grant types, clients that use grants outside their registration, and high failure rates. A client that suddenly switches from authorization code to client credentials may have changed its architecture without approval. A client with a high invalid client rate may have a stale secret.

Retention should follow organizational policy. Logs are valuable for incident response but are also sensitive because they reveal which clients accessed which services.

## Review questions

1. Why are tokens returned only from the back channel?
2. What does a token endpoint do when a code is replayed?
3. How should a client handle an `invalid_grant` error?
4. Why should a token response set no-store headers?
5. What fields belong in a token endpoint log entry?

## Protocol-accurate error mapping

A malformed body produces `invalid_request`. A failed client credential produces `invalid_client`. A code that fails any check produces `invalid_grant`. A grant the client may not use produces `unauthorized_client`. A grant the server does not implement produces `unsupported_grant_type`. Keeping these distinct helps developers diagnose problems without revealing secrets.

## Token endpoint availability

The token endpoint handles machine traffic and must scale with the number of clients. A failure stops token issuance but does not necessarily stop existing API calls. A deployment should monitor issuance latency and failure rate separately from the authorization endpoint.

## Summary

The token endpoint exchanges evidence for tokens on the back channel. It authenticates confidential clients, verifies PKCE, checks code state, and issues narrow tokens with no-store headers. Use HTTPS, exact redirect matching, S256 PKCE, and careful logging. Never let the browser carry a client secret or verifier to this endpoint.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
