---
title: Provider Metadata and Discovery
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - provider-metadata
  - discovery
  - well-known
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Discovery 1.0
  - OAuth 2.0 Authorization Server Metadata RFC 8414
---

# Provider Metadata and Discovery

> [!info]+ Key idea
>
> Provider metadata is a signed-by-TLS configuration document published at a well-known path. It tells a relying party the issuer, endpoints, algorithms, and capabilities. The issuer value must match the URL used to fetch it before any field is trusted.

## Purpose of provider metadata

A relying party needs a map before it can send a user to a provider. The map contains endpoint URLs. It contains the location of public keys. It contains the response types and algorithms the provider supports. It also describes optional features such as logout and dynamic registration.

Provider metadata is that map. The OpenID Connect Discovery 1.0 specification defines it. The specification builds on the OAuth 2.0 Authorization Server Metadata registry from RFC 8414.

This note examines the metadata document as an architecture component. It explains each field group, the validation rules, the negotiation of algorithms, and the security model. It does not repeat the registration flow in detail. That lives in [[06-Discovery-and-Dynamic-Registration]].

## Where the document lives

A provider that supports discovery makes a JSON document available at a path formed by appending `/.well-known/openid-configuration` to the issuer URL.

The well-known suffix is registered in the IANA Well-Known URIs registry. The document must be returned with content type `application/json`. A successful response uses status 200. An error uses the applicable HTTP status code.

The path rule has an important detail. If the issuer contains a path component, any terminating slash is removed before the suffix is appended. This enables several issuers on one host.

| Issuer | Configuration URL |
|---|---|
| `https://idp.example.test` | `https://idp.example.test/.well-known/openid-configuration` |
| `https://idp.example.test/tenant-a` | `https://idp.example.test/tenant-a/.well-known/openid-configuration` |
| `https://idp.example.test/tenant-a/` | same as above after slash removal |

The path component does not provide general information about the host. It exists to separate issuers. A client must keep metadata for each issuer separate.

## Field groups

The metadata document contains many fields. They fall into logical groups. Understanding the groups is easier than memorising a flat list.

### Identity fields

The `issuer` field is the anchor. It is a URL with the HTTPS scheme and no query or fragment. It must equal the issuer URL used to fetch the document. It must also equal the `iss` claim in every ID token from that issuer.

A mismatch means the document is not usable. This rule is the main defence against provider impersonation.

### Endpoint fields

These fields give the URLs of the provider's services.

- `authorization_endpoint`. Required. Handles browser requests.
- `token_endpoint`. Required unless the provider uses only the implicit flow. Handles code and refresh exchanges.
- `userinfo_endpoint`. Recommended. Returns profile claims.
- `jwks_uri`. Required. Publishes public keys.
- `registration_endpoint`. Recommended. Accepts dynamic registration.
- `end_session_endpoint`. Required when RP-initiated logout is supported.

Every endpoint URL must use HTTPS. It may contain a port, a path, and query parameters. A client should check the scheme and host against policy before it sends data there.

### Capability fields

These fields describe what the provider can do.

- `response_types_supported`. Required. Lists supported response types.
- `response_modes_supported`. Optional. Defaults to query and fragment for dynamic providers.
- `grant_types_supported`. Optional. Defaults to authorization code and implicit for dynamic providers.
- `scopes_supported`. Recommended. Must include `openid`.
- `subject_types_supported`. Required. Valid values are `public` and `pairwise`.
- `claims_supported`. Recommended. Claim names the provider may supply.
- `claim_types_supported`. Optional. Normal, aggregated, or distributed.
- `acr_values_supported`. Optional. Authentication context classes.

A client uses these fields to decide whether a requested flow will work. A missing capability should be handled before the user is redirected.

### Algorithm fields

These fields describe cryptographic support.

- `id_token_signing_alg_values_supported`. Required. Must include RS256.
- `id_token_encryption_alg_values_supported` and `id_token_encryption_enc_values_supported`. Optional.
- `userinfo_signing_alg_values_supported`. Optional.
- `userinfo_encryption_alg_values_supported` and `userinfo_encryption_enc_values_supported`. Optional.
- `request_object_signing_alg_values_supported`. Optional.
- `token_endpoint_auth_methods_supported`. Optional. Defaults to client secret basic.
- `token_endpoint_auth_signing_alg_values_supported`. Optional.

