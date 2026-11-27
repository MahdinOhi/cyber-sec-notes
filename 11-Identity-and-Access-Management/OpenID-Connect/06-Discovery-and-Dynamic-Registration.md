---
title: Discovery and Dynamic Registration
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - discovery
  - webfinger
  - dynamic-registration
  - metadata
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Discovery 1.0
  - OpenID Connect Dynamic Client Registration 1.0
---

# Discovery and Dynamic Registration

> [!info]+ Key idea
>
> Discovery tells a relying party where the provider is and what it supports. Dynamic registration tells the provider which client is connecting. Both use JSON over TLS. Both must be validated before any authentication request is sent.

## Why automation is needed

A relying party cannot send a login request until it knows two things. It needs the provider's endpoint URLs. It needs a client identifier registered at that provider.

Manual configuration works for one provider. It fails at scale. A federation may contain dozens of providers. A multi-tenant service may add new tenants each week. OpenID Connect defines two mechanisms for this situation.

- Discovery finds the provider and its configuration.
- Dynamic Client Registration creates the client record automatically.

This note explains both. It also explains the validation that makes them safe.

## Two stages of discovery

OpenID Connect Discovery 1.0 defines two stages. They solve different problems.

Stage one is OpenID Provider Issuer Discovery. It answers the question "which provider serves this user?" It uses WebFinger, defined in RFC 7033.

Stage two is obtaining OpenID Provider Configuration Information. It answers the question "where are this provider's endpoints?" It uses a well-known JSON document.

Issuer discovery is optional. If a relying party already knows the issuer URL through configuration, it can skip stage one and go straight to stage two.

### Stage one: issuer discovery with WebFinger

The end user supplies an identifier. The relying party normalises it into a resource and a host. It then sends a WebFinger request to the host.

The request uses two important values.

- `resource`. The normalised identifier of the user.
- `rel`. The link relation type. OpenID Connect uses `http://openid.net/specs/connect/1.0/issuer`.

The response contains a `links` array. One element has the OpenID Connect issuer relation. Its `href` value is the issuer location.

The issuer location must be a URI with the HTTPS scheme. It must have a host. It may have a port and a path. It must not have a query or a fragment. The specification says that no relationship can be assumed between the input identifier and the returned issuer. A user at `example.test` may have an issuer at `idp.example.net`.

Normalisation rules matter. An input such as `avery@example.test` becomes `acct:avery@example.test` with host `example.test`. An input such as `example.test/avery` becomes `https://example.test/avery`. A fragment is always stripped.

> [!important]+ WebFinger is not identity proof
>
> WebFinger tells the client where to look. It does not authenticate the user or the provider. TLS certificate checks still apply. The issuer value returned by WebFinger must match the issuer value in the configuration document.

### Stage two: configuration discovery

A provider that supports discovery publishes a JSON document. The path is formed by appending `/.well-known/openid-configuration` to the issuer URL.

If the issuer has no path, the URL is simple. If the issuer contains a path, any trailing slash is removed before the suffix is appended. This rule allows several issuers on one host.

The request is an HTTP GET. The response is `application/json` with status 200. The response contains a subset of the OpenID Provider Metadata values.

The client must validate the result. The `issuer` value in the document must be identical to the issuer URL used to fetch it. It must also match the `iss` claim in tokens from that issuer. If validation fails, the client must stop using the metadata.

## Provider metadata fields

The metadata document is the provider's advertisement. The following table lists the fields most relevant to an RP.

| Field | Requirement | Purpose |
|---|---|---|
| `issuer` | Required | Exact issuer identifier. |
| `authorization_endpoint` | Required | URL of the authorization endpoint. |
| `token_endpoint` | Required unless implicit only | URL of the token endpoint. |
| `userinfo_endpoint` | Recommended | URL of UserInfo. |
| `jwks_uri` | Required | URL of the public key set. |
| `registration_endpoint` | Recommended | URL for dynamic registration. |
| `scopes_supported` | Recommended | Supported scopes. Must include `openid`. |
| `response_types_supported` | Required | Supported response types. |
| `response_modes_supported` | Optional | Supported response modes. |
| `grant_types_supported` | Optional | Supported grant types. |
| `subject_types_supported` | Required | `public`, `pairwise`, or both. |
| `id_token_signing_alg_values_supported` | Required | Supported JWS algorithms. Must include RS256. |
| `id_token_encryption_alg_values_supported` | Optional | Supported JWE algorithms. |
| `userinfo_signing_alg_values_supported` | Optional | UserInfo signing algorithms. |
| `token_endpoint_auth_methods_supported` | Optional | Client authentication methods. |
| `claims_supported` | Recommended | Claim names the provider may supply. |
| `claims_parameter_supported` | Optional | Whether the claims parameter is supported. |
| `end_session_endpoint` | Required when RP logout supported | Logout endpoint. |

