---
title: Claims and UserInfo
module: Identity and Access Management
category: OpenID Connect
difficulty: Beginner
tags:
  - openid-connect
  - claims
  - userinfo
  - scopes
  - privacy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OpenID Connect Discovery 1.0
---

# Claims and UserInfo

> [!info]+ Key idea
>
> Claims are pieces of information asserted about a user. OpenID Connect defines standard claims and a UserInfo endpoint that returns them. The relying party must match the UserInfo subject to the ID token subject before it uses the data.

## Why claims need a standard

An application that knows who a user is usually also needs a few facts about that user. It may need a display name. It may need an email address. It may need a locale to format dates.

Before OpenID Connect, every provider returned these facts in a different shape. One used `username`. Another used `user_name`. A third nested everything under `profile`. Clients had to write custom code for each provider.

OpenID Connect fixes this in two ways. It defines a standard set of claim names. It defines a standard endpoint that returns those claims in exchange for an access token.

## What a claim is

The specification defines a claim as a piece of information asserted about an entity. The entity is usually the end user. A claim has a name and a value.

Claims appear in two places.

- In the ID token. The ID token contains claims about the authentication event. It may also contain other requested claims.
- In the UserInfo response. The UserInfo endpoint returns claims about the end user.

The same claim name may appear in both places. The `sub` claim always appears in the ID token. The `sub` claim also appears in a UserInfo response. The values must match. That match is a critical validation step.

## Standard claims

OpenID Connect Core defines a catalogue of standard claims. Implementers should use these names rather than inventing new ones. The following table lists them.

| Claim | Meaning |
|---|---|
| `sub` | Subject identifier. Locally unique and never reassigned at the issuer. |
| `name` | Full name in displayable form. |
| `given_name` | Given name. |
| `family_name` | Family name. |
| `middle_name` | Middle name. |
| `nickname` | Short name or nickname. |
| `preferred_username` | Preferred shorthand name. |
| `profile` | URL of the user's profile page. |
| `picture` | URL of the user's profile picture. |
| `website` | URL of the user's website. |
| `email` | Email address. |
| `email_verified` | Boolean indicating whether the email was verified. |
| `gender` | Gender. |
| `birthdate` | Birth date in ISO 8601 format. |
| `zoneinfo` | Time zone from the IANA time zone database. |
| `locale` | Locale and script, usually a BCP 47 tag. |
| `phone_number` | Phone number. |
| `phone_number_verified` | Boolean indicating whether the phone number was verified. |
| `address` | JSON object containing address components. |
| `updated_at` | Time when the information was last updated. |

The `address` claim is a structured object. It may contain `formatted`, `street_address`, `locality`, `region`, `postal_code`, and `country`.

A claim is not guaranteed to be present. The provider may omit a claim for privacy reasons. The provider may omit a claim because the user did not consent. An application must handle missing claims gracefully.

> [!note]+ Standard does not mean universal
>
> Discovery lists `claims_supported` so that a client can learn which claims a provider may supply. The list is not exhaustive. A claim in the list may still be absent for a specific user.

## How scopes map to claims

OpenID Connect defines scope values that request sets of claims. This is the simplest way to ask for data.

| Scope | Claims requested |
|---|---|
| `openid` | Required. Requests an ID token and authentication. |
| `profile` | Name, given name, family name, profile URL, picture, website, gender, birthdate, zoneinfo, locale, and updated at. |
| `email` | Email and email verified. |
| `address` | Address. |
| `phone` | Phone number and phone number verified. |
| `offline_access` | A refresh token for access when the user is absent. |

Scopes are coarse. A client that asks for `profile` receives everything in that set that the provider is willing to release. Data minimisation is difficult with scopes alone.

The `claims` request parameter solves this. It lets the client request individual claims. Each request may be marked as essential or voluntary.

An essential claim is necessary for the task. If the provider cannot supply it, the user experience may be degraded. A voluntary claim is useful but not required.

The provider may support or ignore the `claims` parameter. Discovery advertises support with `claims_parameter_supported`. If the parameter is not supported, the client should fall back to scopes.

## Claim types

OpenID Connect Core defines three claim types.

- Normal claims. The claim value is included directly in the response. This is the common case.
- Aggregated claims. The claim value is a JWT that contains the actual claims. The JWT is signed by a separate claims provider.
- Distributed claims. The claim value provides a reference to a claims provider and an access token that can be used to retrieve the value.

Aggregated and distributed claims let one provider include data from another source. They are uncommon in simple deployments. They matter in federated identity systems. See the advanced section below.

## The UserInfo endpoint

