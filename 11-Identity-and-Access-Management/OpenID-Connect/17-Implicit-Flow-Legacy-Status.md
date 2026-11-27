---
title: Implicit Flow Legacy Status
module: Identity and Access Management
category: OpenID Connect
difficulty: Advanced
tags:
  - openid-connect
  - implicit-flow
  - legacy
  - rfc-9700
  - deprecation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 Security Best Current Practice RFC 9700
---

# Implicit Flow Legacy Status

> [!info]+ Key idea
>
> The Implicit flow returns all tokens from the authorization endpoint through the browser. It cannot authenticate the client or issue refresh tokens safely. RFC 9700 says the implicit grant should not be used. New OpenID Connect deployments should use Authorization Code with PKCE.

## What the Implicit flow is

OpenID Connect Core defines the Implicit flow as a flow in which all tokens are returned from the authorization endpoint. Neither the token endpoint nor an authorization code is used.

The flow is selected by two response types.

| Response type | Returned values |
|---|---|
| `id_token` | ID token only |
| `id_token token` | ID token and access token |

OAuth 2.0 also defines a `token` response type for implicit authorization. OpenID Connect does not use it alone, because no ID token would be returned.

The values are returned in the URL fragment. JavaScript at the callback page must read them. The server never sees them in the HTTP request.

## Why it existed

Early browser-only applications had no backend. They could not call a token endpoint without exposing a client secret. They could not keep a client secret at all. The Implicit flow let them obtain tokens directly from the redirect.

The design solved a real problem in 2014. Browser applications were common. Cross-origin requests were limited. A flow that avoided a backend was attractive.

The security community learned two things over time. First, tokens in browser URLs leak in many ways. Second, a browser-only client can use PKCE with the Authorization Code flow, so no secret is needed. RFC 7636 and later RFC 9700 changed the recommendation.

## Current status

RFC 9700 is the OAuth 2.0 Security Best Current Practice, published in January 2025. It states that the implicit grant should not be used. This guidance applies to the OAuth 2.0 implicit grant. OpenID Connect inherits the same risk because it uses the same delivery mechanism.

OpenID Connect Core still defines the flow. Existing deployments may rely on it. The specification has not been removed. The guidance for new deployments is clear.

> [!warning]+ Do not choose the Implicit flow for a new application
>
> The flow exposes tokens to the browser, cannot authenticate the client, and cannot use refresh tokens safely. Use Authorization Code with PKCE instead. This applies to browser-only clients as well.

## Full flow diagram

The following diagram shows the Implicit flow. It is included so a reader can recognise a legacy integration and migrate it.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request login
  RP->>U: Redirect with id_token token response type
  U->>OP: Authentication request with openid scope
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback fragment with ID token and access token
  RP->>RP: JavaScript reads fragment
  RP->>RP: Validate ID token signature and nonce
  RP->>RP: Compute at_hash from access token
  RP->>U: Create session
```

Notice what is missing. There is no token endpoint call. There is no client authentication step. There is no code exchange.

## Validation in the Implicit flow

The client still validates the ID token. The required checks include signature, issuer, audience, expiry, issued at, and nonce.

When an access token is returned in the same response, the ID token contains an `at_hash` claim. The client computes the hash from the raw access token and compares it with the claim. This binds the two values.

The client must read the fragment on the callback page. It must clear the fragment after reading. It must not record it in logs or analytics.

The nonce is especially important here. The ID token came through the browser. Without a nonce, a captured token from an earlier login could be replayed.

## Comparison with recommended flows

| Property | Implicit | Code with PKCE |
|---|---|---|
| Tokens exposed to browser | Yes | No |
| Client authentication | No | Yes for confidential clients |
| Refresh token | No | Yes |
| Code protection | Not applicable | PKCE |
| Token endpoint used | No | Yes |
| Round trips | One | Two |
| Current guidance | Should not be used | Recommended |

The table shows why the Implicit flow lost favour. The one-round-trip advantage is small. The exposure and missing controls are large.

## Security analysis

### Assets

The access token and ID token both travel through the browser. The access token grants resource access. The ID token proves authentication. Both are exposed to scripts on the callback page.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Token in browser history | Token exposure | Clear fragment after reading |
| Token in referrer header | Token exposure | Fragment avoids this, but scripts may forward |
| Malicious script on callback | Token theft | Strict script control and content security policy |
| ID token replay | Wrong identity accepted | Nonce and expiry |
| Access token substitution | Wrong token used | at_hash comparison |
| No client authentication | Client impersonation | Not fixable in this flow |

The last row is the structural problem. PKCE cannot be added to the Implicit flow because there is no code. Client authentication cannot be added because there is no back-channel call.

Residual risk is high. A cross-site scripting flaw on the callback page can steal both tokens. A browser extension can read the address bar before the fragment is cleared.

## Practical example: recognising a legacy response

The following example is illustrative. It shows a legacy callback fragment. All values are synthetic. It is not captured output.

```text
https://spa.example.test/callback#id_token=eyJhbGciOiJSUzI1NiJ9.synthetic-payload.synthetic-signature&access_token=synthetic-access-token-value&token_type=Bearer&expires_in=300&state=synthetic-state-991
```

Explanation.

- The values appear after the `#` character. The server does not receive them in the request line.
- The response contains an ID token and an access token.
- State is present and must be validated.
- The client must parse the fragment with JavaScript.
- The client must clear the fragment after reading it.