The value `none` may appear in some lists. For ID tokens it must not be used unless the response type returns no ID token from the authorization endpoint. The default signing algorithm for ID tokens is RS256.

> [!important]+ Advertisement is not a local policy
>
> A provider may advertise algorithms that a client does not accept. The client must keep its own allow list. A local allow list prevents downgrade to a weaker algorithm chosen by the provider or an attacker.

### User experience fields

These fields describe interfaces and languages.

- `display_values_supported`. Lists supported display modes.
- `ui_locales_supported`. Lists BCP 47 language tags for the interface.
- `claims_locales_supported`. Lists language tags for claim values.
- `service_documentation`, `op_policy_uri`, and `op_tos_uri`. Human-readable URLs.

### Feature flags

Boolean flags indicate optional support.

- `claims_parameter_supported`. Defaults to false.
- `request_parameter_supported`. Defaults to false.
- `request_uri_parameter_supported`. Defaults to true.
- `require_request_uri_registration`. Defaults to false.

A client should read these flags rather than assume support. A feature that is not advertised should not be used.

## Metadata architecture diagram

The next diagram shows how metadata feeds the rest of the system. Node IDs are quoted and the diagram uses no semicolons.

```mermaid
flowchart TD
  A["Issuer identifier in client config"] --> B["Fetch well-known configuration"]
  B --> C["Validate issuer value"]
  C --> D["Validate endpoint schemes and host policy"]
  D --> E["Store metadata in cache keyed by issuer"]
  E --> F["Build authorization request"]
  E --> G["Fetch JWKS from jwks_uri"]
  E --> H["Select token endpoint auth method"]
  E --> I["Read logout and registration capabilities"]
  F --> J["Authenticate user"]
  G --> K["Validate ID token signature"]
```

Read the diagram as a dependency chain. Nothing downstream is safe until the issuer check succeeds. The cache is the boundary between discovery and the authentication flow.

## Full flow with metadata in context

The following sequence diagram places metadata discovery in the full OpenID Connect authentication flow.

```mermaid
sequenceDiagram
  participant RP as Relying Party
  participant OP as OpenID Provider
  participant U as End User and Browser

  RP->>OP: GET well-known openid-configuration
  OP->>RP: Metadata JSON
  RP->>RP: Validate issuer and capability fields
  RP->>OP: GET jwks_uri
  OP->>RP: Public key set
  U->>RP: Request login
  RP->>U: Redirect to discovered authorization endpoint
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with code
  RP->>OP: Token request at discovered token endpoint
  OP->>RP: ID token and access token
  RP->>RP: Validate signature with cached keys
  RP->>U: Create session
```

The first two messages happen once per cache period. The remaining messages happen on every login.

## Validation rules in detail

The discovery specification states that if any validation procedure fails, operations requiring the failed information must be aborted. The failed information must not be used.

The most important checks are listed below.

1. The issuer in the document must match the issuer used for the request. This is a code point to code point comparison. Unicode normalisation must not be applied.
2. The issuer must also match the `iss` claim in tokens.
3. All endpoint URLs must use HTTPS.
4. The document must be fetched with TLS and a valid certificate for the issuer host.
5. Required fields for the chosen flow must be present.
6. Algorithms must be in the local allow list.
7. The document size and fetch time must be bounded.

String comparison deserves special mention. The specification requires removal of JSON escaping, then code point comparison. It forbids Unicode normalisation at any point. This precision prevents an attacker from using visually similar strings.

## Security analysis

### Threat: impersonation through metadata

An attacker may publish a document that contains the issuer value of a legitimate provider but the attacker's endpoints and keys. If the client accepts it, the attacker can issue tokens that appear to come from the legitimate provider.

Defence has two parts. The client checks the TLS certificate against the issuer host. The client checks that the returned `issuer` equals the requested issuer. Both checks are mandatory.

### Threat: endpoint substitution

A metadata document may advertise an endpoint on a different host. The client may send tokens or codes there. A client should apply a host allow list when the provider is known in advance. In a fully dynamic federation, the client may not have a prior list. Then TLS and issuer matching carry the trust.

### Threat: algorithm downgrade

A provider or attacker may advertise only a weak algorithm. The client must refuse to use algorithms outside its allow list. RS256 must be supported by providers. Clients should prefer asymmetric algorithms.

