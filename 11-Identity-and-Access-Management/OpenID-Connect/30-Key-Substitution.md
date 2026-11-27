---
title: Key Substitution
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - jwks
  - attack
  - key-substitution
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7517
  - https://www.rfc-editor.org/rfc/rfc7515
  - https://openid.net/specs/openid-connect-discovery-1_0.html
---

# Key Substitution

> [!info]+ Key idea
>
> Key substitution attacks work by making a verifier use a key the attacker chose instead of the provider's published key. A relying party must take keys only from the fixed JWK Set address learned from discovery, ignore key material embedded in the token, and verify the signature with the selected key.

## Introduction

Signature verification answers the question: does this token match a key I trust? The answer is only useful if the key really comes from a trusted source. JOSE headers can carry key material or a key address, and a verifier that follows those hints may use a key supplied by the attacker. That is a key substitution attack.

This attack differs from algorithm confusion. Algorithm confusion changes how verification works, for example from RSA to HMAC. Key substitution leaves the algorithm alone but changes which key is used. Both attacks defeat signature verification, and both are prevented by treating the token as untrusted input.

The relevant JOSE header parameters are `jwk`, which embeds a JSON Web Key; `jku`, which supplies a URL for a JWK Set; and `x5u` and `x5c`, which supply an X.509 certificate URL or chain. These parameters are legitimate in some JOSE use cases. In OpenID Connect they are dangerous because the relying party already has an authoritative key source.

## The Trust Anchor

OpenID Connect Discovery publishes `jwks_uri`, the address of the provider's public keys. The relying party learns that address from a discovery document fetched at a URL derived from a configured issuer. That chain of configuration is the trust anchor.

The relying party must fetch keys only from that address. It must use HTTPS with normal certificate validation, and it must not follow a different address supplied in a token. If the JWK Set document changes during rotation, the contents change but the address stays the same. This stability is what makes the model work.

A useful rule is that the token may select a candidate key by identifier, but it may never supply the key itself. The identifier is a lookup hint into a locally trusted collection. The key must come from that collection.

## Attack Variants

### Embedded JWK

The attacker generates their own RSA key pair, embeds the public half in the `jwk` header of a token, signs the token with their private key, and sends it to the relying party. A verifier that reads `jwk` from the header and uses it will validate the signature perfectly. The attacker can then choose any issuer, subject, and audience values they like, although they still need to pass those checks.

The forged token has a valid signature. The only thing wrong is that the key came from the attacker rather than from the expected provider. A verifier that ignores the embedded key and uses its cached JWK Set will find no matching identifier and reject the token.

### JKU URL Injection

Instead of embedding a key, the attacker puts a URL in the `jku` header pointing to a JWK Set they host. A verifier that fetches that URL will obtain the attacker's key and accept the forged token. Fetching arbitrary URLs from a token also creates a server-side request forgery risk, because the URL may point to internal services. See `07-Web-Security/` notes on server-side request forgery for the broader topic.

The defence is the same: ignore `jku` entirely. The relying party already knows the only address it should use.

### X.509 Header Injection

The `x5u` header points to a certificate chain and `x5c` embeds one. A verifier that trusts these values without checking whether the certificate is issued by an expected authority can be induced to use an attacker's public key. Some libraries also require a certificate thumbprint allow-list. If your provider does not use X.509 headers, reject tokens that contain them.

### JWKS Document Poisoning

A different attack targets the JWK Set itself. If an attacker can write to the provider's key publication path, they may add their own key to the document. Tokens signed with that key will then verify. This is an operational compromise rather than a protocol trick, and it is prevented by access control on the publication path and by monitoring changes to the document.

### Key Identifier Collisions

If two keys share the same `kid`, a verifier that selects by identifier alone may choose the wrong one. A provider must keep identifiers unique within a JWK Set. A relying party should treat a duplicate identifier as an error and reject the document rather than guessing.

## Attack Diagram

