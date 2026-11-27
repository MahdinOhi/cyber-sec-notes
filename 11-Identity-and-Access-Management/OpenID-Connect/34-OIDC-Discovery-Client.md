---
title: OIDC Discovery Client
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - discovery
  - metadata
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-discovery-1_0.html
  - https://www.rfc-editor.org/rfc/rfc8414
  - https://openid.net/specs/openid-connect-registration-1_0.html
---

# OIDC Discovery Client

> [!info]+ Key idea
>
> Discovery lets a relying party learn a provider's endpoints and capabilities from a well-known document. The client must build the URL from a configured issuer, verify that the returned issuer matches, and treat the metadata as cached configuration rather than trusted input.

## Introduction

A relying party needs several pieces of information before it can sign a user in: the authorization endpoint, the token endpoint, the address of the signing keys, and possibly the UserInfo and end-session endpoints. Hardcoding those values works for one deployment but breaks when the provider changes. Discovery solves the problem by publishing the values in a JSON document at a predictable address.

OpenID Connect Discovery 1.0 defines that document and its location. OAuth Authorization Server Metadata, defined in RFC 8414, describes a closely related document for plain OAuth 2.0. An OpenID Connect provider normally serves the OpenID Connect form. A client should fetch the document from the address derived from the issuer it already configured, never from a value supplied by a user or a token.

This note explains the document, the safe fetch procedure, and implementations in Python and Node.js. [[07-Provider-Metadata-and-Discovery]] covers the metadata itself in more depth, and [[06-Discovery-and-Dynamic-Registration]] explains registration.

## The Discovery Document

### Location

For an issuer such as `http://localhost:8080/realms/synthetic`, the discovery URL is formed by appending `/.well-known/openid-configuration` to the issuer string, preserving any path. The result is `http://localhost:8080/realms/synthetic/.well-known/openid-configuration`.

The well-known path is defined by the specification and does not vary between providers. A client that constructs a different path by guesswork may work with one product and fail with another. Preserve the issuer exactly, including any trailing path segment.

### Important Members

The following table lists the metadata members a typical relying party uses.

| Member | Purpose |
|---|---|
| `issuer` | The exact issuer identifier, compared with configuration |
| `authorization_endpoint` | Address that starts the login |
| `token_endpoint` | Address that exchanges a code for tokens |
| `userinfo_endpoint` | Address that returns user attributes |
| `jwks_uri` | Address of the public signing keys |
| `end_session_endpoint` | Address that starts provider logout |
| `registration_endpoint` | Address for dynamic client registration, when supported |
| `revocation_endpoint` | Address for token revocation, when supported |
| `scopes_supported` | Scopes the provider understands |
| `response_types_supported` | Response types the provider supports |
| `subject_types_supported` | Public or pairwise subject identifiers |
| `id_token_signing_alg_values_supported` | Signing algorithms for ID tokens |
| `claims_supported` | Claims the provider may return |

A client does not need every member. It should require the ones its flow uses and fail clearly when a required value is absent. Treat optional members as capabilities rather than assumptions.

## The Discovery Flow

The diagram below shows where discovery fits before a login begins.

```mermaid
flowchart TD
  C["Configured issuer"] --> U["Build well-known URL"]
  U --> F["Fetch document over HTTPS"]
  F --> V["Verify issuer member matches"]
  V --> E["Extract endpoints and algorithms"]
  E --> S["Cache with bounded lifetime"]
  S --> L["Use endpoints in login flow"]
  V --> X["Mismatch means reject metadata"]
```

The configured issuer is the anchor. The client derives one address, fetches the document, verifies the issuer member, and only then uses the other values. The cache has a bounded lifetime so that provider changes are picked up without a fetch on every request.

## Fetching Safely

A discovery fetch has several requirements. Use HTTPS with normal certificate validation outside a lab. Set a short network timeout so that a slow provider cannot stall the application. Limit the response size to prevent a large document from consuming memory. Parse JSON with a standard library and reject a malformed document.