The UserInfo endpoint is a protected resource. When a client presents an access token, the endpoint returns authorised information about the end user represented by the corresponding authorization grant.

The endpoint URL must use HTTPS. It may contain a port, a path, and query parameters. The URL is normally obtained from the `userinfo_endpoint` metadata field in discovery.

### Request

The client sends an HTTP GET or POST to the endpoint. RFC 6750 defines three ways to present a bearer token. The recommended way is the Authorization header.

```http
GET /connect/userinfo HTTP/1.1
Host: idp.example.test
Authorization: Bearer synthetic-access-token-value
Accept: application/json
```

The header above is illustrative. It uses a synthetic domain and a synthetic token string.

### Response

A successful response returns a JSON object by default. The object contains claims about the user.

```json
{
  "sub": "248289761001",
  "name": "Avery Labuser",
  "given_name": "Avery",
  "family_name": "Labuser",
  "preferred_username": "avery.labuser",
  "email": "avery.labuser@example.test",
  "email_verified": true,
  "locale": "en-US",
  "updated_at": 1764163200
}
```

The data above is synthetic. No real person is represented.

The response may instead be a signed JWT. Discovery advertises the supported signing algorithms with `userinfo_signing_alg_values_supported`. The content type is then `application/jwt`. A client that receives a JWT must validate it before use.

### Error response

An error response follows the bearer token rules. A missing or invalid token returns HTTP 401 with a `WWW-Authenticate` header. An insufficient scope returns HTTP 403 with an `error` value such as `insufficient_scope`.

### Response validation

The client must perform these checks.

1. Confirm that the response was received over TLS from the expected endpoint.
2. If the response is a JWT, validate its signature and issuer.
3. Confirm that the `sub` claim in the response matches the `sub` claim in the ID token.
4. Treat unknown claims as optional.
5. Use only claims that were requested and authorised.

The subject match is the most important check. Without it, a client could attach attacker-supplied profile data to a legitimate login.

## Claim request and response flow

The next diagram shows how a claim request becomes a response. Node IDs are quoted and the diagram contains no semicolons.

```mermaid
flowchart TD
  A["Relying Party reads discovery metadata"] --> B["Client builds scope and claims request"]
  B --> C["Authentication request sent through browser"]
  C --> D["OpenID Provider authenticates user"]
  D --> E["Consent collected for requested claims"]
  E --> F["Token endpoint returns ID token and access token"]
  F --> G["Client validates ID token subject"]
  G --> H["Client calls UserInfo with access token"]
  H --> I["UserInfo returns claim object"]
  I --> J["Client matches response subject to ID token subject"]
  J --> K["Client stores approved claims"]
```

Read the diagram as a sequence of dependencies. Discovery comes first because it tells the client what is possible. Consent comes before issuance because claims are personal data. The subject match comes before storage because it protects integrity.

## Full authentication flow with claims

The complete flow below places claims in context. It shows that UserInfo is an optional step after token validation.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected page
  RP->>U: Redirect with openid email profile scopes
  U->>OP: Authentication request
  OP->>U: Authenticate user
  OP->>U: Obtain consent for claims
  U->>RP: Callback with authorization code
  RP->>OP: Token request with code
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token and store subject
  RP->>OP: UserInfo request with access token
  OP->>RP: Claims including sub
  RP->>RP: Compare returned sub with ID token sub
  RP->>U: Show page with approved claims
```

Notice that the ID token arrives before UserInfo. The client validates it first. The subject from the ID token becomes the reference value. UserInfo data is accepted only if it refers to the same subject.

## Claim sources and precedence

A client may receive the same claim name from several places. The ID token may contain `email`. UserInfo may contain `email`. A request object may contain a requested value. The client needs a rule for which value wins.

The safest rule is to treat the ID token as authoritative for authentication context and UserInfo as authoritative for profile data. Authentication context includes issuer, subject, audience, time, nonce, and authentication method. Profile data includes name, email, locale, and address.

If a claim appears in both places and the values differ, the client should prefer the value from the more trusted source for that category. A differing `sub` value is an error, not a conflict to resolve. The client must reject the response.

Claim precedence also matters during account linking. An email address from an ID token may be unverified. An email address from UserInfo may carry `email_verified`. The client should require the verified flag before it links accounts. See [[32-Account-Linking-Vulnerabilities]].

Another source of confusion is direct claims from a provider API outside OpenID Connect. Such data is not covered by the protocol contract. It should be treated as untrusted until the client validates its own context.

> [!important]+ Unknown claims are ignored
>
> ID tokens and UserInfo responses may contain claims the client does not understand. The specification says that unrecognised claims must be ignored. A client must not reject a token just because it contains an extra claim.

## Worked HTTP UserInfo exchange

The following exchange is illustrative. All values are synthetic. It is not captured output.

The client presents the access token in the Authorization header. This is the recommended bearer token method from RFC 6750.

```http
GET /connect/userinfo HTTP/1.1
Host: idp.example.test
Authorization: Bearer synthetic-access-token-value
Accept: application/json
```

A successful response follows.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "sub": "248289761001",
  "name": "Avery Labuser",
  "email": "avery.labuser@example.test",
  "email_verified": true,
  "locale": "en-US"
}
```