The diagram below contrasts the attack path with the safe path.

```mermaid
flowchart TD
  A["Attacker generates own key pair"] --> B["Embeds public key in jwk header"]
  B --> C["Signs forged token with own private key"]
  C --> D["Vulnerable verifier uses embedded key"]
  D --> E["Forged token accepted"]
  F["Safe verifier ignores jwk header"] --> G["Looks up kid in trusted JWK Set"]
  G --> H["No matching key so token rejected"]
```

The forged token passes a signature check in the vulnerable path because the attacker controls both the key and the signature. The safe path never consults the attacker's key.

## Defensive Controls

- Ignore `jwk`, `jku`, `x5u`, and `x5c` headers unless a specific deployment profile requires them.
- Fetch keys only from the `jwks_uri` value in verified discovery metadata.
- Use HTTPS and normal certificate validation for every key fetch.
- Filter keys by `use`, `alg`, and key type before verification.
- Treat duplicate key identifiers as an error.
- Do not follow redirects to a different host during a key fetch, or restrict them explicitly.
- Pin key thumbprints for high-value deployments where the provider publishes them.
- Reject tokens whose header contains critical parameters your application does not handle.

These controls belong in the application layer. A library may ignore embedded keys by default, but verify that behaviour with a test rather than assuming it.

## Practical Code

### Python: Rejecting Embedded Key Material

Purpose: verify a token only with keys from the fixed JWK Set and reject header-supplied keys. Prerequisites: Python 3.9 or later. Dependencies: `PyJWT`, `requests`. Installation: `python -m pip install PyJWT requests`. Expected values are environment variables.

```python
import os
import jwt
import requests

FORBIDDEN_HEADERS = {"jwk", "jku", "x5u", "x5c"}
ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
TOKEN = os.environ["OIDC_ID_TOKEN"]

meta = requests.get(
    ISSUER.rstrip("/") + "/.well-known/openid-configuration", timeout=10
).json()
if meta.get("issuer") != ISSUER:
    raise ValueError("Discovery issuer mismatch")

header = jwt.get_unverified_header(TOKEN)
found = FORBIDDEN_HEADERS.intersection(header.keys())
if found:
    raise ValueError("Forbidden key headers: " + ", ".join(sorted(found)))

keys = requests.get(meta["jwks_uri"], timeout=10).json()["keys"]
ids = [k.get("kid") for k in keys]
if len(ids) != len(set(ids)):
    raise ValueError("Duplicate key identifiers in JWK Set")

candidates = [
    k for k in keys
    if k.get("kid") == header.get("kid")
    and k.get("use") == "sig"
    and k.get("kty") == "RSA"
    and k.get("alg") in (None, "RS256")
]
if len(candidates) != 1:
    raise ValueError("Expected exactly one signing key")

key = jwt.algorithms.RSAAlgorithm.from_jwk(candidates[0])
claims = jwt.decode(
    TOKEN,
    key,
    algorithms=["RS256"],
    issuer=ISSUER,
    audience=CLIENT_ID,
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
print(claims["sub"])
```

Expected output is the synthetic subject value. A token with an embedded `jwk` produces a `ValueError` naming the forbidden header. A forged token with an unknown `kid` produces the candidate error. Error handling: network failures raise `requests` exceptions. Security considerations: the header is inspected only to detect forbidden parameters and to find a candidate identifier; it never supplies key material. Limitations: certificate based providers need a different, explicitly configured path. Testing: craft the lab token below and confirm rejection.

### Node.js with jose

Purpose: use a fixed remote key set and confirm that embedded keys are ignored. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, decodeProtectedHeader, jwtVerify } from "jose";

const token = process.env.OIDC_ID_TOKEN;
const header = decodeProtectedHeader(token);
const forbidden = ["jwk", "jku", "x5u", "x5c"].filter((k) => k in header);
if (forbidden.length > 0) {
  throw new Error("Forbidden key headers: " + forbidden.join(", "));
}

