---
title: UserInfo Endpoint
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - userinfo
  - bearer-token
  - claims
  - privacy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 Bearer Token Usage RFC 6750
---

# UserInfo Endpoint

> [!info]+ Key idea
>
> The UserInfo endpoint is a protected resource that returns claims about the authenticated user when presented with an access token. The response is accepted only after the client checks the token and matches the response subject to the ID token subject.

## Role of the endpoint

The ID token carries authentication facts. It is intentionally small. An application often needs more profile data. The UserInfo endpoint supplies that data.

OpenID Connect Core defines the endpoint as a protected resource. When a client presents an access token, the endpoint returns authorised information about the end user represented by the corresponding authorization grant. The endpoint must use HTTPS. It may have a port, a path, and query parameters.

The endpoint is advertised in discovery with `userinfo_endpoint`. The field is recommended. A provider that does not offer UserInfo may still support OpenID Connect, because the ID token can carry all needed claims.

This note focuses on the endpoint as an architecture component. It covers request forms, response forms, validation, errors, and operations. Claim names and scopes are described in [[04-Claims-and-UserInfo]].

## Request forms

The client calls the endpoint with the access token from the token response. RFC 6750 defines three bearer token methods.

| Method | Form | Recommendation |
|---|---|---|
| Authorization header | `Authorization: Bearer <token>` | Recommended |
| Form parameter | `access_token` in POST body | Allowed, less preferred |
| Query parameter | `access_token` in URL | Not recommended |

The Authorization header is preferred because URLs are recorded in browser history, proxy logs, and referrer headers. The specification requires that clients use TLS.

Both GET and POST are supported by many providers. The core specification does not mandate a single method. Clients should follow provider documentation.

An illustrative request follows. All values are synthetic.

```http
GET /connect/userinfo HTTP/1.1
Host: idp.example.test
Authorization: Bearer synthetic-access-token-value
Accept: application/json
```

## Response forms

### JSON response

The default response is a JSON object. The content type is `application/json`. The object contains claim names and values.

```json
{
  "sub": "248289761001",
  "name": "Avery Labuser",
  "given_name": "Avery",
  "family_name": "Labuser",
  "email": "avery.labuser@example.test",
  "email_verified": true,
  "locale": "en-US",
  "updated_at": 1764163200
}
```

All values above are synthetic. The response contains only claims the client requested and the user approved.

### Signed response

The provider may return a signed JWT. The content type is `application/jwt`. Discovery advertises supported algorithms with `userinfo_signing_alg_values_supported`.

A signed UserInfo response gives integrity and authenticity. It is valuable when claims drive security decisions. The client must validate the signature before it uses the claims. The client must also check the issuer when the JWT carries one.

### Encrypted response

Encryption is also possible. Discovery advertises `userinfo_encryption_alg_values_supported` and `userinfo_encryption_enc_values_supported`. A provider that encrypts must follow the registered key arrangement. A client must be configured with the matching keys.

## Response validation

The client performs these checks in order.

1. Confirm that the call was made over TLS to the discovered endpoint.
2. If the response is a JWT, validate the signature with a trusted key.
3. If the response is a JWT, validate the issuer when present.
4. Confirm that the response contains a `sub` claim.
5. Compare the response `sub` with the `sub` claim in the validated ID token.
6. Use only claims that were requested.
7. Ignore claims the client does not understand.
8. Apply application rules to verified flags.

The subject comparison is the critical control. Without it, an attacker who controls a token for another subject could attach their claims to a session. The specification states that the subject in the UserInfo response must match the subject in the ID token.

> [!important]+ Validate the ID token first
>
> The ID token is the reference for the subject. A client must validate the ID token completely before it calls UserInfo. If the ID token fails validation, the whole login fails. UserInfo must not be called with tokens from that response.

## Error responses

UserInfo uses bearer token error rules. Common cases follow.

| Status | Situation | Response feature |
|---|---|---|
| 401 | Missing, expired, or invalid access token | `WWW-Authenticate` header |
| 403 | Token lacks the required scope | `error=insufficient_scope` |
| 400 | Malformed request | OAuth error object |
| 500 | Provider failure | Server error |

An illustrative insufficient scope response follows.

```http
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope", error_description="Scope email was not granted"
Content-Type: application/json
```

The client must not retry with a different token from a different login. It must either continue without the claim or restart authentication with a corrected scope request.