### Threat: stale metadata

A cached document may point to an old endpoint. The client needs a bounded cache lifetime and a refresh path. A failed request should trigger a controlled refetch, not a guess.

### Residual risk

Discovery assumes that the issuer host is trustworthy. If the host is compromised, metadata can be changed. TLS limits who can change it. Clients cannot detect a malicious but valid provider. That is a federation governance problem, not a protocol problem.

## Practical example: validated metadata loader with cache

The following Python example fetches, validates, and caches metadata. It uses the standard library. It demonstrates the architecture rules.

Purpose. Load provider metadata safely with a bounded cache.

Prerequisites. Python 3.9 or later. A local provider with discovery enabled.

Dependencies. Standard library only.

Installation. No install step.

```python
import json
import os
import time
import urllib.request

CACHE = {}
TTL_SECONDS = 3600
ALLOWED_ALGS = {"RS256", "ES256"}

def load_metadata(issuer):
    issuer = issuer.rstrip("/")
    entry = CACHE.get(issuer)
    now = time.time()
    if entry and now - entry["fetched"] < TTL_SECONDS:
        return entry["metadata"]

    url = issuer + "/.well-known/openid-configuration"
    with urllib.request.urlopen(url, timeout=10) as response:
        metadata = json.load(response)

    if metadata.get("issuer") != issuer:
        raise RuntimeError("Issuer mismatch. Metadata rejected")

    for endpoint in ("authorization_endpoint", "token_endpoint", "jwks_uri"):
        value = metadata.get(endpoint)
        if value and not value.startswith("https://"):
            raise RuntimeError("Endpoint must use HTTPS: " + endpoint)

    algs = set(metadata.get("id_token_signing_alg_values_supported", []))
    if "RS256" not in algs:
        raise RuntimeError("Provider must support RS256")
    if not algs.intersection(ALLOWED_ALGS):
        raise RuntimeError("No acceptable signing algorithm")

    CACHE[issuer] = {"metadata": metadata, "fetched": now}
    return metadata

if __name__ == "__main__":
    issuer = os.environ.get("OIDC_ISSUER", "https://idp.example.test")
    data = load_metadata(issuer)
    print("issuer:", data["issuer"])
    print("jwks_uri:", data["jwks_uri"])
    print("algorithms:", data["id_token_signing_alg_values_supported"])
```

Explanation of the code.

- The cache is keyed by the exact issuer string. A multi-tenant provider needs one entry per tenant.
- The TTL bounds how long stale metadata can be used.
- The issuer check runs on every fresh fetch. A cached entry has already passed it.
- Endpoint scheme checks reject plain HTTP.
- RS256 support is required by the specification and checked here.
- The local allow list intersects with the provider list. An empty intersection stops the login.
- The script prints metadata fields, not secrets.

Execution.

```bash
export OIDC_ISSUER="https://idp.example.test"
python3 load_metadata.py
```

Expected output format. Three lines. Illustrative output follows. It is not captured output.

```text
issuer: https://idp.example.test
jwks_uri: https://idp.example.test/jwks.json
algorithms: ['RS256', 'ES256']
```

Error handling. Transport errors raise `URLError`. A bad document raises `RuntimeError`. A production loader should log the issuer and reason without logging the full document.

Security considerations. Never disable certificate verification. Never accept an issuer from an untrusted input at this stage. Do not cache a document that failed validation.

Limitations. The loader does not implement WebFinger. It does not validate every metadata field. It does not handle cache refresh on key failure. Code status: NOT_TESTED in this note.

Testing. Run twice with a short TTL and confirm the second call uses the cache. Change the returned issuer and confirm rejection.

## Discovery in the wider metadata ecosystem

OpenID Connect Discovery did not appear in isolation. It builds on earlier web discovery ideas and on OAuth 2.0 metadata. Understanding the lineage explains several design choices.

WebFinger, published as RFC 7033, is a general method for discovering information about an entity. It uses a well-known path and a JSON resource descriptor. OpenID Connect reuses it for one narrow purpose: finding the issuer for a user identifier. The relation type is specific to OpenID Connect. A provider that implements WebFinger may expose many other links. The client must select only the OpenID Connect issuer link.

