---
title: Authorization Server Metadata
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - metadata
  - discovery
  - rfc-8414
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 8414
  - RFC 9700
  - RFC 9207
---

# Authorization Server Metadata

> [!info]+ Key idea
>
> RFC 8414 defines a standard metadata document that tells clients where an authorization server's endpoints are and which features it supports. Clients must validate the issuer in that document before they trust any endpoint address in it.

> [!warning]+ Metadata is untrusted input
>
> A metadata document can be served by the wrong server or modified in transit. Always fetch it over HTTPS and compare its `issuer` value with the identifier you expected. A mismatch means the document must be discarded.

## Introduction

Early OAuth 2.0 deployments required developers to hardcode endpoint addresses. A client had to know the authorization endpoint, the token endpoint, and often the revocation and introspection endpoints. When a provider changed an address or added a feature, every client had to be updated.

RFC 8414 fixes this by defining a machine-readable metadata document. A client starts with an issuer identifier, builds a well-known URL, fetches the document, and reads the endpoint addresses and supported features. OpenID Connect has a similar mechanism called Discovery, described in [[06-Discovery-and-Dynamic-Registration]]. The OAuth metadata mechanism works for plain OAuth 2.0 and does not require OpenID Connect.

Metadata also helps security. A client can check which grant types and authentication methods the server supports before it sends a request. It can discover the issuer value used in authorization responses and compare it with the value in RFC 9207 responses.

## The discovery problem

Consider a client that supports several authorization servers. One is a corporate provider and one is a partner provider. The client needs to know which endpoints belong to which server. If a developer hardcodes them, a configuration change at either provider breaks the client.

The issuer identifier solves the naming problem. An issuer is an HTTPS URL that uniquely identifies an authorization server. It does not have to be the address of a web page, but it must be stable. The client is configured with this one value.

From the issuer, the client derives the metadata URL. RFC 8414 places the well-known path after the host. For an issuer of `https://auth.synthetic.example`, the metadata URL is `https://auth.synthetic.example/.well-known/oauth-authorization-server`. If the issuer includes a path component, the path is inserted before the well-known segment. A client must implement the construction exactly as the specification describes.

The well-known path is not a secret. It is a convention that lets a client find the document without prior configuration.

## Metadata fields

The following table lists commonly used fields from RFC 8414.

| Field | Meaning |
|---|---|
| `issuer` | Canonical identifier of the authorization server |
| `authorization_endpoint` | URL of the authorization endpoint |
| `token_endpoint` | URL of the token endpoint |
| `jwks_uri` | URL of the published signing keys |
| `registration_endpoint` | URL for dynamic client registration |
| `scopes_supported` | Scopes the server knows |
| `response_types_supported` | Response types the server supports |
| `response_modes_supported` | Response modes the server supports |
| `grant_types_supported` | Grant types the server supports |
| `token_endpoint_auth_methods_supported` | Client authentication methods |
| `revocation_endpoint` | URL for token revocation |
| `introspection_endpoint` | URL for token introspection |
| `code_challenge_methods_supported` | PKCE methods, expected to include `S256` |

A client should treat missing fields as unavailable features. A server that does not advertise `introspection_endpoint` may not support introspection. A server that does not list `S256` in its PKCE methods should be investigated before use.

> [!important]+ Advertisement is not enforcement
>
> A metadata field says what the server claims to support. It does not replace validation at the endpoints. A server may advertise a grant and later reject a request for that grant.

## Example metadata document

The following document is synthetic and uses a reserved domain.

```json
{
  "issuer": "https://auth.synthetic.example",
  "authorization_endpoint": "https://auth.synthetic.example/authorize",
  "token_endpoint": "https://auth.synthetic.example/token",
  "jwks_uri": "https://auth.synthetic.example/keys",
  "registration_endpoint": "https://auth.synthetic.example/register",
  "scopes_supported": ["photos.read", "photos.write", "metrics.read"],
  "response_types_supported": ["code"],
  "response_modes_supported": ["query"],
  "grant_types_supported": ["authorization_code", "refresh_token", "client_credentials"],
  "token_endpoint_auth_methods_supported": ["client_secret_basic", "tls_client_auth"],
  "revocation_endpoint": "https://auth.synthetic.example/revoke",
  "introspection_endpoint": "https://auth.synthetic.example/introspect",
  "code_challenge_methods_supported": ["S256"]
}
```

Purpose: show the shape of an RFC 8414 document and the fields a client reads.

Explanation: the response types list contains only `code`, which signals that the implicit grant is not supported. The grant types list includes code, refresh, and client credentials but not `password`. The PKCE methods list contains only `S256`. These are the choices expected under RFC 9700.

Expected use: a client fetches this document, checks the issuer, and stores the endpoint addresses for the lifetime of its configuration.

Limitations: this is an illustrative document, not captured output from a running server.