## Architecture diagram

The following diagram shows the endpoint in context. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Token endpoint returns access token"] --> B["Client validates ID token first"]
  B --> C["Client sends bearer token to UserInfo"]
  C --> D["UserInfo validates token and scope"]
  D --> E["UserInfo returns JSON or JWT claims"]
  E --> F["Client checks response subject"]
  F --> G["Subject matches ID token subject"]
  G --> H["Client stores approved claims"]
  F --> I["Subject mismatch rejects response"]
```

Read the diagram as a gate. The subject check decides whether the data is usable.

## Full authentication flow with UserInfo

The complete flow below shows where the endpoint is called.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected page
  RP->>U: Redirect with openid and profile scopes
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with code
  RP->>OP: Token request with code
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token and record subject
  RP->>OP: GET UserInfo with bearer token
  OP->>OP: Validate access token and scope
  OP->>RP: Claims with sub
  RP->>RP: Compare subjects
  RP->>U: Create session with approved claims
```

Notice that UserInfo comes after ID token validation. The endpoint is optional. A client that needs only the subject may skip it.

## Security analysis

### Assets

The response may contain personally identifiable information. The access token in the request is a bearer credential. A signed response carries a trust value through the provider's signature.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Subject mismatch | Wrong claims in a session | Compare with ID token subject |
| Token in URL | Token leakage | Use Authorization header |
| Unsigned JWT accepted | Claim forgery | Validate signature and issuer |
| Over-collection | Privacy harm | Request minimal scopes and claims |
| Cached response reuse | Stale or wrong identity | Bound cache lifetime and key by subject |
| Response injection | Application confusion | Ignore unknown claims and validate context |

Residual risk remains. Claims are assertions. The client cannot independently verify most profile values. Verified flags help but depend on provider process.

> [!warning]+ UserInfo is not an authentication endpoint
>
> A successful UserInfo call does not prove a new login. It proves that the access token was accepted. Authentication proof comes from the validated ID token.

## Practical example: calling UserInfo safely

The following Python example calls UserInfo with the standard library. It uses a synthetic token from an environment variable. It checks the subject match.

Purpose. Show a safe request and the required subject check.

Prerequisites. Python 3.9 or later. A local provider with UserInfo enabled.

Dependencies. Standard library only. Production clients should use a maintained HTTP and JOSE library.

Installation. No install step.

```python
import json
import os
import urllib.request

userinfo_endpoint = os.environ.get(
    "OIDC_USERINFO_ENDPOINT", "https://idp.example.test/connect/userinfo"
)
access_token = os.environ.get("SYNTHETIC_ACCESS_TOKEN", "synthetic-token-value")
id_token_sub = os.environ.get("SYNTHETIC_ID_SUB", "248289761001")

request = urllib.request.Request(
    userinfo_endpoint,
    headers={
        "Authorization": "Bearer " + access_token,
        "Accept": "application/json"
    },
    method="GET"
)

with urllib.request.urlopen(request, timeout=10) as response:
    content_type = response.headers.get("Content-Type", "")
    if "application/json" not in content_type:
        raise RuntimeError("Unexpected content type. Signed handling required")
    claims = json.load(response)

if claims.get("sub") != id_token_sub:
    raise RuntimeError("UserInfo subject mismatch. Discard claims")

approved = {}
for name in ("name", "email", "email_verified", "locale"):
    if name in claims:
        approved[name] = claims[name]

print("subject verified:", True)
print("approved claim names:", sorted(approved.keys()))
```

Explanation of the code.

- The endpoint and values come from environment variables with synthetic defaults.
- The token is sent in the Authorization header.
- The content type is checked. A JWT response needs different handling.
- The subject comparison happens before any claim is stored.
- Only an approved claim list is copied. Extra claims are ignored.
- The script prints claim names, not values.

Execution.

```bash
export SYNTHETIC_ACCESS_TOKEN="synthetic-token-value"
export SYNTHETIC_ID_SUB="248289761001"
python3 call_userinfo.py
```

Expected output format. Two lines. Illustrative output follows. It is not captured output.

```text
subject verified: True
approved claim names: ['email', 'email_verified', 'locale', 'name']
```

Error handling. An HTTP 401 or 403 should stop the claim retrieval. A content type mismatch should stop processing. A subject mismatch is a security event.

Security considerations. Do not log the token. Do not log all claim values. Do not skip the subject check when the ID token came from cache.