Explanation of the exchange.

- The token is in a header, not in the URL. URLs are recorded in logs and history.
- The `Accept` header asks for JSON. A provider that supports signed responses may return `application/jwt` instead.
- The `sub` value matches the subject in the validated ID token. This is the check that makes the response safe to use.
- The response contains only claims the client requested and the user approved.
- The no-store header prevents caching by intermediaries.

A failure response follows.

```http
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope", error_description="Scope email was not granted"
```

The client must not retry with a different token. It should either continue without the claim or restart the authentication with a corrected scope request.

## Privacy design checklist

Data minimisation is a design choice, not a provider feature. Use these questions during review.

1. Does the application truly need each requested claim?
2. Can a less identifying claim serve the purpose?
3. Is the claim essential or voluntary?
4. Is consent obtained before release?
5. Is the claim stored only as long as needed?
6. Is access to stored claims limited to the component that needs them?
7. Are claim values excluded from logs and analytics?
8. Is there a documented deletion path?

A yes to all eight questions indicates a defensible design. A no on storage duration is a common finding in real assessments.

## Security analysis

### Assets

User claims may include personally identifiable information. Examples are email, phone number, address, and birth date. These values need privacy protection.

The access token used at UserInfo is also an asset. Anyone who holds it can read the claims.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| UserInfo subject mismatch | Wrong data attached to a session | Compare sub with ID token sub |
| Over-collection of claims | Privacy harm | Request only essential claims |
| Token sent in URL | Token leakage | Use Authorization header |
| Unsigned UserInfo JWT accepted | Claim forgery | Validate signature and issuer |
| Claim value used without consent | Policy violation | Honour consent and scope |
| Correlation across clients | Privacy harm | Use pairwise subject identifiers |

Residual risk remains. A provider may be compromise source for false claims. An RP must decide how much it trusts each claim. The `email_verified` and `phone_number_verified` flags help. Their meaning depends on the provider's verification process.

> [!warning]+ Claims are assertions, not facts
>
> A claim says that the issuer asserts a value. It does not prove that the value is true in an absolute sense. Use verified flags and provider assurance data when the value drives a security decision.

## Practical example: requesting and validating claims

The following Python example builds a claims request parameter and validates a synthetic UserInfo response. It uses the standard library. A production system should use a maintained JWT library for signed responses.

Purpose. Show how a client asks for individual claims and checks the subject match.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import json
import os
import urllib.parse

claims_request = {
    "userinfo": {
        "email": {"essential": True},
        "email_verified": {"essential": True},
        "locale": {"essential": False},
        "name": None
    },
    "id_token": {
        "auth_time": {"essential": True}
    }
}

encoded_claims = urllib.parse.quote(json.dumps(claims_request, separators=(",", ":")))
print("claims parameter:", encoded_claims)

synthetic_userinfo = json.loads(os.environ.get(
    "SYNTHETIC_USERINFO",
    '{"sub":"248289761001","email":"avery.labuser@example.test",'
    '"email_verified":true,"locale":"en-US"}'
))

id_token_sub = "248289761001"

if synthetic_userinfo.get("sub") != id_token_sub:
    raise RuntimeError("UserInfo subject mismatch. Discard the response")

for required in ("email", "email_verified"):
    if required not in synthetic_userinfo:
        raise RuntimeError("Essential claim missing: " + required)

