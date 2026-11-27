---
title: Authorization Code Grant
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - authorization-code
  - grant
  - pkce
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 7636
  - RFC 9700
---

# Authorization Code Grant

> [!info]+ Key idea
>
> The authorization code grant obtains a token in two steps. The browser carries a short-lived code, and the client exchanges that code on a protected back channel. With S256 PKCE it is the recommended grant whenever a resource owner is present.

> [!important]+ The code is not a token
>
> An authorization code has no value by itself. It must be combined with client authentication or a PKCE verifier. RFC 9700 requires public clients to use PKCE and requires authorization servers to support it.

## Introduction

The authorization code grant is the most widely used OAuth 2.0 grant. RFC 6749 defines it in section 4.1. It supports server-side web applications, single-page applications, mobile applications, and desktop applications.

The grant inserts an intermediate value between consent and token issuance. That design gives two benefits. First, the access token never passes through the browser redirect. Second, the authorization server can authenticate the client before issuing a token.

This note presents the complete grant, including the request, the response, the exchange, and the security checks. [[15-PKCE]] explains the verifier mechanism. [[07-Authorization-Endpoint]] and [[08-Token-Endpoint]] describe the endpoints in detail.

## Participants

The grant involves all four OAuth 2.0 roles.

The resource owner authenticates and consents. The client constructs the request, receives the code, and redeems it. The authorization server authenticates the user, records consent, issues the code, and later exchanges it. The resource server receives the resulting access token.

The client may be confidential or public. A confidential client authenticates at the token endpoint with a secret or a stronger method. A public client cannot keep a secret and must use PKCE.

## The complete sequence

The following steps describe the grant with PKCE.

1. The client generates a random verifier and computes its S256 challenge. It stores the verifier in memory or a session-scoped store.
2. The client generates a random state value and stores it.
3. The client redirects the browser to the authorization endpoint with `response_type=code`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method=S256`, and optionally `resource`.
4. The authorization endpoint validates the request against the client registration.
5. The authorization server authenticates the resource owner.
6. The authorization server obtains consent for the requested scopes.
7. The authorization server redirects the browser to the registered redirect URI with `code`, `state`, and optionally `iss`.
8. The client compares the returned state with the stored value and checks the issuer when present.
9. The client sends a POST request to the token endpoint with `grant_type=authorization_code`, the code, the redirect URI, and the verifier. A confidential client also authenticates.
10. The token endpoint validates the code, the redirect URI, the client, and the PKCE binding.
11. The token endpoint returns an access token and optionally a refresh token.
12. The client uses the access token at the resource server.

Each step is a check point. A failure at any step stops the flow.

## Flow diagram

The diagram below shows the authorization code grant with PKCE. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  C["Client generates verifier and state"] -->|"browser redirect with code challenge"| AZ["Authorization endpoint"]
  AZ -->|"validate registration and redirect URI"| V1["Request checks"]
  AZ -->|"authenticate and collect consent"| RO["Resource owner"]
  AZ -->|"redirect with code and state"| C
  C -->|"check state and issuer"| V2["Response checks"]
  C -->|"POST code, verifier, redirect URI, client authentication"| TE["Token endpoint"]
  TE -->|"verify PKCE hash and code state"| V3["Exchange checks"]
  TE -->|"access token and optional refresh token"| C
  C -->|"API request with access token"| RS["Resource server"]
```

Read the diagram in three phases. The first phase builds and validates the request. The second phase handles the user and returns a code. The third phase exchanges the code for tokens and uses them at the API.

## Authorization request details

The request uses an HTTPS GET. The `response_type` value is `code`. The `client_id` must match a registered client. The `redirect_uri` must match a registered URI exactly if one is registered.

The scope list should be as small as possible. RFC 6749 allows the server to grant fewer scopes. The `state` value must be unpredictable and tied to the user's session at the client.

The `code_challenge` is derived from the verifier using S256. The `code_challenge_method` must be `S256`. RFC 9700 forbids the plain method.

The `resource` parameter from RFC 8707 names the target API. It lets the authorization server set a narrow audience on the token.

## Authorization response details

A successful response is a redirect to the registered URI. The query string contains the code and the echoed state. RFC 9207 adds the issuer.

The client must check state before it uses the code. A mismatch means the response is not from the request the client started. The client should also check the issuer when present. A mismatch indicates a mix-up attack.