The well-known URI mechanism comes from RFC 5785. It reserves a path prefix for site-wide metadata. OpenID Connect registers the suffix `openid-configuration`. The rule that appends the suffix to the issuer path is an extension of the basic idea. It supports several issuers on one host.

OAuth 2.0 Authorization Server Metadata, published as RFC 8414, defines a generic metadata document for authorization servers. OpenID Connect Discovery extends that registry with identity-specific fields. This is why some field names are shared. The `issuer` and endpoint fields come from the OAuth registry. Fields such as `userinfo_endpoint`, `subject_types_supported`, and `id_token_signing_alg_values_supported` come from the OpenID Connect work.

A client that supports both plain OAuth 2.0 and OpenID Connect can read one document for both. The `openid` scope still distinguishes the request type. The presence of identity-specific fields tells the client whether the provider supports OpenID Connect.

The separation matters for security. RFC 8414 metadata describes an authorization server. OpenID Connect metadata adds claims that describe an identity provider. A client must treat the document as configuration for one issuer and one role. Mixing metadata from several issuers creates subtle failures.

## Field negotiation in practice

Metadata is a negotiation input. The client compares what it wants with what the provider offers. The result decides whether the login can proceed.

Start with the issuer. The client has an expected issuer from its own configuration. It fetches metadata from that issuer. It compares the returned value. If the values differ, the negotiation stops. No other field is considered.

Next come endpoints. The client needs an authorization endpoint and a token endpoint for the code flow. It checks that both are present. It checks that both use HTTPS. It checks that the host matches policy. A provider that omits the token endpoint can only serve implicit clients. A modern client should reject that configuration.

Next come response types. The client wants `code`. It checks `response_types_supported`. If the provider does not list `code`, the client cannot use the recommended flow. It should fail with a clear configuration error rather than trying a weaker flow.

Next come algorithms. The client wants to verify RS256 or ES256 signatures. It checks `id_token_signing_alg_values_supported`. RS256 must be present in any conforming provider. The client also applies its own allow list. A provider that advertises only HS256 is not acceptable for a public client, because HS256 would require a shared secret.

Next come subject types. The client may require pairwise subjects to reduce correlation. It checks `subject_types_supported`. If the provider only offers public subjects, the client either accepts that privacy property or chooses another provider.

Next come optional features. A client that uses the `claims` parameter checks `claims_parameter_supported`. A client that uses signed requests checks `request_parameter_supported`. A client that requests logout checks `end_session_endpoint`.

A useful design is to build a negotiation function that returns a structured result. The result lists supported capabilities and reasons for rejection. This makes configuration errors visible before the user is redirected.

## Worked scenario: a provider endpoint change

Consider a synthetic provider that moves its token endpoint from `/connect/token` to `/oauth2/token` during a planned upgrade. The client caches metadata for one hour.

At the moment of the change, the discovery document is updated. The old endpoint continues to work for a grace period. The new endpoint is advertised. Clients that refresh metadata pick up the new URL. Clients with a stale cache keep using the old URL until their TTL expires. The grace period must be longer than the maximum cache lifetime. Otherwise logins fail.

Now consider an unplanned change. The provider changes the URL without a grace period. Clients with cached metadata send token requests to a dead endpoint. A good client handles this by refetching metadata once on a network failure. It then retries the request if the code is still valid. A code is short-lived, so the retry window is small.

A third case involves keys. The provider publishes a new key and starts signing with it. A client has a cached JWK Set without the new key. Validation fails with an unknown identifier. The client refreshes the JWK Set once and retries validation. This works because the provider kept the new key published. If the provider had removed the old key too early, tokens signed with the old key would fail. The overlap window prevents that.

A fourth case involves a malicious document. An attacker gains control of DNS for the issuer host but not the TLS certificate. TLS validation stops the fetch. If the attacker also has a valid certificate, the issuer check still requires the returned value to match. A document with the correct issuer but attacker endpoints would pass those two checks. The client's host allow list is the remaining defence for known providers.

These scenarios show why metadata handling needs bounded caches, refresh paths, and local policy. A one-time fetch at startup is not enough.

## Common mistakes and misconceptions

Mistake one. Comparing issuer values after trimming or normalising. The comparison is exact.

Mistake two. Assuming `claims_supported` is exhaustive. The specification says it may not be.

