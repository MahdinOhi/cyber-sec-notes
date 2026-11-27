---
title: Hybrid Flow
module: Identity and Access Management
category: OpenID Connect
difficulty: Advanced
tags:
  - openid-connect
  - hybrid-flow
  - response-type
  - c-hash
  - at-hash
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 Multiple Response Type Encoding Practices
---

# Hybrid Flow

> [!info]+ Key idea
>
> The Hybrid flow returns an authorization code and some tokens from the authorization endpoint. Other tokens come from the token endpoint. Signed hash claims bind the front-channel values to the ID token. Modern deployments prefer the Authorization Code flow with PKCE.

## What defines the Hybrid flow

OpenID Connect Core defines the Hybrid flow as a flow in which an authorization code is returned from the authorization endpoint, some tokens are returned from the authorization endpoint, and others are returned from the token endpoint.

The flow is selected by a response type that contains `code` plus one or more token values.

| Response type | Front-channel values | Back-channel values |
|---|---|---|
| `code id_token` | Code and ID token | Access token and optional refresh token |
| `code token` | Code and access token | ID token and optional refresh token |
| `code id_token token` | Code, ID token, and access token | Optional refresh token |

OAuth 2.0 Multiple Response Type Encoding Practices defines the combined response types. The response parameters are returned using the fragment encoding by default.

## Why it existed

The Hybrid flow was designed for clients that wanted two properties at once. The first property is an early, signed ID token from the authorization endpoint. The client can learn the authenticated subject before it makes a back-channel call. The second property is a back-channel token endpoint for other tokens. This allows client authentication and refresh tokens.

In the early days of OpenID Connect, some clients needed the ID token immediately to decide whether to continue. Browser-only clients had no back channel. A hybrid response gave them a signed identity statement without a token endpoint call.

The design paid a price. Tokens and codes appeared in the browser. The client needed JavaScript to read a fragment. It needed hash claims to bind front-channel values to the signed token. It needed careful state and nonce handling.

Current guidance favours the Authorization Code flow with PKCE. That flow gives the same identity assurance with a smaller attack surface. The Hybrid flow remains in the specification for compatibility.

## Hash claims

The ID token in a hybrid response may carry hash claims. They bind values that travelled through the browser to the signed token.

The `c_hash` claim is the code hash. It appears when a code is issued from the authorization endpoint. The value is the base64url encoding of the left-most half of the SHA-256 hash of the ASCII representation of the code.

The `at_hash` claim is the access token hash. It appears when an access token is issued from the authorization endpoint. The same hashing rule applies to the access token value.

The `s_hash` claim is the state hash. It appears in certain hybrid responses and binds the state value to the signed token.

A client that receives these values must compute the hash from the raw front-channel value and compare it with the claim. A mismatch means the response was changed.

> [!important]+ Hash claims do not hide values
>
> A hash is a one-way function used for binding. It does not provide confidentiality. The code and token remain visible in the browser.

## Full flow diagram

The following sequence diagram shows the `code id_token` hybrid response with all validation steps.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request login
  RP->>RP: Generate state nonce and verifier
  RP->>U: Redirect with code id_token response type
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Fragment with code and ID token and state
  RP->>RP: Parse fragment and verify state
  RP->>RP: Validate ID token signature and claims
  RP->>RP: Compute c_hash and compare
  RP->>OP: Token request with code and verifier
  OP->>RP: Access token and optional refresh token
  RP->>OP: UserInfo request with access token
  OP->>RP: Claims
  RP->>U: Create session
