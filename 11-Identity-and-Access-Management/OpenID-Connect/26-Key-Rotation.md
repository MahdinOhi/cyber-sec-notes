---
title: Key Rotation
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - jwks
  - keys
  - operations
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-discovery-1_0.html
  - https://www.rfc-editor.org/rfc/rfc7517
  - https://www.rfc-editor.org/rfc/rfc7518
---

# Key Rotation

> [!info]+ Key idea
>
> A provider rotates signing keys by publishing a new key next to the old one, signing new tokens with the new key, and keeping the old key until every token signed with it has expired. Relying parties cache keys but must refresh their cache when they see an unknown key identifier, with throttling to prevent denial of service.

## Introduction

An OpenID Connect provider signs ID tokens with a private key. Relying parties verify those signatures with the matching public key published at the JWK Set address. Key rotation is the controlled replacement of one signing key with another. It is a normal operational activity, not an emergency, but a broken rotation can sign users out of every application at once.

Rotation is needed for several reasons. A key may reach the end of its planned lifetime. An algorithm or key size may become too weak. A member of staff with access to the key may leave. A key may be suspected of compromise. In each case the provider must stop signing with the old key and start signing with a new one without interrupting valid sessions.

This note explains the mechanics of rotation, the obligations of both sides, and the failure modes that appear in real deployments. It builds on [[22-JWS-and-JWE]] for signature mechanics and [[08-JWKS-Endpoint]] for the endpoint itself.

## The Building Blocks

### Key Identifiers

A JSON Web Key contains a `kid` member, which is a string chosen by the issuer to identify the key. The provider copies that value into the `alg` header of each token as the `kid` header parameter. A relying party reads the header, finds the key with that identifier in its cached JWK Set, and uses it for verification.

The `kid` is a hint, not proof of identity. The relying party must still perform the full signature check with the selected key. It must also confirm that the selected key is appropriate for the expected algorithm, for example by checking that its `use` is `sig` and that its `alg` matches the configured allow-list. [[30-Key-Substitution]] explains what happens when a verifier trusts a key purely because an identifier matches.

### The JWK Set

A JWK Set is a JSON object with a `keys` array. During rotation the array holds at least two public keys: the outgoing key and the incoming key. The provider signs new tokens with the incoming key. Tokens already issued with the outgoing key remain verifiable until they expire.

A key can carry additional metadata. The `use` member distinguishes signing from encryption. The `key_ops` member lists allowed operations. The `alg` member names the intended algorithm. Filtering on these members prevents a relying party from accidentally using an encryption key to verify a signature.

### Discovery

OpenID Connect Discovery publishes `jwks_uri`, the fixed HTTPS address of the JWK Set. A relying party reads that address from the discovery document and never accepts a key source supplied by a token. The fixed address is the anchor that makes rotation safe: the provider can change the contents of the document at that address, but the address itself does not change during ordinary rotation.

## The Rotation Timeline

A safe rotation follows an overlapping timeline. The provider first generates a new key pair and publishes the public half in its JWK Set alongside the old public key. At this stage it still signs with the old key. Relying parties that refresh their cache learn about the new key without any pressure.

Next the provider switches signing to the new key. Tokens issued before the switch carry the old `kid` and remain valid. Tokens issued after the switch carry the new `kid`. Relying parties that have not refreshed their cache will see an unknown identifier and must trigger a refresh.

Finally, after every token signed with the old key has expired, the provider removes the old public key from the JWK Set. The waiting period must exceed the maximum ID token lifetime plus clock leeway. If the provider also signs logout tokens or request objects with the same key, their lifetimes must be considered too.

The diagram below shows this sequence.

```mermaid
flowchart TD
  A["Generate new key pair"] --> B["Publish new public key beside old key"]
  B --> C["Wait for caches to refresh"]
  C --> D["Switch signing to new key"]
  D --> E["New tokens carry new kid"]
  E --> F["Old tokens still verify with old key"]
  F --> G["Wait until old tokens expire"]
  G --> H["Remove old public key"]
```

The important property is overlap. If the provider removes the old key before old tokens expire, valid tokens suddenly fail verification. If it publishes the new key only at the moment of switching, every relying party experiences a burst of unknown-key errors.

## Refresh Strategies

### Cache and Refresh on Demand

The most common client strategy caches the JWK Set in memory with a time-to-live value, such as fifteen minutes. When a token presents a `kid` that is not in the cache, the client refetches the document once and retries verification. To stop an attacker from forcing endless network requests with random identifiers, the client records the time of the last refresh and refuses to refresh again within a short cooldown window.