Mistake three. Trusting the advertised algorithm list as a policy. The client needs its own allow list.

Mistake four. Using a wildcard host check for endpoints. A provider may legitimately use a different host, but the client should still apply policy.

Mistake five. Ignoring optional feature flags. A client that sends a `claims` parameter to a provider that does not support it gets unpredictable behaviour.

Mistake six. Fetching metadata on every request. This wastes resources and creates a denial-of-service path.

## Advanced considerations

Large federations preload metadata for known issuers. Discovery is then used only for verification or refresh. This reduces login latency.

Multi-tenant hosts require careful cache keys. Two tenants may share a host and differ only in path. A cache keyed by host alone will mix them. That mix can lead to a token from tenant A being validated with tenant B's keys.

Metadata signing is not part of the base specification. The document is protected by TLS only. Some ecosystems add signed metadata as an extension. A client that consumes such metadata must validate the signature separately.

CORS support is recommended for endpoints directly accessed by JavaScript clients. Discovery, token, UserInfo, and JWKS endpoints should support it. The authorization endpoint is redirected to, not directly accessed, so CORS is not recommended there.

Audit records should capture the issuer, configuration URL, validation result, and cache event. They must not capture tokens or client secrets.

## Practical metadata fields worth checking

A few fields cause more operational problems than others. Review them first during an integration.

The `token_endpoint_auth_methods_supported` value controls how the client authenticates. A client that assumes `client_secret_basic` will fail at a provider that only allows `private_key_jwt`.

The `subject_types_supported` value controls privacy. A client that expects pairwise subjects may receive public subjects. The two values have different correlation properties.

The `response_modes_supported` value matters when a client requests a non-default mode. An unsupported mode produces an error at the authorization endpoint.

The `ui_locales_supported` and `claims_locales_supported` values affect user experience. A client should request only languages the provider can render.

The `end_session_endpoint` value matters for logout. Its absence means RP-initiated logout is not available through discovery.

A client should build a capability report from these fields at startup. The report makes gaps visible before users try to log in.

## Final guidance

Keep metadata handling simple and strict. Fetch once from a pinned issuer. Validate the issuer value before anything else. Apply a local allow list for algorithms. Cache with a bounded lifetime. Refresh on failure. Never fall back to an endpoint guessed from a hostname. These rules turn a simple JSON document into a dependable trust anchor.

## Why metadata validation is a security control

It is tempting to treat discovery as a convenience feature. It is more than that. The document decides where the client sends a browser, where it posts a code, and which keys it trusts for signatures. Every one of those decisions is a security decision. A client that accepts metadata without validation delegates its trust policy to whatever the network returned.

Consider what happens when the issuer check is skipped. An attacker publishes a document at a host they control. The document claims to be the expected issuer. It lists the attacker's authorization endpoint and key set. The client sends the user to the attacker's login page. The attacker captures credentials. The attacker signs an ID token with a key the client fetched from the attacker's own JWKS URL. The client accepts it because the signature verifies. Every claim looks correct except the issuer, which nobody checked.

This attack is not theoretical. The discovery specification includes a section on impersonation attacks. It requires the client to check the server certificate and to compare the issuer value with the URL used for the request. It also requires the issuer in the document to match the issuer in tokens. Three comparisons, all simple, stop a complete account takeover.

The same logic applies to algorithm lists. A client that uses whatever algorithm the provider advertises can be pushed toward a weaker option. A local allow list keeps the decision on the client side. The provider's list is a description of capability, not a command.

The lesson is general. Configuration data that affects trust must be validated as carefully as protocol messages. Discovery is configuration data with security consequences.

## Summary

Provider metadata is the configuration anchor. It lives at `/.well-known/openid-configuration`. It groups identity, endpoint, capability, algorithm, and user experience fields. The issuer value must match exactly. Endpoint schemes and algorithms need local checks. Metadata is cached by issuer and refreshed in a controlled way. Security depends on TLS plus exact issuer validation.

The next note covers the JWKS endpoint.

## References

- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [JSON Web Key, RFC 7517](https://www.rfc-editor.org/rfc/rfc7517) — IETF. May 2015. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [Recommendations for Secure Use of TLS and DTLS, RFC 9325](https://www.rfc-editor.org/rfc/rfc9325) — IETF. November 2022. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