A modern replacement uses `response_type=code` with a PKCE challenge. The callback then carries only a code and state. Tokens arrive from the token endpoint. See [[15-Authorization-Code-with-PKCE]].

## Migration path

Migrating a legacy client follows a defined sequence.

1. Register the client for the Authorization Code flow with PKCE. Keep the same redirect URI if possible.
2. Add a token endpoint call to the client backend, or add a public-client token exchange if there is no backend.
3. Generate a verifier and challenge before the redirect.
4. Change the response type from `id_token` or `id_token token` to `code`.
5. Handle the callback by validating state and exchanging the code.
6. Validate the ID token from the token response.
7. Remove fragment parsing code.
8. Restrict the registration so the implicit response types are no longer allowed.
9. Monitor for failures during rollout.

The user should not notice the change. The visible login experience stays the same.

A provider can help migration by disabling implicit response types for clients that no longer need them. Discovery advertises supported response types. A provider may narrow the list per client.

## Common mistakes and misconceptions

Mistake one. Believing the Implicit flow is more secure because tokens never reach a server. Tokens reach the browser, which is a hostile environment.

Mistake two. Assuming PKCE can be added without changing the response type. PKCE needs a code.

Mistake three. Skipping `at_hash` validation. A substituted access token would go unnoticed.

Mistake four. Forgetting to clear the fragment. The values remain in the address bar.

Mistake five. Treating the specification's continued definition of the flow as an endorsement. RFC 9700 gives the current guidance.

Mistake six. Using the Implicit flow to avoid a backend. A public client with PKCE solves the same problem.

## Advanced considerations

Some legacy systems require the Implicit flow for compatibility with old libraries. In that case, reduce exposure. Use only `id_token` when no access token is needed. Keep the callback page minimal. Apply a strict content security policy. Clear the fragment immediately. Use a short token lifetime.

Hybrid flows also expose tokens through the front channel. See [[16-Hybrid-Flow]]. A migration from either flow follows the same path.

A provider that still supports the Implicit flow should not enable it by default for new clients. Registration should list only the response types the client needs. This is a practical application of least privilege.

Audit records should mark which flow was used. A dashboard that shows implicit logins helps track migration progress.

## Detailed history of the guidance change

The Implicit flow was part of OAuth 2.0 from the start in 2012. OpenID Connect Core adopted it in 2014 for browser clients. At that time, many browsers had limited cross-origin support. A back-channel call from JavaScript was difficult. Returning tokens in the fragment was a practical answer.

Over the following years, several patterns of misuse appeared. Tokens were found in browser history. Tokens were captured by scripts injected through cross-site scripting. Access tokens intended for one API were used at another. The fragment avoided referrer headers, but it did not avoid scripts.

In 2015, RFC 7636 introduced PKCE. It showed that a public client could use the Authorization Code flow safely. The client did not need a secret. It needed a verifier kept in memory.

In 2020, RFC 8725 collected JSON Web Token best practices. It warned about token confusion and weak validation.

In January 2025, RFC 9700 became the current OAuth Security Best Current Practice. It states that the implicit grant should not be used. It also requires PKCE for public clients. This is the guidance that applies today.

The specifications were not deleted. OpenID Connect Core still describes the Implicit flow. That is for compatibility with existing deployments. A reader should separate "defined in the specification" from "recommended for new systems".

## Anatomy of token exposure

A token in a fragment has several copies. Understanding them explains the risk.

The address bar shows the fragment until the page clears it. A shoulder surfer or a screen recording can capture it.

Browser history may record the URL. A later navigation can restore it. A user profile sync may copy history to another device.

Scripts on the callback page can read the fragment. Any script from any origin included in that page has the same access. A compromised third-party library becomes a token theft path.

Client-side code often sends the fragment to a backend for processing. That message can be logged. A support tool may record network traffic.

A browser extension with permission to read page URLs can see the fragment. Extensions run with significant privileges.

