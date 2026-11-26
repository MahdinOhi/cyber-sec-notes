---
title: UserInfo and Discovery
aliases:
  - OIDC Discovery
  - UserInfo Endpoint
tags:
  - web-security
  - authentication
  - openid-connect
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# UserInfo and Discovery

> [!info]+ Key idea
>
> OpenID Connect Discovery publishes the provider's endpoints and capabilities at a well-known URL, and the UserInfo endpoint returns profile claims for an authenticated user. Together they let a client configure itself and fetch identity data without hard-coded addresses.

## 1. Fundamentals

### 1.1 Why discovery exists

Before discovery, every client had to be configured with the exact URLs of the authorization, token, and UserInfo endpoints. Different providers used different paths. Changing an endpoint meant updating every client. Discovery solves this by defining a standard document that a client can fetch at a predictable location.

OIDC Discovery 1.0 defines the well-known path `/.well-known/openid-configuration`. RFC 8414 defines a closely related document for plain OAuth 2.0 at `/.well-known/oauth-authorization-server`. The two documents have similar fields.

### 1.2 What UserInfo does

The ID token contains a limited set of claims. Some claims, such as a full name or email address, may be large or privacy sensitive. OIDC defines a UserInfo endpoint that returns these claims when the client presents a valid access token. The endpoint is an HTTP API, usually returning JSON.

### 1.3 Simple example

A client fetches `http://auth.localhost/.well-known/openid-configuration` and learns that the token endpoint is `/token`, the UserInfo endpoint is `/userinfo`, and the JWKS URI is `/jwks`. After a user logs in, the client calls `/userinfo` with the access token and receives the user's name and email.

### 1.4 Terminology

- Well-known URI: a standardized path where a service publishes metadata.
- Metadata document: the JSON object returned by the discovery endpoint.
- Provider configuration: another name for the metadata document.
- Bearer token: the access token sent in the `Authorization` header to UserInfo.
- Claim: a name and value pair returned by UserInfo.

## 2. Architecture and Technical Internals

### 2.1 Discovery document fields

A typical discovery document contains the following fields.

```json
{
  "issuer": "http://auth.localhost",
  "authorization_endpoint": "http://auth.localhost/authorize",
  "token_endpoint": "http://auth.localhost/token",
  "userinfo_endpoint": "http://auth.localhost/userinfo",
  "jwks_uri": "http://auth.localhost/jwks",
  "response_types_supported": ["code"],
  "subject_types_supported": ["public", "pairwise"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "scopes_supported": ["openid", "profile", "email"],
  "claims_supported": ["sub", "iss", "aud", "exp", "iat", "name", "email"]
}
```

All values shown are illustrative. Important fields:

- `issuer` must exactly match the `iss` claim in ID tokens. This is the anchor for issuer validation.
- `jwks_uri` points to the public keys used to verify signatures.
- `scopes_supported` and `claims_supported` tell the client what it may request.
- `id_token_signing_alg_values_supported` lets the client confirm the expected algorithm.

### 2.2 Fetching discovery safely

The client fetches the document over HTTPS in production. For a local lab, `http://127.0.0.1` or a localhost name is acceptable. The client must validate that the `issuer` field in the document matches the URL it expects. If a client fetches from an attacker-controlled path and trusts the document, the attacker can point endpoints to their own server. This is a form of configuration injection.

```mermaid
flowchart LR
  C["Client Knows Provider Issuer URL"] --> W["Fetch Well Known Configuration"]
  W --> V["Validate issuer Field Matches Expected"]
  V --> E["Read Endpoints and JWKS URI"]
  E --> A["Use Endpoints in Flows"]
  E --> J["Fetch JWKS for Signature Verification"]
```

The validation step is essential. Without it, discovery becomes a way for an attacker to redirect the client's entire authentication flow.

### 2.3 UserInfo request

The client calls UserInfo with the access token in the bearer header, as defined by RFC 6750.

```http
GET /userinfo HTTP/1.1
Host: auth.localhost
Authorization: Bearer EXAMPLE-ACCESS-TOKEN
Accept: application/json
```

### 2.4 UserInfo response

```json
{
  "sub": "user-123",
  "name": "Ana Example",
  "email": "ana@example.local",
  "email_verified": true
}
```

The response must contain the `sub` claim. The client should verify that the returned `sub` matches the `sub` in the ID token. If they differ, something is wrong, and the client should reject the response. This binds the profile data to the same authenticated user.

### 2.5 UserInfo errors