Do not follow a redirect to a different host unless your deployment explicitly permits it. A redirect from the configured issuer to an unexpected address is a signal that configuration is wrong or that an intermediary is interfering. Fail closed.

Cache the document in memory with a time-to-live value, such as fifteen minutes. A cache avoids a network round trip on every login and reduces the chance that a temporary provider outage blocks all logins. Do not cache indefinitely; provider configuration changes, especially key addresses during a migration.

Verify the issuer member on every fetch. A document whose issuer differs from the configured value must not be used, even if the other fields look plausible. This check catches a misconfigured URL and a class of provider substitution attacks.

## Validation of Capabilities

After the issuer check, confirm that the document advertises what the flow needs. For the authorization code flow with PKCE, check that `code` is in `response_types_supported`, that PKCE is supported, and that an acceptable signing algorithm appears in `id_token_signing_alg_values_supported`. A provider that does not advertise support should be treated as incompatible until configuration is corrected.

Advertised values are capabilities, not instructions. Your application still configures its own allow-list. A provider that advertises many algorithms does not mean your client should accept all of them. Choose one algorithm that both sides support and pin it in configuration.

Key sets and algorithms interact. If the provider switches from RS256 to ES256, the JWK Set changes and the client allow-list must be updated deliberately. Discovery tells you what changed; it does not authorise the change.

## Code Examples

### Python: A Small Discovery Client

Purpose: fetch, verify, and cache discovery metadata. Prerequisites: Python 3.9 or later. Dependencies: `requests`. Installation: `python -m pip install requests`. The issuer is an environment variable; the code contains no endpoint literals.

```python
import os
import time
import requests

ISSUER = os.environ["OIDC_ISSUER"]
TTL = 900
_cache = {"document": None, "fetched": 0}

def load_metadata(force=False):
    now = time.time()
    if not force and _cache["document"] and now - _cache["fetched"] < TTL:
        return _cache["document"]
    url = ISSUER.rstrip("/") + "/.well-known/openid-configuration"
    response = requests.get(url, timeout=10)
    response.raise_for_status()
    document = response.json()
    if document.get("issuer") != ISSUER:
        raise ValueError("Discovery issuer mismatch")
    required = ["authorization_endpoint", "token_endpoint", "jwks_uri"]
    for name in required:
        if not document.get(name):
            raise ValueError("Missing metadata member: " + name)
    _cache["document"] = document
    _cache["fetched"] = now
    return document

if __name__ == "__main__":
    meta = load_metadata()
    print(meta["issuer"], meta["token_endpoint"])
```

Expected output format is the issuer and token endpoint address on one line. An `HTTPError` means the document could not be fetched. A `ValueError` names the failed check. Security considerations: the issuer comes from configuration, and the document's issuer must match it exactly. Limitations: the example does not enforce HTTPS or check capabilities beyond the three required members; add those for production.

Testing: point `OIDC_ISSUER` at the local provider and confirm the output. Then set it to a second realm and confirm that the cached document is not reused for the new issuer. A cache keyed only by time and not by issuer is a bug in multi-tenant applications.

### Node.js: Discovery with openid-client

Purpose: use a maintained OpenID Connect client library to perform discovery. Prerequisites: Node.js 18 or later. Dependency: `openid-client`, installed with `npm install openid-client`.

```javascript
import { discovery } from "openid-client";

const issuer = new URL(process.env.OIDC_ISSUER);
const client = await discovery(issuer, process.env.OIDC_CLIENT_ID);

console.log(client.issuer.metadata.issuer);
console.log(client.metadata.token_endpoint);
```

The `discovery` function fetches the well-known document, validates the response, and returns a client object with the endpoints available. Expected output is the issuer and token endpoint. A thrown error indicates a discovery failure. Security considerations: the issuer URL still comes from configuration. Limitations: library APIs change between major versions; pin the version in your dependency file and read the release notes.

## Dynamic Registration

