---
title: UserInfo Retrieval
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - userinfo
  - claims
  - api
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc6750
  - https://openid.net/specs/openid-connect-discovery-1_0.html
---

# UserInfo Retrieval

> [!info]+ Key idea
>
> The UserInfo endpoint returns profile claims in exchange for a valid access token. It is an API call, not an authentication step. The relying party must validate the ID token first, then use the access token over TLS and confirm that the returned subject matches the authenticated user.

## Introduction

An ID token carries a small set of claims about the authentication event. Applications often need more information, such as a display name, email address, or locale. OpenID Connect defines a UserInfo endpoint for this purpose. The client sends an access token and receives a JSON object with claims about the user.

The endpoint is a protected resource. It uses the access token obtained in the same authorization code flow, not the ID token. It must be called over TLS. The response is not proof of a fresh login; it is a set of attributes that supplement an authentication decision already made.

This note explains the request and response, the checks that must surround the call, and implementations in Python and Node.js. [[04-Claims-and-UserInfo]] introduces the claim model, and [[10-UserInfo-Endpoint]] describes the endpoint in the architecture category.

## When to Call UserInfo

Call UserInfo after the ID token has been validated and before the local session is created, if the application needs the attributes. A typical sequence is: exchange the code, validate the ID token, call UserInfo with the access token, compare subjects, create the session with the needed attributes.

If the ID token already contains every attribute the application needs, no UserInfo call is required. Fetching extra data increases exposure and creates more work for privacy management. Request only scopes that correspond to attributes you will use.

A UserInfo call must not be used to decide whether a user authenticated. An access token can be obtained for a client without a user present in some grant types, and the endpoint does not report authentication time. Authentication decisions come from the validated ID token.

## The Request

### Endpoint and Method

The address comes from `userinfo_endpoint` in discovery. A client should use the address from the verified metadata document rather than constructing its own path. If the provider does not advertise the endpoint, UserInfo is unavailable.

OpenID Connect Core 1.0 allows GET and POST. GET with the token in the Authorization header is the usual form. The header follows the bearer token scheme defined in RFC 6750:

```http
GET /realms/synthetic/protocol/openid-connect/userinfo HTTP/1.1
Host: localhost:8080
Authorization: Bearer <access-token>
Accept: application/json
```

The token value is shown as a placeholder. Real tokens must never be written into notes, logs, or URLs. Do not put the access token in a query parameter; URLs are recorded in browser history and server logs.

### Scopes and Claims

The claims returned depend on the scopes granted during authorization. The `openid` scope is required for an OIDC login and typically returns the subject. Adding `profile` and `email` requests additional attributes, subject to provider policy and user consent.

A provider may return a subset of requested claims. The application must handle missing attributes gracefully. A missing email should not break a login unless the application genuinely requires it, in which case the flow should fail clearly and ask the user to fix the account at the provider.

## The Response

A successful JSON response is a set of claims. The subject claim `sub` is required and must match the subject in the ID token. Other common claims include `name`, `preferred_username`, `email`, `email_verified`, `locale`, and `picture`.

```json
{
  "sub": "alice-test",
  "preferred_username": "alice-test",
  "email": "alice-test@example.invalid",
  "email_verified": true
}
```

The values above are synthetic. An application should treat them as attributes, not identifiers. The account key remains the issuer and subject pair from the validated ID token.

Some providers support a signed or encrypted UserInfo response, returned as a JWT. If the provider advertises that capability and your profile requires it, use a maintained library to verify the JWT with the provider's public key and check the issuer, audience, and subject. A plain JSON response is normal for most deployments.

## Subject Matching

The subject returned by UserInfo must equal the subject from the validated ID token. A mismatch means the access token belongs to a different user, or the provider is misconfigured. Reject the login and do not copy the attributes into the session.

This check is important in account linking and single sign-on environments. It prevents a scenario where an attacker obtains an access token for one account and an ID token for another, then uses the UserInfo response to attach attributes of one person to the session of another. [[32-Account-Linking-Vulnerabilities]] explains related risks.

Matching uses exact string comparison. Do not normalise or case-fold the subject. If the provider uses pairwise subjects, the value is specific to this client, which makes the comparison straightforward.

## Flow Diagram

The diagram below shows where UserInfo fits in the login sequence.

```mermaid
flowchart TD
  A["Code exchange returns tokens"] --> B["Validate ID token"]
  B --> C["Call UserInfo with access token"]
  C --> D["Check response subject"]
  D --> E["Store needed attributes"]
  E --> F["Create local session"]
  D --> X["Mismatch means reject login"]
  B --> X
```

The UserInfo call happens after token validation and before session creation. A failure at any point stops the login. Attributes are copied into the session only after the subject matches.