If the access token is missing or invalid, the endpoint returns an error. RFC 6750 defines the `WWW-Authenticate` response header with an error code such as `invalid_token` and a 401 status. A client must handle this by refreshing the token or restarting the flow.

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="Token expired"
Content-Type: application/json

{"error": "invalid_token"}
```

## 3. Security Analysis

### 3.1 Discovery poisoning

If the client fetches discovery from an untrusted URL or does not validate the issuer field, an attacker can supply fake endpoints. The client then sends authorization requests and codes to the attacker. Mitigation: configure the expected issuer out of band, use HTTPS, and require exact issuer match.

### 3.2 UserInfo token theft

The access token sent to UserInfo is a bearer credential. If UserInfo is not HTTPS protected, the token can be observed. Mitigation: require TLS, keep tokens out of URLs, and do not log the Authorization header.

### 3.3 Subject mismatch

An attacker could return profile data for a different subject. If the client trusts it, profile data may be attached to the wrong account. Mitigation: compare the UserInfo `sub` with the ID token `sub`.

### 3.4 Over-sharing of claims

A provider may return more claims than the client needs. This increases privacy risk if the client stores or logs them. Mitigation: request only needed scopes and discard unused claims.

### 3.5 Detection

Log discovery fetch failures, issuer mismatches, UserInfo 401 responses, and subject mismatches. Alert on any change in the issuer or endpoint values returned by discovery, which may indicate a compromised configuration.

## 4. Practical Implementation

### 4.1 Fetching and validating discovery in Python

The following function uses the `requests` library.

```python
import requests

def load_discovery(issuer_url, http_client=requests):
    doc = http_client.get(
        issuer_url.rstrip("/") + "/.well-known/openid-configuration",
        timeout=10,
    ).json()
    if doc.get("issuer") != issuer_url.rstrip("/"):
        raise ValueError("Discovery issuer mismatch")
    return doc
```

Explanation: the function builds the well-known URL from the configured issuer, fetches it with a timeout, and checks that the returned `issuer` matches the configured value. Expected output is the metadata dictionary. A common error is to accept the document without checking `issuer`, which permits discovery poisoning.

### 4.2 Calling UserInfo

```python
def fetch_userinfo(userinfo_url, access_token):
    response = requests.get(
        userinfo_url,
        headers={"Authorization": "Bearer " + access_token},
        timeout=10,
    )
    response.raise_for_status()
    return response.json()
```

Explanation: the function sends the access token in the bearer header and parses the JSON response. It uses a timeout and raises on HTTP errors. Expected output is a claims dictionary. A common error is to place the token in the query string, where it would be logged.

### 4.3 Vulnerable and corrected subject checks

Here is a vulnerable pattern.

```python
# Vulnerable: trusts UserInfo claims without comparing to the ID token.
def vulnerable_profile(userinfo_claims):
    return userinfo_claims["sub"]
```

Here is the corrected pattern.

```python
# Corrected: binds UserInfo to the authenticated subject.
def safe_profile(userinfo_claims, id_token_claims):
    if userinfo_claims.get("sub") != id_token_claims.get("sub"):
        raise ValueError("Subject mismatch")
    return userinfo_claims["sub"]