Some providers support dynamic client registration, defined by OpenID Connect Dynamic Client Registration 1.0. A client sends a JSON document describing its redirect addresses and desired response types, and the provider returns a client identifier and secret. This is useful for automated deployments and for clients that cannot be registered manually.

Dynamic registration is not part of ordinary discovery. It is a separate endpoint whose address appears as `registration_endpoint` in metadata. A client that uses it must protect the registration request, validate the returned values, and store the credentials in a secret manager. Never register a client at runtime in response to an unauthenticated request; that would let an attacker create clients at will.

## Multi-Tenant Discovery

A multi-tenant application caches one document per tenant. The cache key must include the issuer, not just a single timestamp. When a request arrives, the application selects the tenant from trusted context and loads that tenant's document. It must not select the tenant from a token or a query parameter that the user can change freely.

Each tenant's document has its own JWK Set address. Mixing them creates a key substitution risk, described in [[30-Key-Substitution]]. Keep the documents in separate configuration objects and never merge their key lists.

## Metadata Member Reference

A discovery document contains many members. Understanding the groups helps a developer decide which ones to use.

Identity members describe the provider itself. `issuer` is the exact identifier. `scopes_supported` lists understood scopes, normally including `openid`. `claims_supported` lists claims the provider may return. `subject_types_supported` says whether identifiers are public or pairwise.

Endpoint members give addresses. `authorization_endpoint`, `token_endpoint`, and `userinfo_endpoint` form the core login path. `jwks_uri` supplies public keys. `end_session_endpoint` supports logout. `registration_endpoint` supports dynamic registration. `revocation_endpoint` and `introspection_endpoint` support token lifecycle operations.

Capability members describe supported behaviour. `response_types_supported` lists combinations such as `code`. `grant_types_supported` lists grants. `id_token_signing_alg_values_supported` lists signing algorithms. `token_endpoint_auth_methods_supported` lists client authentication methods. `acr_values_supported` lists assurance levels.

A client should read these values but not blindly follow them. If a provider advertises a grant your policy forbids, do not use it. If it advertises an algorithm you do not support, fail with a clear message. Capability negotiation is a compatibility step, not a security decision.

## Failure Modes and Diagnostics

The following table maps common symptoms to likely causes.

| Symptom | Likely cause |
|---|---|
| 404 on the well-known URL | Wrong issuer path, or provider does not support discovery |
| Issuer mismatch error | Configuration uses a different string than the provider publishes |
| Missing endpoint error | Provider does not support the requested flow |
| TLS error | Expired certificate or plain HTTP used in production |
| Empty algorithm list | Provider misconfigured or metadata malformed |

A useful diagnostic command fetches the document and prints selected fields. Use it only in the lab with synthetic providers.

```bash
curl -fsS "$OIDC_ISSUER/.well-known/openid-configuration" \
  | jq '{issuer, authorization_endpoint, token_endpoint, jwks_uri}'
```

Expected output is a JSON object with four string values. Error handling: a connection error means the provider is not running. A parse error means the response was not JSON. Security considerations: do not paste the full document into a shared ticket if it contains internal addresses. Limitations: the command performs no verification; the client code must still check the issuer member.

## Lab: Inspecting the Local Provider

Purpose: observe a real discovery document from the local provider. Prerequisites: a running local provider with a synthetic realm, plus `curl` and `jq`. No credentials are required for discovery.

Set `OIDC_ISSUER` to the realm address and run the diagnostic command above. Confirm that the issuer member matches the environment variable exactly, including any realm path. Confirm that the JWK Set address points to the same realm. Then change the variable to a second realm and repeat; the issuer and endpoints should change.

Expected output format is a JSON object per realm. Security considerations: use only synthetic realms. Limitations: the lab uses plain HTTP, so the HTTPS checks described above are not exercised; add a TLS terminating proxy if you want to practise certificate validation.

## Relationship to OAuth Metadata

RFC 8414 defines authorization server metadata for OAuth 2.0. OpenID Connect Discovery defines a superset intended for providers that also issue ID tokens. The documents are similar but not identical, and the well-known paths differ.