print("subject match: ok")
print("email_verified:", synthetic_userinfo["email_verified"])
```

Explanation of the code.

- `claims_request` has two sections. The `userinfo` section requests claims from UserInfo. The `id_token` section requests claims in the ID token.
- An essential claim is marked with `{"essential": True}`. A voluntary claim is marked with `false`.
- A `None` value requests the claim with no special conditions.
- The JSON is compacted and URL encoded for use in an authorization request.
- The synthetic UserInfo response comes from an environment variable with a safe default.
- The subject comparison happens before any claim is used.
- Essential claims are checked explicitly.

Execution.

```bash
python3 request_claims.py
```

Expected output format. Two lines. The first is a long encoded string. The second pair of lines shows validation results. Illustrative output follows. It is not captured output.

```text
claims parameter: %7B%22userinfo%22%3A%7B%22email%22%3A%7B%22essential%22%3Atrue%7D...
subject match: ok
email_verified: True
```

Error handling. A subject mismatch raises `RuntimeError`. A missing essential claim also raises `RuntimeError`. A client should abort the login in either case.

Security considerations. Do not log the full claims request together with user identifiers. Do not store claims longer than needed. Do not use an unverified email as an account linking key. See [[32-Account-Linking-Vulnerabilities]].

Limitations. The script does not send the HTTP request. It does not validate a signed UserInfo JWT. It does not check consent state. Code status: NOT_TESTED in this note.

Testing. Change the synthetic subject to a different value and confirm the error. Remove an essential claim and confirm the second error.

## Common mistakes and misconceptions

Mistake one. Assuming every scope returns every listed claim. The provider decides what to release.

Mistake two. Skipping the subject match. This is a common integration bug and a real security gap.

Mistake three. Using claims from the ID token as the only source of profile data. ID tokens are intentionally small. UserInfo is the richer source.

Mistake four. Treating `email_verified` as a universal proof of control. The flag reflects the provider's process.

Mistake five. Requesting all scopes by default. This violates data minimisation and increases consent friction.

Mistake six. Forgetting that UserInfo requires an access token. An ID token is not accepted there.

## Advanced considerations

### Claim stability and uniqueness

The subject identifier is stable within an issuer. It is never reassigned. Two subjects at different issuers may have the same string. A client must key subjects by the pair of issuer and subject.

Pairwise subject identifiers help privacy. The provider computes a different subject for each sector. A sector is identified by a sector identifier URL. Cross-client correlation then becomes difficult. Public subjects are the same across clients and are easier to correlate.

### Aggregated and distributed claims

Aggregated claims arrive as a signed JWT from a separate claims provider. The RP must validate that JWT. It must not assume the OP's signature covers the inner claims.

Distributed claims contain a claim_names map and a claim_sources map. The client retrieves values from the listed endpoint using the supplied access token. This adds a new trust boundary. The provider endpoint must be checked against policy before a request is sent.

### Localisation

Claims may have language and script variants. Discovery advertises `claims_locales_supported`. A client can request values in a preferred language. Applications should not assume that a name is in Latin characters.

### Large-scale operation

High-volume clients cache UserInfo results for a short period. They key the cache by issuer, subject, and access token hash. They never cache sensitive claims on shared storage without encryption.

Providers may sign UserInfo responses. The signing key may differ from the ID token key. Discovery separates the algorithm lists. Key rotation must be handled for both sets.

Audit logs should record which claims were requested and whether consent was granted. They should not record claim values. This preserves privacy while supporting incident review.

## Claim verification and trust levels

Not all claims carry the same assurance. A relying party should place them into three groups.

Group one contains protocol-controlled values. Issuer, subject, audience, expiry, issued at, nonce, and authentication time fall here. These values are validated directly by the client. They are the strongest data in the response.

Group two contains provider-asserted profile values. Name, email, locale, and picture fall here. The provider asserts them. The client did not verify them independently. Their quality depends on the provider's enrolment process.

Group three contains user-supplied values. A nickname typed during registration is an example. The provider may repeat it without verification. A client should not use group three values for security decisions.

The verified flags bridge groups two and three. `email_verified` and `phone_number_verified` say that the provider performed some verification. The flags do not describe how. A high-assurance application should check the provider's documented process or request an appropriate authentication context class.

This grouping helps with access decisions. A display name may come from group two. An account recovery address should require a verified flag. A privileged role assignment should never come from a claim alone. Authorisation policy belongs in the application's own systems. See `Authorization/01-Authentication-vs-Authorization.md`.

## Final note on consent

Consent is not a formality. It is the user's authorisation for the provider to release personal data. A client that requests more than it needs trains users to click through. A client that explains why it needs each claim gets better decisions. Keep the claim list short and the explanation plain. Re-consent when the purpose changes.

## Summary

Claims are asserted facts about a user. OpenID Connect defines standard names and scopes. The `claims` parameter requests individual claims. UserInfo returns claims in exchange for an access token. The client must match the UserInfo subject to the ID token subject. Claims are assertions, so minimisation and careful trust decisions matter.

The next note explains the authentication request and response in full.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. October 2012. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [Authentication Method Reference Values, RFC 8176](https://www.rfc-editor.org/rfc/rfc8176) — IETF. June 2017. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