## Practical Code

### Python: Retrieving UserInfo

Purpose: call UserInfo with an access token and check the subject. Prerequisites: Python 3.9 or later and a validated ID token from the local provider. Dependencies: `requests`. Installation: `python -m pip install requests`. The endpoint and expected subject come from environment variables; the access token comes from a variable supplied at runtime.

```python
import os
import requests

USERINFO_URL = os.environ["OIDC_USERINFO_ENDPOINT"]
ACCESS_TOKEN = os.environ["OIDC_ACCESS_TOKEN"]
EXPECTED_SUB = os.environ["OIDC_EXPECTED_SUB"]

response = requests.get(
    USERINFO_URL,
    headers={
        "Authorization": "Bearer " + ACCESS_TOKEN,
        "Accept": "application/json",
    },
    timeout=10,
)
if response.status_code != 200:
    raise ValueError("UserInfo failed with status " + str(response.status_code))
content_type = response.headers.get("Content-Type", "")
if "application/json" not in content_type:
    raise ValueError("Unexpected content type")
claims = response.json()
if claims.get("sub") != EXPECTED_SUB:
    raise ValueError("Subject mismatch")
profile = {
    "name": claims.get("name"),
    "email": claims.get("email"),
    "email_verified": claims.get("email_verified", False),
}
print(profile["name"], profile["email"], profile["email_verified"])
```

The Authorization header carries the access token. The response must be JSON with a matching subject. Expected output format is the synthetic name, email, and verification flag on one line. Error handling: a 401 means the token is invalid or expired; a 403 means insufficient scope; a malformed body raises a JSON error. Security considerations: use TLS outside the lab, do not log the token, and do not store attributes that the application does not need. Limitations: the snippet does not handle signed UserInfo responses.

Testing: call it with a token from `alice-test` and confirm the synthetic attributes. Then set `OIDC_EXPECTED_SUB` to `bob-test` and confirm the subject mismatch error.

### Node.js: Retrieving UserInfo

Purpose: perform the same retrieval in a Node.js application. Prerequisites: Node.js 18 or later.

```javascript
const endpoint = process.env.OIDC_USERINFO_ENDPOINT;
const token = process.env.OIDC_ACCESS_TOKEN;
const expectedSub = process.env.OIDC_EXPECTED_SUB;

const response = await fetch(endpoint, {
  headers: {
    Authorization: `Bearer ${token}`,
    Accept: "application/json",
  },
});
if (!response.ok) {
  throw new Error("UserInfo failed with status " + response.status);
}
const claims = await response.json();
if (claims.sub !== expectedSub) {
  throw new Error("Subject mismatch");
}
console.log(claims.name, claims.email);
```

Expected output is the synthetic name and email. A thrown error indicates failure. Security considerations: Node.js fetch follows redirects by default; consider disabling them so that the token is not sent to another host. Testing mirrors the Python case.

## Error Handling

UserInfo errors should stop the login if the attributes are required, or be skipped if they are optional. A 401 means the access token is missing, expired, or invalid. A 403 means the token lacks the required scope. A 429 means the provider is rate limiting; use backoff rather than a tight retry loop.

A response with a missing subject must be rejected. A response with a content type other than JSON should be rejected unless the deployment explicitly supports signed UserInfo. A network timeout should be logged and treated according to policy.

Never retry UserInfo with the ID token. The endpoint expects an access token, and an ID token is not valid there. [[03-ID-Token-vs-Access-Token]] explains the difference.

## Privacy and Data Handling

UserInfo responses can contain personal data. Store only attributes the application needs for its function. Do not place the full response in logs, analytics, or error reports. Set a retention policy for profile attributes and remove them when the account is deleted.

In a lab, use reserved synthetic domains such as `.invalid` for email addresses. Never paste a real person's details into a note or a test fixture. If a provider returns unexpected attributes, log the claim names rather than the values.

Signed UserInfo can help a client detect modification, but it does not solve privacy. The same minimization rules apply.

## Claim Reference

The UserInfo response may contain standard claims defined by OpenID Connect Core 1.0. Knowing which ones are useful helps keep scope requests narrow.

`sub` is required and identifies the user. `name` is a display name. `given_name` and `family_name` hold parts of the name. `preferred_username` is a short name chosen by the user. `email` is an address, and `email_verified` says whether the provider verified it. `locale` gives a language preference. `picture` gives a URL to an image. `phone_number` and `phone_number_verified` follow the same pattern. `address` is a structured object. `updated_at` gives the last time the profile changed.

A claim being available does not mean the provider will return it. The provider applies its own policy and the scopes granted by the user. A client must treat every optional claim as optional in code.