```

The vulnerable version accepts profile data for any subject. The corrected version requires the same subject as the validated ID token.

### 4.4 Lab verification checklist

1. Confirm discovery returns a document with an `issuer` field.
2. Confirm a mismatched issuer is rejected.
3. Confirm UserInfo returns 401 without a valid token.
4. Confirm the UserInfo subject matches the ID token subject.
5. Confirm only requested scopes produce the corresponding claims.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Caching discovery

Fetching discovery on every login adds latency and a network dependency. Clients cache the document but must refresh it periodically and on failure. They must also handle key rotation, which often accompanies endpoint changes. A stale cache can cause validation failures, so clients should refetch when an unknown key ID appears.

### 5.2 Multiple tenants

A multi-tenant application may serve users from several issuers. Each tenant has its own discovery document. The client must select the issuer before fetching discovery, typically from the user's email domain or an explicit tenant choice. It must never trust a user-supplied discovery URL directly.

### 5.3 Standards interplay

RFC 8414 provides OAuth metadata for providers that do not implement OIDC. OIDC Discovery adds identity-specific fields. RFC 7628 provides guidance on user experience for third-party sign-in, including how to present provider choices. These standards work together in a full identity deployment.

### 5.4 Research direction

Current work focuses on making client configuration more automatic and more secure. Dynamic client registration in RFC 7591 lets clients register at runtime, but it must be combined with issuer validation and operator approval. OpenID Federation work explores trust chains between providers and relying parties.

## 6. Worked Examples and Deeper Analysis

### 6.1 Historical context

Before OpenID Connect, each identity provider exposed a proprietary set of endpoints. A client that wanted to support several providers needed separate integration code for each. Discovery was introduced to make the endpoint layout predictable. The idea is borrowed from simpler web conventions such as `robots.txt` and later `/.well-known` registrations defined by RFC 5785. OIDC Discovery 1.0 uses this convention and fixes the path at `/.well-known/openid-configuration`. RFC 8414 later provided an almost identical mechanism for providers that offer plain OAuth 2.0 without identity features.

The UserInfo endpoint also has a history. Early identity systems put every attribute into the ID token. That created large tokens and forced providers to expose sensitive data to every client. OIDC separated the two: the ID token carries a small set of identity assertions, and UserInfo is called only when the client needs more detail. This separation is a privacy improvement and a size improvement.

### 6.2 Metadata fields in detail

The discovery document contains many fields beyond those shown earlier. A client should understand the most important ones.

| Field | Purpose | Security relevance |
|---|---|---|
| `issuer` | Canonical provider identifier | Must match `iss` in ID tokens exactly |
| `authorization_endpoint` | Where users are sent to log in | Should use HTTPS |
| `token_endpoint` | Where codes are exchanged | Must use HTTPS and client authentication |
| `userinfo_endpoint` | Where profile claims are fetched | Receives a bearer token |
| `jwks_uri` | Where signing keys are published | Must be trusted to avoid forged tokens |
| `end_session_endpoint` | Optional logout endpoint | Used with session management specs |
| `response_types_supported` | Which flows the provider allows | Helps detect providers that still allow implicit |
| `grant_types_supported` | Which grants are available | Helps detect password grant support |
| `scopes_supported` | Valid scope values | Prevents requests for unknown scopes |
| `claims_supported` | Available claim names | Tells client what UserInfo may return |
| `token_endpoint_auth_methods_supported` | Client authentication options | Guides confidential client setup |
| `request_uri_parameter_supported` | Support for pushed authorization requests | Relevant to advanced deployments |

A client must treat every field as untrusted until the issuer is validated. A document served over plain HTTP on a non-local host must be rejected.

### 6.3 A complete local discovery walkthrough

The following commands show how a client inspects discovery against a local provider. They are templates for a lab on `127.0.0.1`, not captured output.

```bash
curl -s http://127.0.0.1:9000/.well-known/openid-configuration
```

Purpose: the command fetches the discovery document. The expected output is a JSON object like the one in Section 2.1. A common error is to append the well-known path to a URL that already ends in a slash, producing a double slash that some servers treat differently.

```bash
curl -s -H "Authorization: Bearer EXAMPLE-ACCESS-TOKEN" \
  http://127.0.0.1:9000/userinfo
```

Purpose: the command calls UserInfo with a bearer token. The expected output is a JSON claims object. Without a valid token the response is 401. A common error is to send the token as a query parameter, which would place the credential in logs.

### 6.4 Case study: discovery poisoning

Consider a client that fetches discovery from a URL supplied by the user, perhaps as part of a "Connect your identity provider" feature. An attacker supplies `http://attacker.localhost`. The attacker serves a discovery document whose issuer field is set to the expected value and whose endpoints point to the attacker's server. The client then sends authorization requests to the attacker, who collects credentials. The defense is to allow only issuers from a configured list and to fetch discovery only from those exact issuer URLs. The issuer field check alone is not enough if the client never had a trusted starting point.

### 6.5 Case study: subject mismatch

A client validates an ID token for subject `user-123`. It then calls UserInfo and receives a response with subject `user-999`. If the client stores the email from that response against `user-123`, it has mixed two identities. This can happen because of a provider bug, a proxy that rewrites responses, or an active attack. The defense is the exact subject comparison shown in Section 4.3, applied on every UserInfo call.

### 6.6 Combining discovery with key rotation

Discovery and JWKS interact closely. When a provider rotates signing keys, it often does not change the discovery document because the `jwks_uri` stays the same. The new key simply appears at that URI. A client refresh policy should therefore refetch JWKS on an unknown key ID but may keep the discovery document longer. If the provider changes endpoint URLs, the discovery cache must also expire. A practical policy caches discovery for hours and JWKS for minutes, with forced refresh on validation failure.

### 6.7 Operational checklist for a deployment