A client that supports both protocols should choose the document that matches the flow. For an OpenID Connect login, use the OpenID Connect document so that OIDC specific members such as `id_token_signing_alg_values_supported` are available. For a plain OAuth 2.0 client, the RFC 8414 document is appropriate.

Some providers serve both documents from different paths. A client that fetches the wrong one may receive a valid document that lacks the members it needs. Confirm the path against the provider documentation and verify the issuer member regardless of which form you use.

## Caching Architecture

A discovery cache is configuration with an expiry. Store the document keyed by issuer, with a fetch timestamp and a time-to-live. On a request, select the tenant configuration first, then look up the cached document for that issuer. If the entry is missing or stale, fetch and verify it before use.

Add a fallback rule for transient failures. If a refresh fails but a recent document is still within a grace period, some applications continue with the cached copy. That is acceptable only with a short, explicit grace period and a log entry; an indefinite fallback turns a provider outage into a stale trust configuration.

## Security Analysis

Discovery touches a trust boundary. The client crosses from locally configured state to a document fetched over the network. The assets are the endpoint addresses and the key source; an attacker who controls them can redirect logins and supply signing keys.

The main threats are substitution and interception. Substitution occurs when the client fetches from an address derived from untrusted input, or when it accepts a document whose issuer does not match. Interception occurs when the fetch uses plain HTTP or accepts an invalid certificate. Both are prevented by a fixed configured issuer, HTTPS with validation, and the issuer member check.

A third threat is cache poisoning. If an attacker can insert a document into the cache, every subsequent login uses the wrong endpoints. Keep the cache in process memory or in a store that only the application can write. Do not accept a metadata document from a request parameter under any circumstances.

A fourth threat is capability downgrade. If an attacker can alter a cached document to advertise only weak algorithms, a client that follows advertised values might weaken its verification. Pin the algorithm in application configuration and treat discovery as informational for capabilities.

Residual risk remains when the provider itself is compromised. No discovery check can detect a provider that deliberately publishes false but internally consistent metadata. That is why the client still validates issuer, audience, and signature on every token.

## Testing Checklist

A discovery test suite should cover seven cases. A valid document with a matching issuer is accepted. A document with a different issuer is rejected. A document missing the token endpoint is rejected. A document with an empty algorithm list is rejected. A cached document is reused within the time-to-live. A stale document is refreshed. A cache entry from one tenant is never used for another tenant.

Each test should assert the reason for rejection. A generic failure can hide a missing issuer check. Run the suite against the local provider before deployment and again after any provider upgrade, because metadata members can be added or removed between versions.

Record the provider version and the exact issuer string used in the tests. Keep the results with synthetic data only.

## Operational Considerations

Discovery is fetched at start-up or on first use. A failure at that moment blocks all logins, so the client should log the failure clearly and expose a health check. Operators need to know whether the application has valid metadata and when it was last refreshed.

In a container deployment, the issuer should be supplied by environment configuration, and the discovery document should be fetched after the provider is ready. A container that starts before its provider will fail its first fetch. A bounded retry with backoff is appropriate; an infinite retry loop hides the problem.

Monitor changes to the document. A change in the token endpoint or JWK Set address is significant and may indicate a provider migration. Record a hash of the document and alert when it changes. Include the issuer and timestamp in the alert, not the full document.

## Reviewing a Discovery Implementation

During code review, find the place where the well-known URL is constructed. Confirm that it uses the configured issuer and that no user input contributes to it. Find the fetch call and confirm a timeout, certificate validation, and a response size limit. Find the cache and confirm that its key includes the issuer and that its lifetime is bounded.

Then find the issuer check. If it is missing, the client trusts whatever document the network returned. Add a test that supplies a document with a different issuer and confirms rejection. Finally, check that the endpoints used by the login flow come from the verified document rather than from separate hardcoded values.

## Common Mistakes