const JWKS = createRemoteJWKSet(new URL(process.env.OIDC_JWKS_URI));
const { payload } = await jwtVerify(token, JWKS, {
  issuer: process.env.OIDC_ISSUER,
  audience: process.env.OIDC_CLIENT_ID,
  algorithms: ["RS256"],
  requiredClaims: ["iss", "sub", "aud", "exp", "iat"],
});
console.log(payload.sub);
```

`createRemoteJWKSet` resolves keys from the fixed address and does not use headers from the token. Expected output is the subject value. A thrown error means verification failed. Testing mirrors the Python case.

## Lab Demonstration

Purpose: construct a token with an embedded attacker key and observe rejection. Prerequisites: Python 3.9 or later and `PyJWT`. Use synthetic keys only.

```python
import time
import jwt
from cryptography.hazmat.primitives.asymmetric import rsa

attacker_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_jwk = jwt.algorithms.RSAAlgorithm.to_jwk(attacker_key.public_key())
claims = {
    "iss": "http://localhost:8080/realms/synthetic",
    "sub": "attacker-test",
    "aud": "synthetic-client",
    "iat": int(time.time()),
    "exp": int(time.time()) + 300,
}
forged = jwt.encode(
    claims,
    attacker_key,
    algorithm="RS256",
    headers={"jwk": __import__("json").loads(public_jwk), "kid": "attacker-key"},
)
print(jwt.get_unverified_header(forged)["jwk"]["kid"])
```

Expected output is the attacker's key identifier from the embedded header. The dependency `cryptography` is installed with `python -m pip install cryptography`. Error handling: if the library rejects a dictionary in the header, encode the JWK as a JSON string for the demonstration; the goal is only to show that such headers exist.

Security considerations: the attacker key is generated locally and must be deleted after the lab. Limitations: the demonstration shows header construction, not a successful attack; the safe code above must reject the token. Testing: pass `forged` to the safe verification function and confirm a `ValueError`.

## Multi-Tenant Key Sets

A provider with several tenants must publish a separate JWK Set for each one, addressed by a tenant specific discovery document. A relying party must never merge these sets into one collection. If it does, a token from tenant B can be verified with tenant B's key while the issuer claim says tenant A, provided an attacker can find a key identifier collision or the application selects keys without checking the issuer first.

The correct order is to select the tenant configuration from trusted request context, fetch that tenant's JWK Set from its own address, then verify. After verification, compare the issuer claim with that tenant's configured issuer. [[28-Issuer-and-Audience-Validation]] explains why the configuration must not be selected from the token.

## JWK Structure Recap and Filtering

A JSON Web Key describes one key. The `kty` member gives the family: `RSA`, `EC`, or `oct`. The `use` member says whether the key is for signatures or encryption. The `alg` member names a specific algorithm. A JWK Set is a document with a `keys` array containing one or more of these objects.

Filtering is a small but important step. A relying party that verifies ID tokens should consider only keys whose `use` is `sig`, whose `alg` is either absent or equal to the configured algorithm, and whose `kty` matches that algorithm. An encryption key left in the collection might otherwise be misinterpreted by a permissive routine.

The `kid` member is chosen by the issuer and has no standard format. It may be a number written as a string, a date, or a random value. Do not parse it. Use it only as an exact lookup key. A duplicate value is an error, because the verifier cannot know which key the issuer intended.

A JWK may also carry `key_ops`, a list of permitted operations. If the provider publishes it, a verifier can check that `verify` is present. This is an extra consistency check, not a substitute for signature verification.

## The Server-Side Request Forgery Angle

A `jku` header that points to an external address is more than a key substitution problem. A verifier that fetches it performs a network request to a destination chosen by the attacker. If the verifier runs inside a network with access to internal services, that request may reach resources that should not be exposed. This class of vulnerability is called server-side request forgery, and it is covered in the web security domain at `07-Web-Security/`.

The safest fix is to remove the behaviour. The relying party has no need to fetch anything from a token. If a deployment genuinely requires X.509 header support, the fetcher should restrict destinations to an explicit allow-list, disable redirects to other hosts, set a short timeout, and validate the certificate chain. Those controls reduce but do not eliminate the risk, so they belong only in a deployment that has reviewed the requirement.

Logging is also important. A request to an unexpected key URL is a strong indicator of an attack. Record the attempted header value without attempting the fetch, and alert on it.

## Detection and Monitoring

Key substitution attempts produce recognisable signals. A token with an embedded `jwk` is suspicious. A token with `jku`, `x5u`, or `x5c` is suspicious unless your provider explicitly uses those headers. A token with a `kid` that does not appear in the JWK Set is suspicious, although it may also indicate ordinary rotation.

Add counters for each category. Compare the rate of unknown identifiers before and after a rotation to distinguish normal behaviour from probing. A single embedded key header is likely an active test; block the request and keep the log entry for investigation.

Monitor the JWK Set document itself. Record a hash of the document at each fetch and alert when it changes outside a planned rotation. A change that introduces a new key without a corresponding announcement from the provider deserves review.

## Reviewing Library Behaviour

Maintained libraries generally ignore token-supplied key headers when the caller supplies a fixed key set or a remote key set created from a configured URL. Verify this rather than assuming it. Write a test that adds a `jwk` header to a token signed with an attacker key and confirm that verification fails. Repeat with `jku`, `x5u`, and `x5c`.

Some libraries expose a low-level function that parses a token and returns the embedded key. That function is useful for diagnostics but dangerous in application code. Keep it out of the login path. A practical code review technique is to search for the names of those functions and confirm that every call is in a debugging module.

When using `createRemoteJWKSet` in the Node.js `jose` library, the key source is fixed at construction time from configuration. That design removes the token as a key source by construction. PyJWT requires the caller to pass a key object, which also removes token control if the application selects that object from its cached JWK Set.

## Thumbprint Pinning

RFC 7638 defines a thumbprint, a hash over the essential parameters of a JWK. A thumbprint stays the same when a key moves between systems that assign different identifiers. Some high-value deployments pin one or more thumbprints in configuration, so that a key is accepted only if both its identifier and thumbprint match.

Pinning adds a strong check but creates operational work. Rotation requires updating the pin at the same time as the key is published. If the pin is updated too early, tokens signed with the new key are rejected; too late, and tokens signed with the old key fail. Use the same overlap discipline as for key rotation, and store the pin in the same trusted configuration as the issuer.

Pinning does not replace signature verification. It is an additional constraint on which keys may be considered. A verifier that pins a thumbprint but skips the signature check is still vulnerable to a forged token that embeds the pinned public key.

## Inspecting a Lab JWK Set

Purpose: review the structure of a real JWK Set from the local provider and confirm that it contains only public signing keys. Prerequisites: a running local provider and the `curl` and `jq` tools. No credentials are placed in the command.

```bash
curl -fsS "$OIDC_JWKS_URI" | jq '[.keys[] | {
  kid: .kid,
  kty: .kty,
  use: .use,
  alg: .alg,
  has_private_material: (.d != null or .p != null or .k != null)
}]'
```

Expected output format is a JSON array of objects with the five listed members. For a correctly configured provider, `has_private_material` is `false` for every entry and the key type matches the configured algorithm. Error handling: a connection error means the provider is not running; an empty array means the realm has no published keys.

Security considerations: a `true` value for private material is a serious finding. It means the publication endpoint exposes key material that should remain secret. Rotate the key immediately and review access to the endpoint. Limitations: the check inspects presence, not correctness; a private value could be stored under an unexpected member name. Use a dedicated key audit tool for a thorough review.

## Relationship to Algorithm Confusion

Key substitution and algorithm confusion are complementary attacks. In algorithm confusion the attacker changes the algorithm so that a public key can be used as a shared secret. In key substitution the attacker changes the key source so that their own key is used under the expected algorithm. A verifier must defend against both.

The two defences are independent. Fixing the algorithm allow-list does not stop an attacker who supplies their own RSA key under RS256. Fixing the key source does not stop an attacker who flips RS256 to HS256 and uses the published public key as an HMAC secret. The complete validation sequence in [[27-ID-Token-Validation-Steps]] applies both controls in the same call, which reduces the chance that one is forgotten.

A review that covers only signature verification options is incomplete. Check the key source, the key filtering, the algorithm allow-list, and the rejection of header supplied key material together. Then test with the forged tokens from [[29-Signature-and-Algorithm-Confusion]] and this note.

## Client Platform Considerations

Native and mobile applications sometimes validate ID tokens locally instead of sending them to a server. The same rules apply. The application must ship or fetch the provider's JWK Set from a trusted address, ignore embedded key material, and pin the algorithm. A mobile application that bundles a static copy of the JWK Set must handle rotation by refreshing at a bounded interval and must fail closed if no key matches.

Browser based single-page applications face a different constraint. A secret cannot be kept in a browser, so HMAC verification is not appropriate. Use an asymmetric algorithm, keep the key set fetched from the configured address, and prefer a backend session where possible. The OAuth 2.0 guidance in RFC 9700 requires public clients to use PKCE, which complements but does not replace signature verification.

A shared verification library used by several clients is a good way to keep these rules consistent. Put the algorithm allow-list, key filtering, and header rejection in one place, then test that place once. Individual applications should only supply their expected issuer and client identifier.

## Common Mistakes

The first mistake is using `jwk` from the header as the verification key. The second is fetching `jku` from the token. The third is treating `kid` as proof of key identity instead of a lookup hint. The fourth is merging JWK Sets from several tenants or issuers.

The fifth mistake is accepting a duplicate key identifier. The sixth is disabling certificate validation during a key fetch to work around a lab certificate. The seventh is allowing redirects to arbitrary hosts. Each mistake hands the attacker a way to choose the verification key.

### Reviewing a Real Configuration

A review starts at the verification call. Find every place a token is verified and list the key source and algorithm list for each. Any call that uses a key from the token, or that omits the algorithm list, is a finding. Any call that reads `jwk`, `jku`, `x5u`, or `x5c` from a header deserves immediate scrutiny.

Next, find the discovery client and confirm the JWK address comes from the verified metadata. Confirm that the metadata issuer is compared with configuration. Confirm that a multi-tenant application selects the issuer from request context, not from the token.

Then inspect the key document. Confirm it contains public keys only, that identifiers are unique, and that signing keys are separate from encryption keys. A key with both a signature and encryption use should be treated as a configuration error.

### Lab Evidence

All examples in this note use synthetic keys generated locally. No live provider was contacted while writing it, and the code is `NOT_TESTED`. Record the observed rejection reasons and the provider version in the lab report. Do not paste private key material or raw tokens into the report.

### Residual Risk

Even with a fixed key source, an attacker who compromises the provider's key publication path can add a key and sign tokens. That is an operational compromise, not a protocol trick. Restrict write access to the publication path, monitor changes to the JWK document, and pin key thumbprints for high-value deployments.

A second residual risk is a client that trusts a cached document indefinitely. Rotation then breaks verification or, worse, a stale key may continue to be accepted after it should have been retired. Bound the cache lifetime and monitor unknown key identifiers.

## Summary

Key substitution makes a verifier use an attacker supplied key. The defences are a fixed key source from discovery, ignoring all key material and key URLs in the token, filtering keys by identifier, use, algorithm, and type, and keeping JWK Sets separate between tenants. Verify with a synthetic token that embeds an attacker key and confirm that your code rejects it. The signature is trustworthy only when the key is.

## References

- [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — IETF. Accessed 2026-11-27.
- [RFC 7515: JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — IETF. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