The `issuer` match is the anchor of trust. Everything else is useful only after that match succeeds.

## Dynamic Client Registration

OpenID Connect Dynamic Client Registration 1.0 builds on RFC 7591. It lets a client create its registration at a provider by sending a JSON request.

The client sends an HTTP POST to the `registration_endpoint`. The content type is `application/json`. The body contains client metadata.

Common client metadata values are listed below.

| Field | Purpose |
|---|---|
| `redirect_uris` | Array of allowed callback URIs. Required for most client types. |
| `response_types` | Response types the client will use. |
| `grant_types` | Grant types the client will use. |
| `application_type` | `web` or `native`. |
| `subject_type` | `public` or `pairwise`. |
| `token_endpoint_auth_method` | Method used at the token endpoint. |
| `client_name` | Human-readable name for consent screens. |
| `client_uri` | Client homepage URL. |
| `logo_uri` | Client logo URL. |
| `post_logout_redirect_uris` | Allowed redirect targets after logout. |
| `jwks_uri` | URL of the client's public keys, used with private key JWT. |

A successful response returns status 201. It contains at least these fields.

- `client_id`. The identifier the client uses from now on.
- `client_secret`. Present for confidential clients that use a shared secret.
- `client_id_issued_at`. Time when the identifier was issued.
- `client_secret_expires_at`. Zero means no expiry, otherwise a time value.

If the provider supports registration management, the response also contains `registration_access_token` and `registration_client_uri`. The client uses these to read, update, or delete its registration.

The provider may require an initial access token. Discovery or provider documentation explains how to obtain one. This control stops anonymous registration abuse.

> [!warning]+ Registration secrets are credentials
>
> A `client_secret` and a `registration_access_token` are secrets. Store them in a secret manager. Never place them in source code, notes, logs, or browser bundles.

## Discovery and registration flow

The next diagram shows both stages and the first authentication request. Node IDs are quoted and no semicolons are used.

```mermaid
flowchart TD
  A["User supplies identifier"] --> B["RP normalizes identifier"]
  B --> C["WebFinger request to user host"]
  C --> D["Issuer location returned"]
  D --> E["Fetch openid-configuration document"]
  E --> F["Validate issuer match"]
  F --> G["Read endpoint URLs and key location"]
  G --> H["POST dynamic registration request"]
  H --> I["Receive client id and optional secret"]
  I --> J["Send authentication request to authorization endpoint"]
```

Read the diagram in order. WebFinger produces an issuer. The issuer produces a configuration document. Validation gates everything that follows. Registration produces the client identifier. Only then can an authentication request be sent.

## Full authentication flow after discovery

The sequence diagram below shows where discovery and registration sit relative to the complete authentication flow.

```mermaid
sequenceDiagram
  participant RP as Relying Party
  participant OP as OpenID Provider
  participant U as End User and Browser

  RP->>OP: Fetch openid-configuration
  OP->>RP: Metadata JSON
  RP->>RP: Validate issuer value
  RP->>OP: POST registration request
  OP->>RP: Client id and client secret
  U->>RP: Request login
  RP->>U: Redirect to authorization endpoint
  U->>OP: Authentication request with openid scope
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with authorization code
  RP->>OP: Token request with code and client auth
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token
  RP->>U: Create session
```

Discovery and registration are setup steps. They normally happen once. The authentication flow runs on every login.

## WebFinger normalisation worked examples

The normalisation rules are precise. The following table shows common inputs and their results. All identifiers are synthetic.