The code is opaque to the client. It should be treated as a short-lived secret and discarded after one exchange attempt.

## Token exchange details

The token request is an HTTPS POST with a form-encoded body. It contains the grant type, code, redirect URI, and verifier. A confidential client authenticates with HTTP Basic or a stronger method.

The authorization server performs several checks. It confirms the client identity. It looks up the code. It checks expiry and reuse. It compares the redirect URI. It recomputes the hash of the verifier and compares it with the stored challenge. Only then does it issue tokens.

A failed exchange returns `invalid_grant` in most cases. The client should not retry the same code. It should start a new authorization request.

## Why PKCE is required

Without PKCE, an attacker who observes the code may redeem it. Codes travel through the browser and can appear in logs, history, or script on the page. A confidential client has a secret that mitigates this. A public client has nothing.

PKCE gives a public client a temporary secret. The client creates a random verifier. It sends only a hash in the front channel. The verifier stays local. An attacker who reads the request sees the hash, not the verifier. A hash cannot be reversed to recover a high-entropy verifier.

RFC 7636 defines the mechanism. RFC 9700 requires its use for public clients and requires authorization servers to support it. S256 is the only method that does not expose the verifier. [[15-PKCE]] computes the challenge.

## Client authentication

A confidential client authenticates at the token endpoint. HTTP Basic is the default method in RFC 6749. The client identifier and secret are form-encoded before being combined. Stronger methods include mutual TLS and signed assertions.

A public client sends its client identifier in the body. It does not have a secret. PKCE provides the binding instead.

The authorization server should check that the authentication method matches the registration. A client registered as public must not be able to use a secret to bypass PKCE. A client registered as confidential should not silently fall back to public behaviour.

## Security analysis

The main assets are the access token, the authorization code, and the verifier. The attacker is assumed to observe front-channel traffic and possibly control a browser redirect. The attacker is not assumed to have the client's server-side storage.

The following mitigations map to threats.

- Code interception is mitigated by PKCE and a short code lifetime.
- Code injection is mitigated by PKCE and client binding.
- Cross-site request forgery is mitigated by state.
- Open redirect is mitigated by exact redirect URI matching.
- Mix-up is mitigated by the issuer parameter.
- Token exposure is mitigated by keeping tokens on the back channel.

Residual risks remain. A compromised client device can read the verifier. A malicious authorization server can issue tokens under its own authority. These risks are outside what the grant can solve.

## Practical example: completing the exchange

The example below uses Python and the standard library to exchange a code. All values come from the environment.

```python
import base64
import json
import os
import urllib.parse
import urllib.request

token_url = os.environ["OAUTH_TOKEN_ENDPOINT"]
client_id = os.environ["OAUTH_CLIENT_ID"]
client_secret = os.environ["OAUTH_CLIENT_SECRET"]
code = os.environ["OAUTH_CODE"]
verifier = os.environ["OAUTH_VERIFIER"]
redirect_uri = os.environ["OAUTH_REDIRECT_URI"]

body = urllib.parse.urlencode({
    "grant_type": "authorization_code",
    "code": code,
    "redirect_uri": redirect_uri,
    "code_verifier": verifier,
    "client_id": client_id,
}).encode("utf-8")

request = urllib.request.Request(token_url, data=body, method="POST")
request.add_header("Content-Type", "application/x-www-form-urlencoded")
credentials = base64.b64encode((client_id + ":" + client_secret).encode()).decode()
request.add_header("Authorization", "Basic " + credentials)

with urllib.request.urlopen(request, timeout=5) as response:
    result = json.load(response)

print("token type:", result.get("token_type"))
print("expires in:", result.get("expires_in"))
```

Purpose: exchange an authorization code for tokens from a confidential client in a lab.

Prerequisites: Python 3, a registered confidential client, a fresh code, and the matching verifier.

Dependencies: none beyond the Python standard library.

Explanation: the script builds the form body, encodes client credentials with HTTP Basic, and posts to the token endpoint. It prints only non-sensitive response fields.

Expected output format: two lines reporting token type and lifetime.

Error handling: `urllib.error.HTTPError` carries the error body. Parse it for `error` and `error_description`.

Security considerations: do not print the code, verifier, secret, or token. Use HTTPS. Clear environment values after the lab.

Limitations: the example does not generate the verifier or validate the token. It was not executed while writing this note, so no output is claimed.