Limitations. The script does not support signed responses. It does not implement token expiry checking. It does not cache results. Code status: NOT_TESTED in this note.

Testing. Change the synthetic subject and confirm the mismatch error. Return an unexpected content type and confirm the second error.

## Access token validation at UserInfo

The UserInfo endpoint is a protected resource. It must validate the access token before it releases claims. The rules come from OAuth 2.0 bearer token usage and from provider policy.

The endpoint checks the token type. The common type is Bearer. A bearer token is used by whoever holds it. The endpoint does not check a key from the client.

The endpoint checks validity. An opaque token is checked against the provider's token store or through introspection. A JWT token is verified with the provider's keys. The signature, issuer, audience, expiry, and issue time all matter.

The endpoint checks audience. The token must be intended for UserInfo or for a resource set that includes UserInfo. A token issued for a different API must be rejected. Resource indicators from RFC 8707 help express this intent.

The endpoint checks scope. The token must contain the scopes that authorise the requested claims. A token with only `openid` may return only the subject. A token with `email` may return the email claim.

The endpoint checks revocation. A token that belongs to a revoked grant must not work. Revocation may follow logout or an administrator action.

These checks happen on every call. A cached validation result is dangerous if the token is revoked. A provider may cache for a very short period with a bounded lifetime.

> [!important]+ UserInfo does not authenticate the user
>
> A valid access token proves that a grant exists. It does not prove that the user is present. The ID token carries the authentication event. Do not treat a successful UserInfo call as a new login.

## Response models and when to use them

A provider may return claims in three forms. Each form has a place.

Plain JSON is the default. It is easy to use. It is protected by TLS in transit. It provides no integrity after the TLS connection ends. A client that immediately stores the values in its own session does not need more.

A signed JWT adds integrity and origin authentication. It is useful when claims pass through several services. A downstream service can verify the signature without calling the provider. It must still check the issuer and the intended audience.

An encrypted JWT adds confidentiality beyond TLS. It is useful when claims pass through an untrusted intermediary. It requires key setup at registration. It adds complexity that most simple applications do not need.

The choice is advertised through discovery. `userinfo_signing_alg_values_supported` lists signing algorithms. `userinfo_encryption_alg_values_supported` and `userinfo_encryption_enc_values_supported` list encryption algorithms. The client should negotiate these at registration.

A client must handle the content type it receives. `application/json` means a JSON object. `application/jwt` means a JWT string. Treating a JWT as JSON will fail. Treating JSON as a JWT will also fail.

## Worked scenario: a subject mismatch

Consider a synthetic RP that validates an ID token with subject `248289761001`. The RP stores that subject for the login. It then calls UserInfo with the access token from the same token response.

The provider returns a JSON object with subject `248289761002`. Everything else looks correct. The name and email are well formed.

A careless client stores the name and email in the session for subject `248289761001`. The session now mixes two identities. In the best case the user sees the wrong display name. In the worst case an attacker has arranged the response so that the RP attaches attacker-controlled data to a victim session.

A correct client compares the subjects first. The values differ. It discards the entire UserInfo response. It may log an event with the issuer and both subjects. It must not log claim values. It continues the login with ID token claims only, or fails the login if the claims are essential.

How could the mismatch happen legitimately? A provider bug is one cause. A client bug is another. The client may have used an access token from a different login. A cached token keyed only by client identifier can cause this. The cache key must include subject and issuer.

How could an attacker cause it? The attacker may replay a UserInfo response from their own session. If the client does not check the subject, the attacker's claims are attached to the victim's session. This can enable account linking errors and misleading audit records.

The fix is always the same. Validate the ID token first. Store its subject. Compare the UserInfo subject to that stored value. Reject on mismatch.

## Common mistakes and misconceptions

Mistake one. Calling UserInfo before validating the ID token. The reference subject is not yet trustworthy.

Mistake two. Skipping the subject match. This is a frequent integration bug.

Mistake three. Putting the token in a query parameter. URLs leak.

Mistake four. Assuming a 200 response always contains JSON. Signed and encrypted forms exist.

Mistake five. Using UserInfo data for authorisation decisions. Authorisation belongs in application policy.

Mistake six. caching claims forever. Profile data changes. A bounded lifetime is needed.

## Advanced considerations

Caching UserInfo results improves latency. The cache key should include issuer, subject, and a hash of the access token. A cache keyed by subject alone can serve stale data to a new login. A short lifetime limits privacy exposure.