Maintained libraries implement this pattern. The Node.js `jose` function `createRemoteJWKSet` accepts a `cooldownDuration` option. PyJWT offers `PyJWKClient`, which caches keys and can be told to refresh. Use these facilities instead of writing your own fetch logic.

### Scheduled Refresh

Some clients refresh the JWK Set on a timer instead of on demand. This works when the timer is shorter than the overlap window and when the client can tolerate a brief period of unknown-key errors during an emergency rotation. A timer alone is fragile; combine it with on-demand refresh.

### Emergency Rotation

If a signing key is suspected of compromise, the provider may need to remove it immediately. That action invalidates every token signed with it, which is the correct trade-off when an attacker can mint tokens with the stolen private key. Relying parties should expect a spike of failures and handle it by invalidating local sessions and forcing new logins. An emergency rotation is not a rollback target; the old key must not be restored.

## Operational Runbook for a Local Provider

Purpose: practise rotation without touching a production system. Prerequisites: a local Keycloak instance in Docker and a synthetic realm. Dependencies: Docker and the `jq` tool. Secrets and admin credentials are read from environment variables, never written into the compose file.

Start the provider with credentials supplied at run time.

```bash
docker run -d --name oidc-lab \
  -p 8080:8080 \
  -e KEYCLOAK_ADMIN="$KC_ADMIN" \
  -e KEYCLOAK_ADMIN_PASSWORD="$KC_ADMIN_PASSWORD" \
  quay.io/keycloak/keycloak:latest start-dev
```

The environment variables `KC_ADMIN` and `KC_ADMIN_PASSWORD` are set in the shell before the command runs. The container uses a development configuration suitable only for an isolated lab.

In the realm settings, create a new RSA signing key, publish it, and set it as the active key. The provider keeps the old key available. Fetch the JWK Set and confirm that two signing keys are present.

```bash
curl -fsS http://localhost:8080/realms/synthetic/protocol/openid-connect/certs \
  | jq '[.keys[] | select(.use == "sig") | .kid]'
```

Expected output format is a JSON array with two key identifiers. If only one appears, the new key was not published. Sign in as the synthetic user `alice-test`, inspect the ID token header, and confirm that the new `kid` is present. Then validate an old token issued before the switch and confirm that it still verifies.

Error handling: a connection error means the container is not ready. A one-element array means the publication step failed. Security considerations: the lab key material stays inside the container; do not export private keys. Limitations: Keycloak user interfaces change between releases, so the exact menu names may differ. Treat the commands as illustrative and confirm against the version you run.

## Client-Side Code

### Python: Refreshing on an Unknown Key

Purpose: verify a token while handling an unfamiliar key identifier. Prerequisites: Python 3.9 or later. Dependencies: `PyJWT` and `requests`. Installation: `python -m pip install PyJWT requests`.

```python
import os
import time
import jwt
import requests

issuer = os.environ["OIDC_ISSUER"]
jwks_uri = os.environ["OIDC_JWKS_URI"]
client_id = os.environ["OIDC_CLIENT_ID"]
token = os.environ["OIDC_ID_TOKEN"]

last_refresh = 0

def fresh_jwks(force=False):
    global last_refresh
    if not force and time.time() - last_refresh < 60:
        return cached["jwks"]
    cached["jwks"] = requests.get(jwks_uri, timeout=10).json()
    last_refresh = time.time()
    return cached["jwks"]

cached = {"jwks": fresh_jwks(force=True)}

def verify(force_refresh=False):
    jwks = fresh_jwks(force_refresh)
    kid = jwt.get_unverified_header(token).get("kid")
    match = next((k for k in jwks["keys"] if k.get("kid") == kid), None)
    if match is None:
        if force_refresh:
            raise ValueError("Unknown kid after refresh")
        return verify(force_refresh=True)
    key = jwt.algorithms.RSAAlgorithm.from_jwk(match)
    return jwt.decode(
        token, key, algorithms=["RS256"],
        issuer=issuer, audience=client_id,
        options={"require": ["iss", "sub", "aud", "exp", "iat"]},
    )

print(verify()["sub"])
```

The helper refreshes the JWK Set at most once per minute. The `verify` function retries once with a forced refresh when the identifier is unknown. Expected output is the synthetic subject value. A `ValueError` means the key is genuinely absent; an expired token raises `ExpiredSignatureError`.