| User input | Normalised resource | WebFinger host |
|---|---|---|
| `avery@example.test` | `acct:avery@example.test` | `example.test` |
| `example.test` | `https://example.test/` | `example.test` |
| `example.test/avery` | `https://example.test/avery` | `example.test` |
| `example.test:8080` | `https://example.test:8080/` | `example.test:8080` |
| `https://idp.example.test/avery` | unchanged | `idp.example.test` |
| `https://example.test/avery#fragment` | `https://example.test/avery` | `example.test` |

Rules behind the table.

1. An input with no scheme is interpreted as an authority with an optional path.
2. A userinfo and host pair with no scheme, path, query, port, or fragment becomes an `acct` URI.
3. Other inputs without a scheme get `https://` prepended.
4. An explicit scheme such as `https` or `acct` is left unchanged.
5. A fragment is always stripped.

A WebFinger request and response follow. Both are illustrative.

```http
GET /.well-known/webfinger?resource=acct%3Aavery%40example.test&rel=http%3A%2F%2Fopenid.net%2Fspecs%2Fconnect%2F1.0%2Fissuer HTTP/1.1
Host: example.test
```

```http
HTTP/1.1 200 OK
Content-Type: application/jrd+json

{
  "subject": "acct:avery@example.test",
  "links": [
    {
      "rel": "http://openid.net/specs/connect/1.0/issuer",
      "href": "https://idp.example.test"
    }
  ]
}
```

Explanation of the exchange.

- The resource is percent encoded. The colon and at sign become `%3A` and `%40`.
- The relation narrows the response to the OpenID Connect issuer link.
- The host in the request is derived from the input identifier.
- The issuer in the response is a different host. The specification says no relationship can be assumed.
- The client now uses `https://idp.example.test` as the issuer for configuration discovery.

A WebFinger input form must employ cross-site request forgery prevention. The specification states this requirement directly.

## Metadata validation checklist

A client should validate the configuration document before it uses any field. The following list is a practical minimum.

1. Confirm that the document was fetched over TLS with a valid certificate for the issuer host.
2. Confirm that `issuer` equals the issuer URL used to build the request, character for character.
3. Confirm that every advertised endpoint uses HTTPS.
4. Confirm that `authorization_endpoint` and `token_endpoint` are present unless the client uses only implicit flow.
5. Confirm that `jwks_uri` is present.
6. Confirm that `response_types_supported` contains the flow the client will use.
7. Confirm that `id_token_signing_alg_values_supported` contains RS256.
8. Confirm that `subject_types_supported` contains the subject type the client expects.
9. Confirm that `scopes_supported` contains `openid`.
10. Apply a local algorithm allow list even when the provider advertises more algorithms.
11. Apply a timeout and a size limit to the fetch.
12. Cache the validated result under the issuer key.

A failure at any step must stop the login. A client must not substitute defaults for missing required fields. Defaults exist in the specification for some optional metadata values, but a security-sensitive client should require explicit values.

## Registration management

Dynamic registration is not only a create operation. RFC 7591 and the OpenID Connect registration specification define a management model.

The create response may include `registration_access_token` and `registration_client_uri`. The client uses the token as a bearer credential at the client URI. Three operations are possible.

- Read. Returns the current client metadata. Useful for checking drift.
- Update. Replaces client metadata. Often used to rotate secrets or add redirect URIs.
- Delete. Removes the registration. Used during decommissioning.

Rotation of a client secret is a common update. The provider may return a new secret in the update response. The client must store it before it drops the old one. A rotation window reduces downtime.

Administrators should treat registration changes as security events. Adding a redirect URI changes the set of allowed callback destinations. The change should be reviewed and logged.

## Security analysis

### Threats in discovery

| Threat | Impact | Mitigation |
|---|---|---|
| Provider impersonation | Attacker keys and endpoints accepted | TLS certificate check and issuer match |
| Metadata with wrong issuer | Silent misconfiguration or attack | Compare returned issuer to requested issuer |
| Downgrade of algorithms | Weak tokens accepted | Enforce allowed algorithms locally |
| Malicious endpoint URLs | Tokens sent to attacker | Validate scheme and host against policy |
| Unbounded metadata fetch | Denial of service | Timeouts and size limits |