Do not use `email` as an account key. The verified flag strengthens the claim but does not make it stable. Accounts can change addresses, and addresses can be reassigned over time. Use the issuer and subject pair.

## Signed UserInfo Responses

OpenID Connect allows a provider to return UserInfo as a JWT when the client registration requests it. The response content type is then `application/jwt`. The claims are inside the JWT payload, which is signed with a provider key.

To process a signed response, verify the JWT with a maintained library and the provider's JWK Set. Check the issuer, the audience, and the subject against the validated ID token values. Do not skip the subject comparison just because the response is signed. A signed response from a different issuer, or one intended for another client, must be rejected.

The benefit of a signed response is integrity independent of TLS. The costs are extra verification code and a larger response. Use it when a deployment profile requires it. Most applications use the plain JSON form and rely on TLS.

## Caching Profile Data

A UserInfo call is a network round trip on every login. Applications often cache the returned attributes in the local session or profile store. That is acceptable when the data is not security critical and when the cache has a bounded lifetime.

Cache by the issuer and subject pair. Do not cache by email. Set a lifetime consistent with how often the provider data changes, and refresh on login when the application needs current values. Include a version or timestamp so that a stale entry can be detected.

Avoid caching the access token alongside the profile. The token may expire earlier than the profile cache, and storing it increases the impact of a session store disclosure. If the application needs to call other APIs, handle token lifecycle separately with refresh token rules from RFC 9700.

## Lab Procedure

Purpose: observe a real UserInfo response with synthetic identities. Prerequisites: a local provider, a registered client with the `profile` and `email` scopes, and the Python code above. Use the synthetic user `alice-test`.

Procedure. Complete the authorization code flow and capture the access token and validated ID token. Call UserInfo with the access token and record the returned claims. Confirm that the subject equals the ID token subject. Change the expected subject to `bob-test` and confirm rejection.

Next, call the endpoint without an Authorization header and record the status code. Then call it with the ID token instead of the access token and record the result. Both should fail, which demonstrates that the endpoint requires an access token.

Expected output format is the synthetic profile on success and an error message for each failure case. Error handling: a connection error means the provider is not running. Security considerations: use reserved synthetic addresses and delete token variables after the lab. Limitations: the lab provider may not support signed UserInfo; check its metadata before testing that path.

## Testing Checklist

A UserInfo test suite should cover six cases. A valid access token returns the expected profile. A response with a different subject is rejected. A missing access token returns an error. An expired access token returns an error. A request with the ID token fails. A malformed response is rejected.

Assert the subject comparison in every successful case. If the application stores attributes, add a test that confirms only the allowed fields are copied into the session.

## Operational Considerations

Set a short timeout on the UserInfo call. A provider that is slow should not hold the login open until the web server times out. Decide whether the login may proceed when UserInfo is unavailable; if the attributes are required, fail closed, otherwise skip the call and continue.

Monitor failure codes. A rise in 401 responses often means an access token lifetime problem or a client configuration change. A rise in 403 responses often means the requested scopes were not granted. A rise in 429 responses means the client is calling more often than the provider allows.

Keep the UserInfo address from discovery. A provider may move the endpoint, and a hardcoded path will silently break. Verify at start-up that the metadata contains the endpoint if your application needs it.

## Relationship to Profile Updates

UserInfo is read-only. An application that needs to change a user's profile must use whatever provisioning or management API the provider offers, subject to authorisation and policy. Do not attempt to send updates to the UserInfo endpoint.

Profile attributes in the local application should be treated as a copy. They may become stale when the user changes data at the provider. A periodic refresh or a refresh at login keeps them reasonably current. For a security-critical attribute such as a verified email used in account linking, require a fresh check at the moment of use rather than relying on a cached copy.

When a user is deprovisioned, remove cached profile attributes as part of the leaver process. The IAM Fundamentals note `IAM-Fundamentals/21-Suspension-and-Deprovisioning.md` covers the lifecycle. Keeping profile data after access is removed creates privacy and compliance problems.

## Anti-patterns in Review

A reviewer should reject code that sends the ID token to UserInfo, that skips the subject comparison, or that stores the whole response in a log. Another anti-pattern is a fallback that uses an email claim from the ID token when UserInfo fails; that bypasses the attribute source without telling anyone.

A third anti-pattern is following redirects with the Authorization header intact. A provider that redirects a UserInfo request to another host would cause the token to be delivered there. Disable redirects or restrict them to the same origin.

## Common Mistakes

The first mistake is sending the ID token to UserInfo. The second is calling UserInfo before validating the ID token. The third is skipping the subject match. The fourth is putting the access token in a URL.