Fragment encoding avoids one path. The fragment is not sent in the HTTP request and is not included in referrer headers. That was the original reason for using it. It does not address the other paths.

The Authorization Code flow removes the token from all of them. The browser sees only a code. The code is short-lived and protected by state and PKCE.

## Migration worked example

Consider a synthetic single-page application at `spa.example.test`. Today it uses `response_type=id_token token`. It reads tokens from the fragment. It has no backend.

The migration starts at the provider. Register the client for `response_type=code` and mark it as public. Confirm that the provider supports PKCE. Confirm that CORS is enabled at the token endpoint.

Next, change the client. Before each login, generate a verifier and an S256 challenge. Generate state and nonce. Store the verifier in memory. Send an authorization request with `response_type=code`, the challenge, state, and nonce.

At the callback, read the code and state from the query string. Compare state. Post the code, verifier, and client identifier to the token endpoint. Receive tokens in the response body.

Validate the ID token. Call UserInfo with the access token. Compare subjects. Create the application session.

Clear the old fragment parsing code. Remove it from the build. Restrict the registration so the implicit response type is no longer allowed.

Test with a synthetic user. Confirm that no token appears in any URL. Confirm that the callback page no longer needs a fragment parser.

## Guidance for legacy deployments

Some systems cannot migrate quickly. Reduce exposure in the meantime.

Use `id_token` alone when no access token is needed. Fewer tokens in the browser mean less to steal.

Keep the callback page minimal. Remove analytics and third-party scripts from it. Apply a strict content security policy.

Clear the fragment as early as possible. Use history replacement to remove it from the address bar.

Use short token lifetimes. A stolen token then has a small window.

Monitor for cross-site scripting in the application. A token theft incident often starts with a script injection flaw.

Plan the migration. Record which clients still use the flow. Track progress. A flow that is defined but discouraged should not be a permanent design choice.

## Comparing the two implicit response types

OpenID Connect Core defines two implicit response types. They are not equivalent.

The `id_token` response returns only an ID token. The client receives proof of authentication. It does not receive an access token. It cannot call UserInfo. The client must rely on claims in the ID token. This is the safer of the two because only one token is exposed.

The `id_token token` response returns an ID token and an access token. The access token allows UserInfo calls. The ID token carries an `at_hash` claim that binds the access token to the signed response. The client must compute the hash and compare.

A client that only needs to know who the user is should never request the access token. Reducing the number of tokens in the browser reduces the impact of a leak.

Neither response type supports refresh tokens. OAuth 2.0 does not issue refresh tokens in the implicit grant. A client that needs long-lived access must use a different flow.

Neither response type authenticates the client. The token endpoint is not used. The provider has no way to verify which client received the token.

The response values arrive in the fragment. The callback page must have JavaScript. A client that cannot run scripts cannot complete the flow.

## The at_hash check

When an access token is returned from the authorization endpoint, the ID token contains an access token hash. The client must verify it. The rule is the same as for the hybrid flow.

Compute SHA-256 over the ASCII representation of the raw access token. Take the left-most half of the digest. Base64url encode it without padding. Compare the result with the `at_hash` claim from the validated ID token.

A constant-time comparison is preferred. A mismatch means the access token does not belong to this authentication response. The client must discard both tokens.

The check depends on the ID token signature. If the signature is not verified, the hash claim is meaningless. An attacker can place any hash in an unsigned token.

The check also depends on using the raw token. Decoding or re-encoding the access token changes the bytes and breaks the hash. An opaque access token must be used exactly as returned.

A client that caches the access token should compute the hash at the time of receipt. The cached value may be transformed by storage.

## Long-term support decision

An organisation that still runs an implicit client must make a decision. Keep it with compensating controls, or migrate.

Keep it when the client is frozen and cannot be changed. Apply strict callback script control. Use short token lifetimes. Monitor for script injection. Document the risk.

Migrate when the client is maintained. The migration path is well understood. The code flow with PKCE needs no secret in a browser. The change is mostly in the client library.

A provider can help by showing which clients still use implicit response types. Registration records the allowed response types. A review of that data identifies migration candidates.

## Why the recommendation changed

A reader may wonder why a flow defined in the core specification is discouraged. The answer is that specifications describe mechanisms. Security guidance describes when to use them.

OpenID Connect Core was published when browser applications had limited options. The Implicit flow was a reasonable answer to a real constraint. It gave a browser client a signed identity token without a backend.

Two things changed. PKCE made the Authorization Code flow usable by public clients. Browser implementations improved. The constraint disappeared.