The discovery specification describes impersonation attacks directly. An attacker may publish a document with the issuer value of a legitimate provider but with their own endpoints and keys. The required defence is exact issuer matching and certificate checking.

### Threats in registration

| Threat | Impact | Mitigation |
|---|---|---|
| Anonymous mass registration | Resource abuse | Initial access token or rate limit |
| Wildcard redirect URI | Code theft | Reject wildcards and require exact URIs |
| Leaked registration token | Client takeover | Rotate token and restrict scope |
| Untrusted client name | Consent phishing | Review names and logos |

Residual risk remains. A provider that allows anyone to register a client with any name can be used for consent phishing. Providers should apply review to names and logos.

## Practical example: discovery and registration client

The following Python example fetches a discovery document and posts a synthetic registration request. It uses the standard library. It never hardcodes a real secret.

Purpose. Demonstrate the two setup calls with validation.

Prerequisites. Python 3.9 or later. A local provider that supports discovery and dynamic registration. An initial access token stored in an environment variable if required.

Dependencies. Standard library only.

Installation. No install step.

```python
import json
import os
import urllib.request

issuer = os.environ.get("OIDC_ISSUER", "https://idp.example.test").rstrip("/")
registration_token = os.environ.get("OIDC_INITIAL_TOKEN", "")

with urllib.request.urlopen(issuer + "/.well-known/openid-configuration", timeout=10) as r:
    metadata = json.load(r)

if metadata.get("issuer") != issuer:
    raise RuntimeError("Issuer mismatch. Abort")

registration_endpoint = metadata.get("registration_endpoint")
if not registration_endpoint:
    raise RuntimeError("Provider does not advertise dynamic registration")

client_metadata = {
    "redirect_uris": ["https://rp.example.test/callback"],
    "response_types": ["code"],
    "grant_types": ["authorization_code"],
    "application_type": "web",
    "token_endpoint_auth_method": "client_secret_basic",
    "client_name": "Synthetic Lab Client"
}

body = json.dumps(client_metadata).encode("utf-8")
headers = {"Content-Type": "application/json"}
if registration_token:
    headers["Authorization"] = "Bearer " + registration_token

request = urllib.request.Request(registration_endpoint, data=body, headers=headers, method="POST")
with urllib.request.urlopen(request, timeout=10) as r:
    registration = json.load(r)

print("client_id:", registration.get("client_id"))
print("has_secret:", bool(registration.get("client_secret")))
print("registration_uri:", registration.get("registration_client_uri"))
```

Explanation of the code.

- The issuer comes from an environment variable. A trailing slash is removed before the suffix is appended.
- The issuer check happens before any other metadata is used.
- Registration is skipped when the provider does not advertise the endpoint.
- The client metadata uses a synthetic redirect URI under `example.test`.
- An initial token is added only when the environment variable is set. It is not logged.
- The response prints the client identifier and flags, not the secret.

Execution.

```bash
export OIDC_ISSUER="https://idp.example.test"
export OIDC_INITIAL_TOKEN="synthetic-registration-token"
python3 setup_client.py
```

Expected output format. Three lines. Illustrative output follows. It is not captured output.

```text
client_id: synthetic-client-4471
has_secret: True
registration_uri: https://idp.example.test/register/synthetic-client-4471
```

Error handling. A mismatched issuer raises `RuntimeError`. A missing registration endpoint also raises `RuntimeError`. HTTP errors from `urlopen` stop the script. In production, add timeouts, retry limits, and secure storage of the returned secret.

Security considerations. Do not disable certificate verification. Do not log the request body when it contains an initial token. Store the returned secret in a secret manager immediately.

Limitations. The example does not implement registration read, update, or delete. It does not validate every metadata field. It does not persist credentials. Code status: NOT_TESTED in this note.

Testing. Run with a document that returns a different issuer and confirm the error. Run with a provider that omits `registration_endpoint` and confirm the second error.

## Common mistakes and misconceptions

Mistake one. Fetching configuration from a host derived from user input without validation. The issuer must be checked after WebFinger.

Mistake two. Treating discovery as a trust anchor. Discovery is configuration data. It is trusted only after the issuer check and TLS check.

Mistake three. Expecting every provider to support dynamic registration. Discovery marks it as recommended, not required.