The fifth mistake is treating UserInfo as proof of authentication. The sixth is requesting broad scopes without a use for the data. The seventh is logging the full response. Each mistake either weakens the login decision or expands the privacy impact of a leak.

### Attribute Mapping and Validation

A relying party rarely stores provider claim names directly. It maps them to local fields with explicit rules. A mapping table states, for each local field, which claim supplies it, whether the claim is required, and what validation applies. A required field with no value should fail the login or be routed to a profile completion step, depending on policy.

Validation goes beyond presence. A display name should be checked for length and control characters before it is stored or rendered. A locale should be checked against the set the application supports. An email address should be parsed by a standard library rather than a hand-written regular expression. A picture URL should be treated as untrusted input, because it is a value supplied by the provider and displayed by the application. Never execute it or fetch it with application privileges.

The verified flag deserves special handling. Store the boolean alongside the address and the time at which it was observed. If the address changes and the new value is not verified, mark the stored address unverified and require confirmation before it is used for recovery or linking. This prevents a provider-side change from silently weakening an account's recovery path.

### Consent and Scope Changes

Scopes represent a grant from the user. A user may approve `profile` and `email` at first login and later withdraw them at the provider. A subsequent login may then return fewer claims. The application must handle that without failing in a way that traps the user.

A robust design separates login from profile enrichment. The login decision depends only on the validated ID token. UserInfo attributes are optional decoration unless a specific feature requires them. If a required attribute is missing, show a clear message explaining which permission is needed and provide a link back to the provider. Do not treat a missing optional claim as an authentication failure.

When scopes change, review the local copies of attributes. A user who withdraws consent may still have cached profile data in the application. Apply the retention policy and remove data that is no longer authorised. This is a privacy control, not an authentication control, but it is part of responsible identity engineering.

### Signed Response Processing

A provider that supports signed UserInfo returns `application/jwt`. The processing path differs from plain JSON. Verify the JWT with the provider's JWK Set, pin the algorithm, and check issuer, audience, expiration, and subject. The subject comparison remains mandatory even though the response is signed. A signed response from the wrong issuer, or one intended for another client, must be rejected.

Some deployments encrypt the UserInfo response as well. Decrypt first with the client's configured key, then verify the inner signature. Use maintained libraries for both steps. A hand-written JWE decryption routine is easy to get wrong and is not appropriate in a login path.

If the provider advertises signed UserInfo but the client does not support it, fail explicitly at start-up. A client that silently accepts a JWT as plain JSON will store a token shaped string as a profile value and produce confusing downstream failures.

### Error Taxonomy

A clear error taxonomy helps operators distinguish configuration faults from attacks. A 400 response usually means the request was malformed. A 401 means the access token is absent, expired, or invalid. A 403 means the token lacks a required scope. A 404 means the endpoint address is wrong. A 429 means rate limiting. A 5xx response means the provider is unhealthy.

Each category has a different response. For 401, start a new login rather than retrying with the same token. For 403, check requested scopes and consent. For 429, apply exponential backoff. For 5xx, fail closed if attributes are required and show a temporary error. Do not retry a 401 with the ID token, because the endpoint expects an access token.

Log the status code and a flow identifier, never the token or the full response body. A burst of 401 responses across many users points to a token lifetime or clock problem. A burst of 403 responses points to a scope configuration change.

### Multi-Tenant and Lab Considerations

In a multi-tenant application, each tenant has its own UserInfo address from its own discovery document. Select the tenant from trusted request context before the call. Do not choose the address from a token claim. Keep responses separate in caches, keyed by issuer and subject.

For the lab, use `alice-test@example.invalid` and `bob-test@example.invalid` only. Record the scopes you requested and the claim names the provider returned. Do not paste real personal data into fixtures. When you write the lab report, list claim names rather than values where the values are not synthetic.

### Review Checklist

A reviewer should confirm seven properties. The access token, not the ID token, is sent. The endpoint comes from verified discovery. The request uses TLS outside the lab. The token is in the Authorization header, not a URL. The response subject matches the validated ID token subject. Only needed attributes are stored. Logs contain no tokens or personal data.

Then run the negative tests: wrong token type, missing token, expired token, mismatched subject, and malformed response. Each must fail with the expected reason. A suite that only tests the happy path gives no evidence that the subject check works.

## Summary

UserInfo returns profile claims in exchange for an access token, using the address from discovery and the bearer scheme over TLS. Call it after ID token validation, check that the response subject matches, and store only needed attributes. It is an attribute source, not an authentication step. Handle status codes explicitly and keep personal data out of logs.

## References

- [OpenID Connect Core 1.0, Section 5.3](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [requests documentation](https://requests.readthedocs.io/) — Requests contributors. Accessed 2026-11-27.