At the same time, the industry gained experience with token theft. Tokens in URLs appeared in logs. Scripts on callback pages read fragments. Cross-site scripting turned into account takeover. The exposure was not a theoretical concern.

RFC 9700 captures the resulting guidance. It says the implicit grant should not be used. It also requires PKCE for public clients. The two statements belong together. The replacement flow exists and is safer.

A note in a knowledge base must separate these layers. "Defined by OpenID Connect Core" is a fact about the specification. "Not recommended for new deployments" is a fact about current security practice. Both are true.

## Reviewing an existing deployment

An assessment of a legacy implicit client should ask several questions.

Does the client need an access token? If not, the `id_token` response is already narrower.

Is the callback page free of third-party scripts? Any script can read the fragment.

Is the fragment cleared immediately? A lingering value can be captured.

Are token lifetimes short? A short lifetime reduces the value of a leak.

Is the client maintained? An unmaintained client may be impossible to migrate. A maintained client should have a migration plan.

Can the provider disable implicit response types? Registration controls which response types a client may use.

What would a token theft incident look like? The answer determines whether compensating controls are enough.

## Final note

The Implicit flow is a legacy mechanism. Recognise it by the fragment on the callback. Understand its validation rules when you inherit a system. Do not choose it for a new one.

## The value of recognising legacy patterns

Legacy protocols remain in production for years. A security engineer will meet them during reviews. Recognising the pattern quickly is useful.

A callback URL with a hash fragment is the first sign. A callback page that runs JavaScript to parse tokens is the second. A client registration that lists `id_token` or `id_token token` as response types is the third. A provider discovery document that advertises those response types is the fourth.

Once recognised, the review asks about compensating controls. Are tokens cleared quickly? Are scripts controlled? Are lifetimes short? Is there a migration plan?

A reviewer should not simply report that a flow is old. The finding should explain the risk and the path forward. RFC 9700 gives the authority for the recommendation. The Authorization Code flow with PKCE gives the replacement.

## Closing perspective

The Implicit flow is a product of its time. It solved a problem that no longer exists. Its continued definition in the core specification supports compatibility, not preference. A learner should understand it well enough to recognise it and migrate it.

## Validation details for inherited clients

A team that inherits an implicit client must review several validation steps. These are the same checks a code-flow client performs, applied to front-channel tokens.

Signature validation comes first. The ID token is signed. The client verifies with a key from the provider's JWKS endpoint. It does not use a key embedded in the token header.

Issuer validation comes second. The `iss` claim must match the configured issuer. A third-party token must be rejected.

Audience validation comes third. The `aud` claim must contain this client's identifier. A token issued for another client must be rejected.

Time validation comes fourth. The `exp` claim must be in the future. A small leeway for clock skew is acceptable.

Nonce validation comes fifth. The client stored a nonce before the redirect. It compares that value with the `nonce` claim. A mismatch rejects the token.

Access token hash validation comes sixth when an access token was returned. The client computes the hash from the raw token and compares with `at_hash`.

State validation applies to the response parameters. The client compares the returned state with the stored value before it uses any token.

All seven steps are required. A client that performs only signature validation is exposed to replay and substitution.

## Scope and consent in implicit requests

The request still uses the `openid` scope. Other scopes request claim sets. The consent screen shows those scopes. The user approves or denies.

A legacy client often requests more scopes than it needs. A review should narrow the list. Each extra scope increases the data available if a token is stolen.

The response mode is fragment by default. A client can request a different mode only when the provider supports it. Discovery lists supported response modes.

`prompt=none` works with implicit requests. The provider returns tokens or an error without interaction. The same session availability limitations apply.

## Comparison of migration targets

A team migrating from implicit has two main options.

The first option is Authorization Code with PKCE in a browser-only client. Tokens arrive from the token endpoint through a cross-origin request. The provider must support CORS. The verifier stays in memory. The flow works without a backend.

The second option is a backend-for-frontend pattern. The browser talks to a small server-side component. That component performs the code flow and holds tokens. The browser receives only a session cookie. This gives stronger storage and avoids cross-origin token calls.

The first option is simpler. The second is stronger. A high-assurance application should prefer the second.

A third option applies when the application already has a backend. The standard server-side code flow is used. This is the simplest migration of all.

## Summary

The Implicit flow returns tokens through the browser. It cannot authenticate the client or support refresh tokens safely. RFC 9700 says the implicit grant should not be used. New deployments should use Authorization Code with PKCE. Existing deployments should migrate. Recognising the fragment in a callback is the first step.

The next note covers refresh token usage.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Multiple Response Type Encoding Practices](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html) — OpenID Foundation. February 2014. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [OAuth 2.0 Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. October 2012. Accessed 2026-11-27.