```

Read the diagram in three phases. First, the browser carries a code and an ID token in the fragment. Second, the client validates the ID token and the code hash. Third, the client exchanges the code for an access token.

The early ID token does not remove the need for back-channel validation. It only moves part of the proof forward.

## Fragment handling

When values are returned in the fragment, the server does not receive them in the HTTP request. JavaScript running at the callback page must read `window.location.hash`, parse the parameters, and send them to the client backend.

This adds a script to a security-critical path. The script must not log the fragment. It must clear the fragment from the URL after reading it. It must use a postMessage or a form post to deliver values to a trusted endpoint. It must validate the origin of any message it receives.

The fragment is not sent in referrer headers. That is its main benefit. It is still visible to scripts on the callback page.

## Validation steps in the Hybrid flow

The client performs these checks.

1. Parse the response parameters from the fragment.
2. Validate state against the stored value.
3. Validate the `iss` parameter when present.
4. Validate the ID token signature with keys from `jwks_uri`.
5. Check issuer, audience, expiry, issued at, and nonce.
6. Compute `c_hash` from the code and compare with the claim.
7. Compute `at_hash` from the access token and compare when an access token was returned.
8. Compute `s_hash` from state when present.
9. Exchange the code at the token endpoint with client authentication and PKCE.
10. Validate any ID token returned from the token endpoint.
11. Call UserInfo with the access token and compare subjects.

The order matters. The signed ID token is the reference. Hash comparisons use the values from the response. The code exchange happens after those checks.

## Security analysis

### Assets

The front channel carries a code, an ID token, and possibly an access token. Each is exposed to scripts on the callback page. The access token is the most valuable.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Code substitution in fragment | Wrong code redeemed | c_hash comparison |
| Access token substitution | Wrong token used | at_hash comparison |
| State injection | Callback accepted | State and s_hash |
| ID token replay | Old identity accepted | Nonce and expiry |
| Fragment leakage through logging | Token exposure | Clear fragment and never log |
| Mix-up attack | Wrong issuer keys used | Store issuer and compare iss |

Residual risk remains. Any script on the callback page can read the fragment. A content security policy and careful script control are needed.

## Practical example: computing hash claims

The following Python example computes `c_hash` and `at_hash`. It uses the standard library. It follows the rule in OpenID Connect Core.

Purpose. Verify a front-channel value against a signed hash claim.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import base64
import hashlib
import hmac

def left_hash(value):
    digest = hashlib.sha256(value.encode("ascii")).digest()
    half = digest[:len(digest) // 2]
    return base64.urlsafe_b64encode(half).decode("ascii").rstrip("=")

synthetic_code = "synthetic-code-7f3a"
synthetic_access = "synthetic-access-token-value"

code_hash = left_hash(synthetic_code)
access_hash = left_hash(synthetic_access)

expected_code_hash = "synthetic-expected-code-hash"
if not hmac.compare_digest(code_hash, expected_code_hash):
    print("c_hash mismatch. Reject the response")
else:
    print("c_hash verified")

print("computed at_hash length:", len(access_hash))
```

Explanation of the code.

- `left_hash` hashes the ASCII representation with SHA-256.
- The left-most half of the digest is used.
- Base64url encoding without padding produces the claim value.
- A constant-time comparison is used for the hash check.
- The expected values are synthetic placeholders. In a real client they come from the validated ID token.
- The script prints a result and a length, not raw token values.

Execution.

```bash
python3 hybrid_hashes.py
```

Expected output format. Two lines. Illustrative output follows. It is not captured output.

```text
c_hash mismatch. Reject the response
computed at_hash length: 22
```

Error handling. A mismatch must reject the whole response. The client must not exchange the code.

Security considerations. Compute the hash from the raw value exactly as it appeared. Do not decode or transform it first. ASCII encoding is specified.

Limitations. The example does not validate the ID token. It does not parse the fragment. Code status: NOT_TESTED in this note.

Testing. Replace the expected hash with the computed value and confirm the success path. Change the code by one character and confirm a mismatch.

## Common mistakes and misconceptions

Mistake one. Treating the early ID token as the complete proof. The token endpoint may return a different ID token. Both must be validated.

Mistake two. Skipping the hash checks. A front-channel value without a hash check can be substituted.

Mistake three. Reading the fragment on the server. The server never receives it. JavaScript is required.

Mistake four. Logging the fragment. That records tokens.

Mistake five. Choosing the Hybrid flow for a new application. The code flow with PKCE is recommended.

Mistake six. Assuming all hybrid response types include an ID token. `code token` does not.

## Advanced considerations

Hybrid responses with `code token` return an access token but no ID token from the authorization endpoint. The client cannot use hash binding from a signed ID token at that stage. It must validate the ID token from the token endpoint. This weakens the early proof benefit.