## Comparison with other grants

| Grant | User present | Token on front channel | PKCE | Current status |
|---|---|---|---|---|
| Authorization code | Yes | No | Required for public clients | Recommended |
| Implicit | Yes | Yes | Not used | SHOULD NOT be used |
| Password | Yes | No | Not used | MUST NOT be used |
| Client credentials | No | No | Not used | Recommended for machines |
| Device authorization | Yes, on another device | No | Not the main defence | Recommended for limited input |

## Operational considerations

Authorization codes must be stored in a shared store if the authorization server runs multiple instances. A code issued by one instance must be redeemable by another. The store must support atomic single-use consumption.

Logs should record the client identifier, grant type, outcome, and request identifier. They must not record the code or verifier. A burst of `invalid_grant` events may indicate code injection.

## Common mistakes

A common mistake is omitting PKCE because the client is confidential. RFC 9700 recommends PKCE for confidential clients as well. Another is using the plain method. A third is skipping the state check.

A fourth mistake is reusing a code after a network timeout. The client should not retry the same code. A fifth is placing the client secret in the authorization URL.

## Request parameter edge cases

Several edge cases cause the grant to fail in practice.

If more than one redirect URI is registered, the request must include one. If exactly one is registered, the parameter may be omitted. A client that sometimes includes it and sometimes omits it creates confusion. Include it consistently.

The redirect URI in the token request must match the one in the authorization request. A client that normalizes a URI differently at the two steps will fail. Store the exact string sent in the authorization request and reuse it.

The state value should be compared with a constant-time or exact comparison. A prefix comparison would accept a injected value that starts with the expected one.

The issuer parameter is optional in the authorization response. A client should check it when present. A client that works with a single authorization server may not need it, but checking it is harmless and prepares for future federation.

## Code storage and distribution

The authorization server must store enough state with the code to complete the exchange. The record contains the client identifier, redirect URI, scopes, challenge, user identifier, issuance time, and expiry.

A distributed authorization server needs a shared store. Each instance may receive the authorization request or the token exchange. A code written to a local database on one node must be readable by another. A signed self-contained code can avoid shared state, but the server still needs a replay ledger to enforce single use.

The code should be high entropy. A predictable code lets an attacker guess a value issued to another client. RFC 6749 does not mandate a length, but a random string of at least 128 bits is a sensible choice.

## Browser-specific considerations

A single-page application receives the code in the page URL. The script must read it and then remove it from the address bar. A code left in the URL may be captured by analytics or shared when the user copies the link.

The callback page should not load third-party scripts before it has processed the response. A script on the page can read the code and the state. A minimal callback page reduces that risk.

The client should exchange the code immediately. A long delay increases the chance of expiry and gives an attacker more time.

A native application may use a loopback redirect URI. The operating system routes the callback to the local application. PKCE is mandatory because any process can claim a loopback port.

## Testing the grant

A lab test should verify the following cases with synthetic identities.

- A complete flow with S256 PKCE succeeds.
- A code redeemed twice fails with `invalid_grant`.
- A code redeemed with a wrong verifier fails.
- A code redeemed with a modified redirect URI fails.
- A response with a wrong state is rejected by the client.
- A request with a plain PKCE method is rejected.
- A code issued to one client cannot be redeemed by another.

Run these tests only against a local authorization server. Never capture or reuse tokens from a real provider.

## Review questions

1. Which values must the authorization server store with a code?
2. Why must the redirect URI be identical in both requests?
3. What should a single-page application do after reading the code?
4. Why is PKCE mandatory for a loopback redirect client?
5. What does an `invalid_grant` response mean after a replay?

## Synthetic case study: a web application sign-in

A synthetic web application named ChartBot runs at `chartbot.synthetic.example`. It is a confidential client registered for the authorization code grant. Its registered redirect URI is `https://chartbot.synthetic.example/callback`.

A synthetic employee named Ada opens ChartBot. The application generates a PKCE verifier and computes the S256 challenge. It generates a state value, stores both in her server-side session, and redirects her browser to the authorization endpoint.

The authorization server checks the client identifier and the exact redirect URI. It authenticates Ada and asks her to approve the scope `metrics.read`. She approves. The server creates a code bound to the client, redirect URI, challenge, and Ada's identity. It redirects the browser to the callback with the code and state.