The first mistake is hardcoding endpoint addresses instead of using discovery. The second is skipping the issuer member check. The third is using plain HTTP outside a lab. The fourth is caching the document indefinitely.

The fifth mistake is treating advertised algorithms as the application's allow-list. The sixth is fetching a URL supplied by the user. The seventh is sharing one cache across tenants. Each mistake weakens the trust anchor that discovery is supposed to provide.

An eighth mistake is accepting a discovery document over plain HTTP in a production deployment. A ninth is following a redirect to a different host without an explicit policy. An tenth is logging the full document, which may include internal addresses and capability details, into a broadly readable system. Keep discovery logs limited to the issuer, fetch time, and change indicator.

## Final Notes

Discovery is a convenience built on a strict anchor. The configured issuer selects one document, and that document selects the endpoints. If any step in that chain uses untrusted input, the whole login flow inherits the weakness. Treat the metadata as reliable only after the issuer check, and keep the application's security policy independent of what the document advertises.

### Metadata Integrity and Parsing

A discovery document is JSON delivered over the network. Parse it with a standard library and reject malformed input. Do not use string search to extract an endpoint. A JSON parser handles escapes and duplicate keys correctly; string search does not.

Set a response size limit before parsing. A malicious or broken endpoint could return a very large document and consume application memory. A few hundred kilobytes is ample for normal metadata. Reject anything larger with a clear error.

Treat each endpoint value as a URL and validate its scheme and host. Outside the lab, require HTTPS. In a deployment behind a proxy, ensure certificate validation is enabled in the HTTP client. A client that disables validation to work around a certificate problem has removed the main defence against metadata substitution.

A redirect during the fetch deserves scrutiny. If the configured issuer redirects to a different host, the client should stop. An operator may have changed the provider address, and the configuration should be updated deliberately rather than following an implicit redirect.

### Caching Semantics

A cached discovery document is a snapshot of provider capability. It should carry the fetch time, the issuer, and the raw document. Store it in process memory or in a shared cache that only the application can write. A cache in a shared location with weak permissions becomes a substitution point.

When a refresh fails, decide whether to continue with a stale entry. A short grace period is reasonable for availability, but it must be bounded and logged. An indefinite fallback means the application may use endpoints that no longer exist, or keys from a provider that has changed.

Key selection interacts with discovery caching. The JWK Set address may change during a provider migration. A client that caches the old address indefinitely will reject new tokens. Monitor for unknown key identifiers and refresh the metadata as well as the key set when that happens.

### Multi-Issuer Configuration

A multi-tenant client keeps one configuration object per issuer. Each object includes the issuer string, client identifier, redirect address, discovery document, and JWK Set address. The request context chooses the object before any token is read.

A frequent bug is a cache keyed only by a time-to-live. The second tenant then receives the first tenant's document. Include the issuer in the key and assert on each use that the cached issuer matches the requested one.

When adding a tenant, verify the new metadata with the same checks as the first. Do not assume that all realms of one provider share the same endpoints or algorithms. A realm may disable a grant or use a different key type.

### Operational Review

At start-up, log the configured issuer and the discovered endpoint hostnames. This gives operators a quick way to confirm that the client is pointed at the intended provider. Do not log secrets or full tokens.

Add a health check that reports the last successful discovery fetch and the last failure. A client that has never fetched metadata is not ready to serve logins. A client whose last failure is recent may be running on a stale document.

Record the provider version in deployment notes. Discovery fields and capability names can change between releases. A review of the well-known document with the current version is more useful than an old copy stored in a ticket.

## Summary

Discovery publishes a provider's endpoints and capabilities at a well-known address derived from the issuer. Fetch it over HTTPS, verify that the metadata issuer matches configuration, require the endpoints your flow needs, and cache with a bounded lifetime. Use a maintained client library where possible. Advertised capabilities inform configuration; they do not replace your own algorithm and tenant policy.

## References

- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 8414: OAuth Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [openid-client documentation](https://github.com/panva/openid-client) — Panva. Accessed 2026-11-27.