1. Pin the expected issuer in configuration and never accept a user-supplied discovery URL.
2. Fetch discovery over HTTPS and validate the issuer field with exact string equality.
3. Derive all other endpoints from the validated document.
4. Refuse documents that advertise only deprecated response types for a new client.
5. Cache discovery with a bounded lifetime and refresh on failure.
6. Call UserInfo with the access token in the Authorization header only.
7. Compare the UserInfo subject with the validated ID token subject every time.
8. Log issuer, endpoint, and subject values without logging tokens.

### 6.8 Claim sources and response details

OpenID Connect allows a provider to return claims in the ID token, through UserInfo, or through both. The discovery field `claims_supported` lists what the provider can return, but it does not say where each claim will appear. A client must be prepared to fetch UserInfo even when the ID token already contains a name, and it should treat the two sources consistently.

The UserInfo response may be a plain JSON object or a signed JWT. When it is a JWT, the client verifies it with the same JWKS used for ID tokens. This matters because a plain JSON response has no integrity protection beyond TLS. A signed UserInfo response gives stronger assurance that the claims came from the provider. A client selects the response format through the `userinfo_signing_alg_values_supported` metadata or an Accept header.

The `sub` claim is always required in UserInfo. Other claims are optional and depend on the scopes granted. A client should never assume that an email is present just because it requested the `email` scope. The provider may omit it for privacy reasons or because the user has no verified email. Code that dereferences a missing claim should handle the absence gracefully.

### 6.8.1 Verified attributes

Some claims carry a verification flag, such as `email_verified`. This indicates that the provider took steps to confirm control of the email address. Its meaning depends on the provider's verification process. A relying party should not treat it as absolute proof. For high-value accounts, perform independent verification, such as sending a confirmation message to the address.

### 6.9 Interaction with token lifetime and refresh

UserInfo requires a valid access token. When that token expires, the client must refresh it or start a new flow. A client that caches profile data can reduce UserInfo calls, but the cache must have a bounded lifetime tied to the token expiry. Stale profile data can cause a user interface to show an old name after the user changes it. Security-sensitive attributes, such as an administrator role, should never be cached from UserInfo; the authorization service should evaluate them fresh.

Refresh tokens that carry the `offline_access` scope can keep UserInfo available for a long time. This is useful for background synchronization but increases risk. Store refresh tokens in a protected server-side store and rotate them as described in [[Token-Revocation-and-Rotation]].

### 6.10 Testing discovery and UserInfo safely in a lab

A student can test these concepts with a local provider and a loopback client. The following checklist uses only `127.0.0.1` addresses.

1. Start a local OpenID Provider that serves discovery, JWKS, authorization, token, and UserInfo endpoints.
2. Fetch the discovery document and print the `issuer` and `jwks_uri` values.
3. Change the `issuer` value in a copied document and confirm the client rejects it.
4. Complete an authorization code flow with PKCE and obtain an access token and ID token.
5. Call UserInfo with the access token and confirm the subject matches the ID token.
6. Revoke the access token and confirm UserInfo returns 401.
7. Change the JWKS so it contains a new key and confirm the client refreshes on an unknown key ID.

Record what actually happened during each step. Do not copy output from a tutorial and present it as captured evidence. If a step cannot be completed in the local lab, state clearly that it was not tested.

### 6.11 Common implementation errors

Several mistakes appear repeatedly in real integrations.

- Building the discovery URL from a user-controlled hostname. Fix: use a configured issuer.
- Comparing the issuer with a case-insensitive or partial match. Fix: exact string equality.
- Sending the access token to UserInfo in the query string. Fix: use the Authorization header.
- Trusting UserInfo claims without checking the subject. Fix: compare with the ID token subject.
- Ignoring a 401 from UserInfo and showing stale data. Fix: refresh or reauthenticate.
- Fetching discovery on every request. Fix: cache with a bounded lifetime.
- Assuming all referrals to a provider use the same discovery path. Fix: follow the OIDC or OAuth metadata convention explicitly.

Each error has a direct test, so a local test suite can catch them before deployment.

## Summary

Discovery lets a client learn a provider's endpoints from a well-known document, and UserInfo returns profile claims for an authenticated user. Validate the discovery issuer exactly, use HTTPS, send the access token in the bearer header, and check that the UserInfo subject matches the ID token subject. These checks prevent configuration poisoning and identity confusion.

## References

- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation, 8 November 2014. Accessed 2026-11-26.
- [OpenID Connect Core 1.0, Section 5.3](https://openid.net/specs/openid-connect-core-1_0.html#UserInfo) — OpenID Foundation, 8 November 2014. Accessed 2026-11-26.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF, June 2018. Accessed 2026-11-26.
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591) — IETF, July 2015. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