## Fetching metadata in Python

The example below fetches and validates a metadata document using the Python standard library.

```python
import json
import os
import urllib.error
import urllib.request

expected_issuer = os.environ["OAUTH_ISSUER"].rstrip("/")
url = expected_issuer + "/.well-known/oauth-authorization-server"

try:
    with urllib.request.urlopen(url, timeout=5) as response:
        metadata = json.load(response)
except urllib.error.URLError as exc:
    raise SystemExit("Metadata fetch failed: " + str(exc))

if metadata.get("issuer") != expected_issuer:
    raise SystemExit("Issuer mismatch; discard metadata")

required = ("authorization_endpoint", "token_endpoint", "jwks_uri")
missing = [field for field in required if not metadata.get(field)]
if missing:
    raise SystemExit("Missing fields: " + ", ".join(missing))

print("issuer:", metadata["issuer"])
print("token_endpoint:", metadata["token_endpoint"])
print("pkce methods:", metadata.get("code_challenge_methods_supported"))
```

Purpose: retrieve metadata and apply the issuer check before using any value.

Prerequisites: Python 3, network access to the lab server, and the `OAUTH_ISSUER` environment variable.

Dependencies: none beyond the Python standard library.

Explanation: the script builds the well-known URL from the expected issuer. It fetches JSON over HTTPS. It compares the returned `issuer` value with the expected value using exact string comparison. It checks that required endpoint fields exist before printing selected values.

Expected output format: three lines showing issuer, token endpoint, and advertised PKCE methods.

Error handling: a network failure raises `URLError`. An issuer mismatch stops processing. Missing required fields stop processing.

Security considerations: never fetch metadata over plain HTTP. Do not fall back to a different issuer when a mismatch occurs. Treat all returned URLs as untrusted until the issuer check passes.

Limitations: the example does not check that returned endpoints are on the same host as the issuer, which some deployments require as an extra control. It was not executed while writing this note, so no output is claimed.

## Caching and refresh

Fetching metadata on every request would add latency and create a denial-of-service path. Clients cache the document. A cache entry should include the issuer, the document, and a fetch timestamp.

A client can re-fetch periodically or when it encounters an unknown key identifier at the JWKS endpoint. A re-fetch must repeat the issuer check. A change in endpoint addresses should be treated as a configuration event, not silently accepted. A client that follows a moved endpoint without review could be redirected to an attacker.

Key rotation is a related concern. The `jwks_uri` points to a set of public keys. A resource server fetches it and caches it. When a token presents an unknown key identifier, the server re-fetches the set. [[26-Key-Rotation]] covers the OpenID Connect version.

## Comparison with OpenID Connect Discovery

OpenID Connect Discovery uses the path `/.well-known/openid-configuration`. Its document contains all the OAuth metadata fields and adds OpenID Connect fields such as `userinfo_endpoint`, `end_session_endpoint`, and `id_token_signing_alg_values_supported`.

A client that uses OpenID Connect can read the OIDC document instead of the plain OAuth document. A client that uses plain OAuth 2.0 should not assume the OIDC document exists. [[06-Discovery-and-Dynamic-Registration]] explains discovery in the identity domain.

Some providers publish both documents. They should be consistent. A mismatch between the two is a configuration error worth investigating.

## Multi-tenant environments

A single host may serve several authorization servers distinguished by a path. RFC 8414 handles this by inserting the path before the well-known segment. For an issuer of `https://id.synthetic.example/tenant-a`, the metadata URL is `https://id.synthetic.example/tenant-a/.well-known/oauth-authorization-server`.

This arrangement makes issuer validation even more important. A client that constructs the URL incorrectly may fetch the metadata for another tenant. The issuer check catches the mistake.

An alternative design gives each tenant a distinct host name. This avoids path construction issues but requires more certificate management. Either design is valid when implemented carefully.

## Security considerations

Metadata is a discovery aid, not a trust root. The trust root is the issuer value that the client was configured with out of band. Everything else is derived from that value and checked against it.

An attacker who can serve a metadata document for the expected host could point the client at malicious endpoints. TLS protects against this on a public network. On an internal network, certificate validation and DNS security matter just as much.

A client should not automatically register itself because a metadata document advertises a registration endpoint. Dynamic registration needs its own controls, as described in [[05-Consent-and-Client-Registration]].

A client should also verify that the advertised capabilities match its own policy. If the server does not advertise `S256` as a PKCE method, the client should refuse to proceed rather than guessing.

## Practical example: checking required capabilities

The following function checks that a metadata document supports the features a client needs.