ChartBot compares the returned state with the session value. It checks the issuer parameter. It then sends the code, the exact redirect URI, and the verifier to the token endpoint with its client secret. The authorization server recomputes the hash from the verifier, confirms the code is unused, and issues an access token with a ten-minute lifetime and a refresh token.

ChartBot stores the tokens in the server-side session. The browser receives only a session cookie. When the access token expires, ChartBot uses the refresh token.

## Security analysis with STRIDE

Spoofing. An attacker may inject a code from their own session. PKCE and state prevent the victim client from accepting it.

Tampering. An attacker may modify the redirect URI in the token request. The server compares it with the stored value.

Repudiation. Log the client identifier, request identifier, grant outcome, and token issuance time. Do not log the code.

Information disclosure. A code in browser history is a disclosure. PKCE makes it unusable and a short lifetime limits the window.

Denial of service. Repeated invalid exchanges can load the token endpoint. Rate limit by client.

Elevation of privilege. A client may request scopes it was not registered for. The authorization server rejects `invalid_scope`.

## Operational runbook

Register each web client with a single exact redirect URI where possible. Store the verifier and state in the server-side session, not in a browser cookie.

Exchange the code immediately after the callback. Treat `invalid_grant` as terminal for that code.

Keep code state in a shared store if the authorization server runs several instances. Enforce atomic single use.

Monitor `invalid_grant` rates per client. A burst may indicate code injection attempts.

## Review questions

1. Where does ChartBot store the verifier and state?
2. Which checks happen before the authorization server issues a code?
3. Why must the redirect URI be identical in both requests?
4. What does PKCE prevent in the STRIDE model?
5. Why must code consumption be atomic?

## Grant variations

The code grant appears in several client shapes. A server-side web application keeps a secret and a server-side session. A single-page application holds the verifier in the page. A native application uses a loopback redirect. All three use the same protocol values; only storage and redirect handling differ.

A confidential client may authenticate with HTTP Basic, mutual TLS, or a signed assertion. The choice does not change the code exchange logic. The authorization server checks authentication first, then the code.

A client that uses OpenID Connect adds the `openid` scope and a nonce. The response carries both a code and an ID token. The ID token must be validated separately. An access token from the code exchange does not replace it. See [[14-Authorization-Code-Flow]] for the OIDC variant.

## Failure handling in the client

A client should treat the code as single-use. A network timeout after sending the token request leaves uncertainty. Retrying with the same code may produce `invalid_grant` and may trigger a reuse alert. The safer behaviour is to start a new authorization request.

A client should clear the verifier and state from storage as soon as they are no longer needed. Leaving them in place allows a later script to reuse them.

A client should present a clear error to the user when consent is denied. A raw `access_denied` string is not helpful. A message that invites the user to try again or contact support is better.

## Review questions

1. Which client shapes use the code grant?
2. What does an OpenID Connect client add to the request?
3. Why should a client avoid retrying a code after a timeout?
4. When should a client clear the verifier and state?
5. How should a client present `access_denied` to a user?

## Grant selection revisited

A client that can keep a secret and has a user should use this grant with a secret and PKCE. A client that cannot keep a secret should use this grant with PKCE only. A client with no user should use client credentials. A device with no keyboard should use device authorization. A client that only needs renewal should use the refresh grant. Choosing correctly keeps each flow within its security model.

## Documentation for client developers

A client developer needs three pieces of information. Where is the authorization endpoint? Which scopes may be requested? What exact redirect URI was registered? These come from metadata and the registration record. A developer who guesses any of them will produce intermittent failures.

## Understanding the two-channel design

The grant is best understood as a hand-off across two channels. The front channel is public. It carries a request and a short-lived code. The back channel is protected. It carries the verifier, client credentials, and tokens. The code is the only value that crosses from one channel to the other.

That design explains every requirement. The code must be short-lived because it is exposed. The code must be single-use because it can be copied. The code must be bound to a client because it is not secret. The verifier must never appear in the front channel because it is what makes the code useful. The token appears only after the client has proved itself on the back channel.

A student who keeps the two channels in mind can reconstruct the flow without memorising parameter lists.

## Summary

The authorization code grant returns a short-lived code through the browser and exchanges it on the back channel for tokens. Use S256 PKCE, exact redirect matching, state, and issuer checking. The grant is the recommended choice when a resource owner is present.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Response Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