Signed UserInfo responses are useful when claims travel through several components. A downstream service can verify the signature without calling the provider. It must still check the issuer and audience.

Rate limiting matters at the provider. A client that calls UserInfo on every page load creates load. A better design loads claims once at login and stores them in the session.

Multi-tenant clients must use the endpoint from the same issuer as the ID token. Calling a tenant B endpoint with a tenant A token should fail. A client that mixes them may leak data across tenants.

Audit logs should record issuer, subject, endpoint, success, and claim names. Claim values should not be logged. The subject is a better correlation key than email.

## Caching and performance

UserInfo adds a network round trip to every login. At scale, that round trip matters. Clients cache results. Caching must be done carefully.

The cache key should include the issuer, the subject, and a hash of the access token. A key based only on the subject can return stale claims to a new session. A key based on the token alone may collide across issuers. The composite key avoids both.

The cache lifetime should be short. Profile data changes. A user may update an email address or a name. A lifetime of minutes is reasonable for a login flow. A lifetime of hours is better suited to a background profile cache with explicit refresh.

A cache entry should not contain the raw token. Store only approved claims. Encrypt sensitive values at rest. Apply the same access controls as the application session store.

Cache invalidation follows logout. When the client ends a session, it should remove the cache entries for that subject. When the provider sends a logout notification, the client should also clear profile data.

Rate limiting is the provider's concern. A client that calls UserInfo on every page load creates unnecessary load. Load claims once at login and store them in the session.

## Multi-tenant and federation considerations

A client that serves several providers must call the correct UserInfo endpoint. The endpoint comes from the metadata of the issuer used at login. It is not derived from the token value.

A token from one issuer presented to another issuer's UserInfo endpoint should fail. Audience and signature checks stop it. A client that mistakenly makes that call may leak the token to the wrong provider. Store the endpoint with the issuer in the pending session record.

Claim names may mean different things at different providers. A `groups` claim at one issuer may be an application role. At another it may be an organisation unit. Do not merge claim sets from different issuers without a mapping.

Subject values are not globally unique. Two issuers may use the same string for different users. The composite key of issuer plus subject is the only safe identity reference. Use it in sessions and audit logs.

Privacy rules may differ across jurisdictions. A claim that is allowed at one provider may require extra consent at another. The client should apply its own policy to the claims it stores.

## Final guidance

UserInfo is a data source, not a login proof. Validate the ID token first. Send the access token in a header. Check the content type before you parse the body. Compare the response subject with the stored subject. Store only the claims you approved. Cache briefly and key by issuer and subject. These habits prevent most integration errors.

A final point about user experience. A failed UserInfo call does not have to fail the whole login. If the essential identity is already in the ID token, the client can continue with reduced profile data. It should tell the user which features are limited. A silent partial failure is harder to diagnose than a clear message.

For support teams, record the endpoint, status code, and issuer on failure. Do not record the token. That record is often enough to distinguish an expired token from a scope problem.

## Why the subject match is mandatory

The ID token and the UserInfo response are two separate messages. They arrive at different times. They are protected by different mechanisms. The only thing that ties them together is the subject identifier. Without a check, the client has no way to know that the profile data belongs to the authenticated user.

An attacker who obtains a valid access token for their own account can call UserInfo and capture a response. If the client accepts that response in a victim's login, the victim's session shows the attacker's name and email. This sounds like a cosmetic issue. It becomes serious when applications use email for account linking, audit records, or recovery.

The check is simple. Store the subject from the validated ID token. Compare it with the subject in the UserInfo response. Reject on mismatch. The specification makes this a requirement, not a suggestion.

There is a related rule about the token itself. The access token must be the one issued in the same authorization grant. A token from another login will often carry a different subject. A client that reuses tokens from a cache may hit this problem even without an attacker.

Finally, remember that the subject is opaque. It is not a name or an email address. Comparing subjects is a byte-for-byte comparison of an identifier. Trying to compare names or emails is both weaker and privacy-invasive.

## Summary

UserInfo returns profile claims for a valid access token. The recommended request uses the Authorization header. Responses may be JSON, signed JWT, or encrypted. The client must validate the ID token first and match the response subject to the ID token subject. Errors follow bearer token rules. Claims are assertions and should be minimised.

The next note covers the end-session endpoint.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. October 2012. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