```python
def check_capabilities(metadata):
    problems = []
    if "code" not in metadata.get("response_types_supported", []):
        problems.append("authorization code response type missing")
    methods = metadata.get("code_challenge_methods_supported", [])
    if "S256" not in methods:
        problems.append("S256 PKCE missing")
    grants = metadata.get("grant_types_supported", [])
    for grant in ("authorization_code", "refresh_token"):
        if grant not in grants:
            problems.append(grant + " missing")
    if "password" in grants:
        problems.append("deprecated password grant advertised")
    return problems
```

Purpose: turn metadata fields into a clear capability decision before a client starts a flow.

Prerequisites: a validated metadata dictionary from the earlier fetch.

Dependencies: none.

Explanation: the function builds a list of problems. It checks for the code response type, S256, the code and refresh grants, and the presence of the deprecated password grant. An empty list means the minimum policy is satisfied.

Expected output format: a list of strings. An empty list means success.

Error handling: missing fields are treated as empty lists and reported as problems.

Security considerations: this is a policy check, not a substitute for endpoint validation.

Limitations: the function does not check client authentication methods. It was not executed while writing this note, so no output is claimed.

## Field semantics in depth

Several metadata fields deserve closer attention because they are often misunderstood.

The `issuer` value is the canonical name of the server. It must be an HTTPS URL. It must not contain a query or fragment. A client compares this value exactly with the identifier it configured. A trailing slash is significant. A document whose issuer is `https://auth.synthetic.example/` does not match an expected value without the slash.

The `authorization_endpoint` and `token_endpoint` values are absolute URLs. A client should not attempt to derive one from the other. A provider may host them on different hosts for operational reasons. The client should also confirm that both use HTTPS.

The `jwks_uri` publishes signing keys. A resource server fetches it and caches it. The response is a JSON Web Key Set. Each key has an identifier, an algorithm, and public key material. A verifier selects the key whose identifier matches the token header.

The `grant_types_supported` field lists grant type values. A client should check that its intended grant appears. A server that omits the field does not necessarily forbid the grant, but a cautious client treats omission as lack of support.

The `code_challenge_methods_supported` field should contain `S256`. RFC 9700 requires authorization servers to support PKCE and forbids the plain method. A document that lists `plain` but not `S256` signals a server that needs upgrading.

## Issuer validation in practice

Issuer validation is the main defence against a malicious metadata document. The client begins with an issuer that was configured by an administrator or discovered through a trusted registration flow. It builds the metadata URL from that value. It fetches the document. It then checks that the document's issuer equals the configured value byte for byte.

If the check fails, the client must stop. It must not try a different URL from the document. It must not fall back to another server. A failure is a configuration problem that a human should investigate.

This rule is important in multi-tenant systems. A path-based tenant issuer can be constructed incorrectly. The issuer check is what catches the mistake before any token request is sent.

The same issuer value is used later in two places. The authorization response may carry an `iss` parameter under RFC 9207. A signed token carries an `iss` claim. Both should match the configured issuer. A client that checks metadata but skips these later checks leaves a gap.

## Metadata for multi-protocol servers

Many authorization servers support both OAuth 2.0 and OpenID Connect. They publish two metadata documents. The OAuth document lives at the well-known path defined by RFC 8414. The OIDC document lives at the path defined by OpenID Connect Discovery.

The two documents should agree on shared fields. A difference in token endpoint addresses is a configuration error. A difference in supported grant types may indicate that one document is stale.

A client that only needs OAuth 2.0 should use the OAuth document. Reading the OIDC document does not give the client identity features. Those require an OpenID Connect request with the `openid` scope and an ID token. See [[01-OpenID-Connect-Fundamentals]].

Some providers publish only the OIDC document. A client can read it as a convenience, but RFC 8414 is the standard for plain OAuth 2.0. A robust client tries the RFC 8414 path first.

## Security failure cases

Consider a client that fetches metadata from an attacker-controlled host because an administrator typed the wrong issuer. Without an issuer check, the client would send its authorization request to the attacker. The attacker could collect credentials or issue a code that the client later redeems at a token endpoint also controlled by the attacker.

Consider a second case. A valid metadata document is modified in transit to point the token endpoint at a malicious host. TLS prevents this on a public network. On an internal network with weak certificate validation, the change is possible. The client should validate certificates and should consider restricting endpoint hosts to the issuer host as an extra control.

A third case is a stale cached document. A provider migrates its token endpoint. The client keeps using the old address until its cache expires. The old address may be decommissioned or taken over. Re-fetching after a failure is reasonable, but the issuer check must be repeated every time.

## Operational guidance

Treat metadata as configuration. Store the issuer in a reviewed configuration file. Store the fetched document with a timestamp. Record which client version fetched it.

Alert on issuer mismatches. A mismatch is never a normal transient condition. It usually means a misconfiguration or an attack.

Do not expose a metadata fetch endpoint in your own application that accepts an arbitrary issuer from a request. That would turn the application into a proxy for an attacker's discovery document. Restrict issuers to an allow list.

## Review questions