Some providers restrict hybrid response types. Discovery advertises `response_types_supported`. A client must check that the desired value is supported before it sends the request.

The `s_hash` claim was added to bind state in responses where state is returned through the front channel. A client that uses it must compare against the exact state string.

Modern alternatives provide some hybrid benefits with less exposure. Pushed Authorization Requests protect the request. JWT-Secured Authorization Response Mode signs the response. A client that needs these properties should evaluate them before choosing the Hybrid flow.

## Fragment parsing and callback design

The hybrid response uses the fragment encoding by default. This creates a specific engineering requirement. The HTTP server does not receive the values after the hash character. A script in the callback page must read them.

The script should follow a short sequence. Read `window.location.hash`. Parse the parameters into a dictionary. Validate the state value against a value stored securely. Send the code and tokens to a trusted backend endpoint. Clear the fragment with a history replacement call.

The script must not write the fragment to analytics. It must not place it in a document title or a DOM attribute. It must not send it to a third-party origin. A content security policy can limit which scripts run and which origins receive data.

The backend endpoint that receives the values should authenticate the page session. An attacker who can post arbitrary values to that endpoint could inject a response. State validation at the backend stops that.

A callback page should be minimal. Fewer scripts mean fewer places for a token to leak. A page that loads advertising or analytics on the callback is a serious design error.

## Why hybrid lost favour

The Hybrid flow solved a problem that mostly disappeared. Early browser applications needed a signed identity statement without a back channel. The early ID token gave them one.

Two changes reduced the need. First, PKCE made the Authorization Code flow safe for public clients. A browser client can now use the code flow without a secret. Second, browser APIs improved. Cross-origin requests and better storage made a back-channel call practical.

At the same time, the weaknesses of front-channel token delivery became clear. Tokens in fragments require scripts. Scripts are a large attack surface. Hash claims added complexity that clients often implemented incorrectly.

Current guidance recommends the Authorization Code flow with PKCE. The guidance applies to browser clients as well as server-side clients. The Hybrid flow remains in the specifications so existing systems keep working.

A new design should start with the code flow. If a specific requirement seems to need hybrid behaviour, evaluate Pushed Authorization Requests and signed responses first. Those extensions protect the request and response without putting tokens in the browser.

## Validation worked example

Consider a synthetic `code id_token` response. The callback fragment contains a code, an ID token, and state. The client has stored state and nonce from the request.

The client parses the fragment. It compares the returned state with the stored value. A match continues. It validates the ID token signature with a key from the discovered JWKS. It checks issuer, audience, expiry, and nonce.

The client then computes the code hash. It uses SHA-256 over the ASCII code, takes the left half, and encodes with base64url. It compares the result with `c_hash` in the validated ID token. A match confirms that the code belongs to this response.

If the response type also returned an access token, the client computes `at_hash` in the same way. If `s_hash` is present, it computes the hash of state and compares.

Only after those checks does the client exchange the code. The token request includes the exact redirect URI and, for a public client, a PKCE verifier. The token response may contain another ID token. That token also needs validation.

A failure at any step stops the login. A client must not partially accept a hybrid response.

## Operational checks

A lab should verify four properties.

First, confirm that the provider returns values in the fragment. Check the callback URL in the browser. Confirm that the server access log does not contain the token values.

Second, confirm that hash claims are present and correct. Compute them independently from the raw values.

Third, confirm that a modified code is rejected. Change one character in the code before exchange. The hash check should fail.

Fourth, confirm token endpoint behaviour. Try to redeem the code twice. The second attempt must fail.

All checks use synthetic clients and users. No production system is involved.

## The role of each response value

A hybrid response carries several values. Understanding what each one is for helps a client validate them correctly.

The authorization code is the exchange value. It is used once at the token endpoint. It is protected by the code hash when it travels through the front channel.

The ID token is the signed authentication statement. It is the anchor for all other checks. Its signature makes the hash claims trustworthy.

The access token authorizes resource access. When it travels through the front channel, the access token hash binds it to the signed ID token.

The state value ties the response to the request. In some hybrid responses, the state hash also binds it to the signed token.

The client should treat the ID token as the reference. It validates the token first. It then uses the hash claims to check the other values. It does not use a front-channel value until that check passes.