Mistake four. Registering wildcard redirect URIs. Exact string matching is required at login time.

Mistake five. Storing the registration access token with ordinary application configuration. It is a credential.

Mistake six. Hardcoding algorithm lists from memory. Read `id_token_signing_alg_values_supported`, then enforce a local allow list.

## Advanced considerations

Multi-tenant providers place the issuer in a path. For example, `https://idp.example.test/tenant-a` and `https://idp.example.test/tenant-b` are distinct issuers. Each has its own configuration document. The client must keep metadata separated by issuer. A shared cache keyed only by host will mix tenants.

Caching improves reliability. A client should cache metadata and keys with a time-to-live. It should refetch on failure or on an unknown key identifier. It should never refetch on every login.

Registration management supports rotation. A client can read its registration, update its metadata, and delete itself. The registration access token is the credential for those calls. Rotation of that token should follow the provider's guidance.

At scale, an initial access token may be issued by a separate enrolment service. The token should be short-lived and scoped to registration. It should not be reusable for API access.

Audit logs should record issuer, client identifier, and registration events. They must not record secrets. A change to redirect URIs is a security-relevant event and should be logged.

## Operational considerations

Discovery and registration are setup paths, but they run in production and need operational care.

Caching is the first concern. A client that fetches configuration on every login adds latency and creates a dependency on provider availability. A cache with a time-to-live of hours is typical. The cache key must be the exact issuer string. A path-based multi-tenant provider requires separate entries per tenant.

Cache invalidation is the second concern. A provider may change an endpoint during maintenance. The client should support a controlled refresh. An unknown key identifier at validation time is a strong signal to refresh keys. A failed token endpoint call is a signal to refresh metadata.

Monitoring is the third concern. A client should alert on issuer mismatch, discovery fetch failures, and registration failures. Those events often precede a login outage. Alert text must not include tokens or secrets.

Backup configuration is the fourth concern. Some clients keep a pinned copy of metadata as a fallback. That copy must be validated with the same issuer check. A stale pinned copy is safer than a guessed endpoint, but it still expires.

Change control is the fifth concern. A change to redirect URIs, subject type, or client authentication method affects security. It should be reviewed. Dynamic registration makes changes easy, which is exactly why review matters.

Incident response is the sixth concern. If a registration access token leaks, the client registration may be modified. The response is to rotate the registration token, review redirect URIs, and revoke affected tokens. If a client secret leaks, rotate the secret and revoke tokens issued to it.

These practices turn two simple HTTP calls into a reliable identity integration.

## Comparison with static configuration

Some teams avoid discovery and registration entirely. They hardcode endpoints and configure clients by hand. This can be valid for a single provider with a stable configuration.

Static configuration has advantages. It removes a network dependency. It gives a review point before any endpoint is trusted. It makes the issuer value explicit in code review.

Static configuration has costs. Endpoint changes require a deployment. Key rotation must be handled separately. New tenants require manual work. Multiple providers multiply the work.

Discovery and registration suit dynamic environments. Static configuration suits small, stable ones. Both approaches require the same validation of issuer, audience, and signature. The choice changes how configuration arrives, not how trust is established.

## Final note on configuration trust

Configuration is code. A discovery document changes the endpoints and keys a client trusts. Treat changes to it with the same care as a code change. Pin the issuer. Validate every field. Keep a record of what changed and when.

## Summary

Discovery has two stages. WebFinger finds the issuer for an identifier. The well-known document provides endpoints and capabilities. The issuer value must match at every step. Dynamic registration creates the client record and returns a client identifier. Both mechanisms reduce manual work but must be validated. Secrets from registration need proper storage.

The next note covers provider metadata and discovery in the architecture section.

## References

- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html) — OpenID Foundation. December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Dynamic Client Registration Protocol, RFC 7591](https://www.rfc-editor.org/rfc/rfc7591) — IETF. July 2015. Accessed 2026-11-27.
- [WebFinger, RFC 7033](https://www.rfc-editor.org/rfc/rfc7033) — IETF. September 2013. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Recommendations for Secure Use of TLS and DTLS, RFC 9325](https://www.rfc-editor.org/rfc/rfc9325) — IETF. November 2022. Accessed 2026-11-27.