Security considerations: read the unverified header only to select a candidate key; never use its `alg` value as a trust decision. Maintain the explicit algorithm allow-list. Limitations: this example does not validate `use` or `alg` on the key. Add those filters in production. Testing: rotate the lab key, then validate an old token and a new token in sequence; both should succeed during the overlap window.

### Node.js with jose

Purpose: use the built-in caching and cooldown behaviour of a maintained library. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(
  new URL(process.env.OIDC_JWKS_URI),
  { cooldownDuration: 30000 }
);
const { payload } = await jwtVerify(process.env.OIDC_ID_TOKEN, JWKS, {
  issuer: process.env.OIDC_ISSUER,
  audience: process.env.OIDC_CLIENT_ID,
  algorithms: ["RS256"],
});
console.log(payload.sub);
```

`createRemoteJWKSet` fetches, caches, and refreshes keys automatically. The cooldown limits how often an unknown identifier may trigger a fetch. Expected output is the subject value. A thrown key error indicates that no published key could verify the token. Testing: rotate the lab key and confirm that a new token succeeds without restarting the application.

## Why Old Keys Must Remain Published

A signature is verified against the public key that matches the private key used at signing time. Removing that public key from the JWK Set does not change the signature and does not make the token expired. It simply makes verification impossible for every client that has not cached the key. The token is still cryptographically sound; the relying party has lost the means to check it.

This is why the overlap period is measured from the last token signed with the old key, not from the moment the new key becomes active. Consider a token with a fifteen-minute lifetime issued one second before the switch. It remains acceptable for almost fifteen more minutes. If the old key disappears at the switch, that token is rejected even though every claim is valid. Multiplying this by thousands of active users produces a sign-in failure across the whole estate.

Providers that sign more than ID tokens must take a wider view. A single key may also sign logout tokens, request objects, and client assertions. Each of those artefacts has its own lifetime. The removal time must exceed the longest lifetime of anything signed with the old key, plus leeway for clock differences. Document the calculation in the rotation runbook so that an operator does not have to reconstruct it under pressure.

## Key Lifetime Policy

A written policy makes rotation predictable. It states how long a key is used for signing, how long its public half remains published, and who is authorised to perform an emergency rotation. The following table gives example values for a lab and an enterprise deployment.

| Parameter | Local lab | Enterprise example |
|---|---|---|
| Active signing period | Days or weeks | Thirty to ninety days |
| Overlap or publication period | Token lifetime plus minutes | Longest token lifetime plus a safety margin |
| Maximum cached JWK Set age | One minute | Fifteen minutes |
| Unknown-key refresh cooldown | Ten seconds | Thirty seconds |
| Emergency removal | Immediate | Immediate with incident record |

Shorter active periods reduce the value of a leaked key but increase operational work. Longer periods reduce work but widen the impact of a compromise. Choose values that the team can actually sustain; a rotation policy that nobody follows is worse than a conservative one that is automated.

Automation helps. A provider that can generate, publish, activate, and retire keys through an API makes rotation a routine task. A provider that requires manual steps in a console tends to accumulate old keys, which weakens the security benefit.

## Cache Design in Depth

A relying party caches the JWK Set to avoid a network call on every login. The cache must be bounded in time and in size. An unbounded cache of keys seen from various documents can grow without limit and become a memory problem. Keep only keys from the fixed discovery address, and discard entries that are no longer published after a refresh.

Cache refresh has two triggers. The first is time expiry. The second is an unknown key identifier presented by a valid-looking token. The second trigger needs throttling, because an attacker can send many tokens with random identifiers and force the client to fetch the remote document repeatedly. A cooldown of thirty seconds is a common compromise. If the key is genuinely new and the cooldown blocks a refresh, verification fails closed and the user retries; that is preferable to being used for denial of service.

Some libraries separate the cache from the key selection logic. Read the documentation of your library to learn whether it caches the whole document, individual keys, or both. Confirm how it treats a token whose `kid` is absent. A token without a key identifier can still be verified by trying every published key, but a client that allows this should cap the number of attempts.

## Monitoring and Alerting

Rotation should be visible in logs. Record the key identifier used for each successful verification and count verifications that fail because the identifier is unknown. A sudden rise in unknown-key failures usually means the provider switched keys before clients refreshed. A sustained rise after the overlap window means a client is using a stale cache or a wrong issuer.

Alert on the following conditions: a key identifier that has never been seen, a verification failure rate above a baseline, a JWK Set fetch that fails, and a key whose published lifetime exceeds the policy. Do not log key material or token values with these events. The identifier and the issuer string are enough for diagnosis.

During a planned rotation, watch the failure counter for at least one full token lifetime. If it does not return to baseline, one or more clients are not refreshing. Contact those client owners before removing the old key. This operational discipline is as important as the cryptographic design.

## Lab Verification Checklist

Use the local provider to confirm each property before a production rotation. First, publish the new key and verify that the JWK Set contains both identifiers. Second, confirm that a token issued before the switch still verifies. Third, confirm that a token issued after the switch verifies without restarting the client. Fourth, simulate a stale cache by pinning the old document and confirm that the client refreshes on an unknown identifier. Fifth, remove the old key after the overlap and confirm that the old token is now rejected. Sixth, confirm that logs show the key identifiers throughout.

Each step uses synthetic identities, so a failure has no real-world impact. Record the observations in the lab report with the provider version, because key management interfaces change between releases.

## Key Types and Rotation Choices

Rotation works the same way for every signing algorithm, but the key material differs. An RSA key pair uses a modulus and exponent in its public JWK. An elliptic curve key pair uses a curve name and two coordinates. A symmetric key uses a single secret value and must never appear in a published JWK Set. Because a symmetric key would have to be shared with every relying party, rotation would require distributing a new secret to each one; that is one reason asymmetric signing is preferred for OpenID Connect.

When moving from one algorithm to another, publish both key types during the overlap. The `alg` header of each token tells the verifier which algorithm was used, and the JWK Set can contain keys for several algorithms at once. Configure the allow-list to accept both during the migration, then narrow it to the new algorithm when every token signed with the old one has expired. Reject any token whose algorithm is not on the list, even if a matching key exists.

RFC 7638 defines a thumbprint that hashes the essential key parameters. A thumbprint can serve as a stable identity for a key across systems that assign different `kid` values. Some deployments pin a thumbprint in configuration as an extra check. If you use that approach, remember that rotation changes the thumbprint, so the configuration must be updated as part of the runbook.

## Trust Boundaries During Rotation

Rotation touches several trust boundaries. The provider's private key lives inside its protected boundary and should be usable only through a signing interface. The JWK Set crosses from the provider to the network and must be fetched over HTTPS with certificate validation enabled. The relying party's cache lives inside the application boundary and must not be writable by untrusted input. The token crosses the browser and must be treated as hostile until verification succeeds.

A useful way to review a rotation design is to ask what happens if each boundary fails. If the JWK Set is served over plain HTTP, an on-path attacker can substitute a key and mint tokens. If the cache accepts keys from a token header, an attacker can supply their own key. If the signing interface is exposed through an API, an attacker with network access can create tokens. Each of these is a design flaw that rotation does not fix; it merely makes the flaw more visible.

## Failure Modes

The most common failure is a stale cache combined with no on-demand refresh. Every token signed with the new key fails until the cache expires. The second is removing the old key too early, which breaks tokens that are still within their lifetime. The third is reusing a `kid` for a different key, which makes caching ambiguous. Key identifiers must be unique for the lifetime of the cache.

A fourth failure is publishing a private key by mistake. If that happens, treat it as a compromise: rotate immediately, remove the leaked key, and review access to the publication path. A fifth failure is fetching keys from a URL supplied in the token header, which enables substitution attacks.

A sixth failure is an issuer that signs with a key whose public half is not yet published. Clients see an unknown identifier and, if their cooldown blocks a refresh, reject valid tokens. Publish first, then switch. A seventh failure is a client that accepts any key in the JWK Set without filtering by `use` and `alg`. During a migration the set may contain encryption keys and keys for other algorithms; filtering keeps the verifier on the intended path.

### Evidence and Limitations

The rotation commands in this note use a local container and synthetic keys. No live provider was contacted while writing, and the code is `NOT_TESTED`. Record the observed key identifiers and provider version in the lab report. Do not export or paste private key material.

### Residual Risk

Rotation cannot recover a key that has already leaked. Emergency removal invalidates tokens immediately, which is the correct trade-off, but causes a spike of failed logins. Plan user communication for that event.

A client that ignores rotation signals may keep a stale JWK Set until its cache expires. Monitor unknown key failures and contact those client owners before retiring an old key.

## Summary

Rotation depends on overlap: publish the new key, wait, switch signing, wait for old tokens to expire, then remove the old key. Relying parties cache the JWK Set from the fixed address in discovery and refresh it when they see an unknown key identifier, with a cooldown. Key identifiers select candidates but do not replace signature verification. Use maintained libraries for caching and refresh, and rehearse the procedure in a local provider before using it in production.

## References

- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — IETF. Accessed 2026-11-27.
- [RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