## Failure modes

A hybrid integration can fail in several distinctive ways.

If the callback page is on a different host from the registered redirect URI, the fragment values go to the wrong page. The callback must be served from the exact registered URI.

If the callback loads scripts from other origins, those scripts can read the fragment. Strict script control is needed.

If the client ignores the response mode, it may look for query parameters when the provider used a fragment. Discovery lists supported response modes. The default for hybrid response types is fragment.

If the client validates the ID token but skips the hash checks, a substituted code or token goes unnoticed. The token endpoint will reject a substituted code in many cases, but the client should not depend on that.

If the provider omits a hash claim that the client expects, validation should fail. A missing binding is not the same as a matching binding.

If the token endpoint returns a second ID token, the client must validate it too. The two ID tokens may have different claim sets.

## Migration considerations

A deployment that currently uses the Hybrid flow can migrate to the code flow with PKCE.

The provider must advertise `code` in response types. The client registration must allow it. The client adds verifier generation to the login path. The response type changes from a hybrid value to `code`.

The callback no longer needs fragment parsing. It receives a code and state in the query string. The client validates state and exchanges the code with the verifier.

The client removes hash claim checks. The access token now arrives from the token endpoint. There is no front-channel token to bind.

The user experience does not change. The login page and consent screen stay the same. The only visible change may be an extra network call before the application loads.

A provider can support both flows during migration. Registration can list both response types. Once all clients have moved, the provider can remove the hybrid values.

## Security properties in summary

The Hybrid flow has one strong property and several weaknesses. The strong property is an early signed ID token. A client can validate identity before a back-channel call.

The weaknesses follow from front-channel token delivery. Tokens and codes are visible to the browser. They require JavaScript. They depend on hash claims for binding. They create more places for secrets to leak.

The `code id_token` response is the most defensible hybrid variant. The access token stays on the back channel. The client binds the code to the signed token with `c_hash`. The exposure is limited to the code and the ID token.

The `code token` response is weaker. It returns an access token but no signed ID token from the front channel. There is no signed binding at that stage.

The `code id_token token` response exposes the most. All values travel through the browser. Every hash check must be correct.

A client that must use a hybrid response should choose the narrowest variant that works. It should never request values it does not need.

## Final note

The Hybrid flow is part of OpenID Connect history. It solved a real problem when browser clients had few options. Today the Authorization Code flow with PKCE provides the same identity assurance with less exposure. Read the hybrid definitions to understand legacy systems. Choose the code flow for new ones.

## Detailed validation ordering

The order of validation steps in a hybrid response is not arbitrary. Each step produces the inputs for the next.

The client first parses the fragment. Without parsing, there are no values to check. It then validates state, because state tells the client whether this response belongs to a pending request. A response that fails state is discarded before any token processing.

Next comes ID token signature validation. The hash claims live inside the signed token. If the signature is not verified, those claims can be forged. The client uses keys from the discovered JWKS endpoint and checks issuer and audience at the same time.

Then come the hash comparisons. The client computes each hash from the raw front-channel value. A match binds that value to the signed token. A mismatch invalidates the response.

Only then does the client exchange the code. The code has passed a binding check. The token endpoint still performs its own checks on client authentication, redirect URI, and single use.

Finally the client validates any ID token from the token response. This token may differ from the front-channel token. Both are trusted only after validation.

A client that reorders these steps creates gaps. Validating a hash before the signature trusts an unverified claim. Exchanging a code before the state check wastes a token exchange on an invalid callback.

## Closing perspective

The Hybrid flow teaches a useful lesson. A value that travels through the browser needs a binding to something that did not. In this flow, that binding is a hash inside a signed token. The same idea appears elsewhere in identity protocols.

## Summary

The Hybrid flow returns a code and some tokens from the authorization endpoint. Hash claims bind those values to the signed ID token. The client must validate the ID token, compare hashes, and then exchange the code. The flow exposes tokens to the browser and needs fragment handling. Modern guidance prefers the Authorization Code flow with PKCE.

The next note explains the legacy status of the Implicit flow.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Multiple Response Type Encoding Practices](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html) — OpenID Foundation. February 2014. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