1. Which value in a metadata document is the trust anchor?
2. What should a client do when the returned issuer differs from the expected issuer?
3. How does RFC 8414 handle an issuer that contains a path?
4. Which field tells a client which PKCE methods are supported?
5. Why should a client not automatically trust a registration endpoint found in metadata?

## Common mistakes

A common mistake is fetching metadata without checking the issuer. Another is caching the document forever, so a server migration breaks the client. A third is assuming that an advertised feature is enabled for this particular client.

A fourth mistake is building the well-known URL incorrectly for an issuer with a path. A fifth is trusting a metadata document fetched over plain HTTP.

## Synthetic case study: a wrong tenant issuer

A synthetic client is configured with the issuer `https://id.synthetic.example/tenant-a`. The developer builds the metadata URL incorrectly and fetches `https://id.synthetic.example/.well-known/oauth-authorization-server`, which belongs to another tenant.

The document is well-formed and contains valid endpoint addresses. Without an issuer check, the client would use those endpoints. With the check, the returned issuer reads `https://id.synthetic.example/tenant-b`. The client stops and reports a configuration error.

The developer fixes the path construction to `https://id.synthetic.example/tenant-a/.well-known/oauth-authorization-server`. The returned issuer now matches. The client proceeds to read the endpoints.

A second incident occurs when a stale cached document points to a decommissioned token endpoint. The client receives a connection error and re-fetches metadata. The issuer check runs again before the new endpoints are accepted.

## Security analysis with STRIDE

Spoofing. An attacker may serve a metadata document for the expected host. TLS and issuer validation address this.

Tampering. A document may be modified in transit. HTTPS protects it. A client must repeat all checks after a re-fetch.

Repudiation. Log metadata fetches with issuer, timestamp, and outcome. Do not log secrets.

Information disclosure. A document may advertise internal endpoints. Do not expose a client-side metadata proxy to arbitrary issuers.

Denial of service. A malicious issuer could return a huge document. Limit response size and timeouts.

Elevation of privilege. A client may use a registration endpoint found in metadata without approval. Require an initial access token.

## Operational runbook

Store the expected issuer in reviewed configuration. Build the well-known URL exactly as RFC 8414 specifies. Validate issuer equality on every fetch. Cache with a timestamp. Re-fetch on unknown key identifiers or connection failures. Alert on issuer mismatches. Restrict metadata proxies to an allow list.

## Review questions

1. What error did the incorrect path produce?
2. Why must the issuer check run after a re-fetch?
3. How can a metadata proxy become a vulnerability?
4. Which field advertises PKCE methods?
5. Why should a client not auto-register from metadata?

## Choosing between static and discovered configuration

A client can hardcode endpoint addresses or discover them. Discovery is valuable when a provider may change addresses or when a client supports many issuers. Static configuration is simpler and avoids a network request at startup.

A hybrid approach works well. Configure the issuer statically. Discover everything else. Cache the result. Re-fetch on failure. This keeps the trust anchor under human control while allowing the provider to change operational details.

A client that supports several issuers should keep a separate cache entry per issuer. A single global cache can mix endpoints from two servers. The issuer is part of the cache key.

A client should not fetch metadata from an issuer supplied by a user in a form. That would let the user point the client at an arbitrary server. Use an allow list of trusted issuers.

## Testing discovery

A lab test should cover the following cases.

- A valid document with a matching issuer is accepted.
- A document with a different issuer is rejected.
- A document fetched over plain HTTP is rejected.
- Missing required endpoints produce a clear error.
- An advertised PKCE method list without S256 is flagged.
- A path-based tenant issuer produces the correct well-known URL.
- Re-fetching after a connection failure repeats the issuer check.

Use a local authorization server and synthetic issuers. Never probe a production provider without permission. Description of expected output is illustrative unless the test was actually run.

## Review questions

1. Which value should be configured statically?
2. What belongs in a metadata cache key?
3. Why should a client avoid user-supplied issuers?
4. What should happen when S256 is missing from the advertised methods?
5. Why must a re-fetch repeat the issuer check?

## Metadata and client portability

A client that uses discovery can move between providers with a configuration change to the issuer. The rest of the endpoint addresses update automatically. This portability is useful in multi-cloud and partner integrations. It also means the client must verify that the new provider supports the required grants and PKCE methods before use.

## Metadata version awareness

A metadata document is a point-in-time snapshot. A provider may add endpoints or change supported features. A client that caches forever will not notice. A client that re-fetches on every start will notice but adds latency. A periodic refresh with an issuer check is a balanced approach.

## Summary

RFC 8414 provides a standard metadata document at a well-known path. Clients discover endpoints and capabilities from it. Always validate the issuer before using the document, cache it sensibly, and check that required features such as S256 PKCE are advertised.

## References

- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Response Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591) — IETF. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
