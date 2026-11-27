---
title: Signature and Algorithm Confusion
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - jwt
  - algorithm-confusion
  - attack
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7519
  - https://www.rfc-editor.org/rfc/rfc7518
  - https://www.rfc-editor.org/rfc/rfc9700
---

# Signature and Algorithm Confusion

> [!info]+ Key idea
>
> Algorithm confusion happens when a verifier lets the token choose how it will be verified. An attacker can change an RSA-signed token to an HMAC-signed token and sign it with the provider's public key, which is not secret. The defence is an application-controlled allow-list and a key type that matches the algorithm.

## Introduction

A JOSE header contains an `alg` parameter that names the algorithm used to sign the token. It is tempting to read that value and call the matching verification routine. That design is unsafe, because the header is part of the attacker-controlled input. Until the signature is verified, the header is just text supplied by whoever created the token.

Algorithm confusion attacks exploit this mistake. The best known variant takes an ID token that the provider signed with RS256, changes the header to HS256, and signs it again using the provider's public key as the HMAC secret. The public key is available to everybody, so the attacker can do this. A verifier that trusts the `alg` header will treat the public key as a shared secret and accept the forged token.

This note explains the mechanism, the defensive rules, and a lab demonstration with synthetic keys. It builds on [[22-JWS-and-JWE]] for the algorithm families and on [[27-ID-Token-Validation-Steps]] for the full validation sequence.

## Why the Attack Works

### Asymmetric and Symmetric Keys

RS256 uses an RSA key pair. The provider signs with the private key and the relying party verifies with the public key. The public key is published in the JWK Set precisely so that everybody can verify. It is not a secret.

HS256 uses a shared secret. The same value is used to create and verify the signature. In OpenID Connect, HS256 ID tokens are signed with the client secret, which only the client and provider know.

The confusion arises because both algorithms can produce a three-part compact JWT with a similar looking signature. If a verification routine receives a public key as a byte string and an instruction to use HMAC, it will happily compute an HMAC with that string as the secret. The mathematical check succeeds, because the attacker used the same string. Nothing in the code notices that the string came from a public document.

### The Attack Step by Step

The attacker first obtains a legitimate ID token from the provider. They decode the header and payload, which requires no key because base64url is reversible. They change `alg` from `RS256` to `HS256` in the header. They keep or rewrite the claims, for example changing the subject to a target user. They then compute an HMAC-SHA256 over the new signing input using the provider's PEM formatted public key as the secret. Finally they assemble a new compact JWT and send it to the relying party.

A vulnerable verifier reads `alg` from the header, sees `HS256`, looks up a key, and calls an HMAC verification function with the public key bytes. The signature matches. The verifier then checks issuer and audience, which the attacker left valid. The login is accepted for a user that never authenticated.

The `none` algorithm is a simpler variant. A vulnerable verifier that accepts `none` will treat an empty signature as valid. Every maintained library rejects it by default when an algorithm allow-list is supplied, but custom verification code often forgets.

## Attack Diagram

The diagram below shows the substitution path and the gate that stops it.

```mermaid
flowchart TD
  A["Legitimate RS256 token"] --> B["Attacker reads public key"]
  B --> C["Change alg header to HS256"]
  C --> D["Sign with public key as HMAC secret"]
  D --> E["Send forged token to client"]
  E --> F["Allow-list rejects HS256"]
  F --> G["Login denied"]
  H["Client configured for RS256 only"] --> F
```

The public key is the attacker's signing secret in this attack. The allow-list is decisive: if the client only accepts RS256, the forged token is rejected before any key is used.

## Defensive Rules

### Rule One: Configure an Algorithm Allow-List

The application, not the token, decides which algorithms are acceptable. For a typical relying party the list contains one value, such as `RS256` or `PS256`. Pass that list to the verification library. Reject everything else.

RFC 9700 states that authorization servers must support PKCE and mitigate downgrade, and the same principle of application-controlled choices applies to signatures. Do not take the allow-list from discovery alone. Discovery tells you what the provider offers; your policy decides what you accept. If the provider advertises many algorithms, configure the one your deployment uses.

### Rule Two: Bind the Key to the Algorithm

A key and an algorithm form a pair. An RSA public key may be used with RS256 or PS256. An elliptic curve public key may be used with ES256. A shared secret may be used with HS256. A verifier must confirm that the selected key has the expected type and the expected `alg` value before verifying.

When filtering a JWK Set, check the `use` member for `sig`, check the `alg` member against the allow-list, and check `kty` against the expected family. If the provider publishes an `alg` value, treat a key without a matching value as ineligible. Do not attempt HMAC verification with an RSA public key even if a library allows it.

### Rule Three: Never Use a Public Key as a Shared Secret

The exact failure in the confusion attack is using public key material as an HMAC secret. In code, this often happens because a routine accepts a generic key object and chooses an operation from the header. Keep the two paths separate. A function that verifies RSA signatures should not be able to fall through to HMAC.

### Rule Four: Reject `none` and Unknown Algorithms

A token with `alg` equal to `none` must be rejected in every web login. Unknown or unsupported algorithms must also be rejected. Do not implement a fallback that tries several algorithms until one succeeds; that gives an attacker multiple chances.

### Rule Five: Do Not Accept Keys from the Token

Headers such as `jwk`, `jku`, and `x5u` can carry key material or a key URL. A relying party already knows where to find the provider's keys. Fetch only from that address. [[30-Key-Substitution]] explains the consequences of trusting embedded keys.

## Safe and Unsafe Code

### Python with PyJWT

The following vulnerable pattern is shown so you can recognise it during review. It is not a recommended implementation.

```python
header = jwt.get_unverified_header(token)
algorithm = header["alg"]
key = load_key_from_jwks(header["kid"])
claims = jwt.decode(token, key, algorithms=[algorithm])
```

The algorithm comes from the token. An attacker can choose HS256 and supply a key that they control or derive from public material.

The safe pattern fixes the algorithm and filters the key. Prerequisites: Python 3.9 or later. Dependencies: `PyJWT` and `requests`. Installation: `python -m pip install PyJWT requests`. The expected issuer and client identifier are environment variables.

```python
import os
import jwt
import requests

ALLOWED = ["RS256"]
ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
TOKEN = os.environ["OIDC_ID_TOKEN"]

meta = requests.get(
    ISSUER.rstrip("/") + "/.well-known/openid-configuration", timeout=10
).json()
keys = requests.get(meta["jwks_uri"], timeout=10).json()["keys"]
kid = jwt.get_unverified_header(TOKEN).get("kid")
key_data = next(
    k for k in keys
    if k.get("kid") == kid
    and k.get("use") == "sig"
    and k.get("kty") == "RSA"
    and k.get("alg") in (None, "RS256")
)
public_key = jwt.algorithms.RSAAlgorithm.from_jwk(key_data)
claims = jwt.decode(
    TOKEN,
    public_key,
    algorithms=ALLOWED,
    issuer=ISSUER,
    audience=CLIENT_ID,
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
print(claims["sub"])
```

Expected output is the synthetic subject value. An HS256 token raises `InvalidAlgorithmError` because the allow-list rejects it. A token with an RSA key that carries the wrong `alg` value is filtered out before verification.

Security considerations: the unverified header is used only to find a candidate key. The algorithm allow-list is fixed in code. Limitations: the snippet does not check nonce or authentication time; add those as described in [[27-ID-Token-Validation-Steps]]. Testing: run the lab demonstration below and confirm that the forged HS256 token is rejected.

### Node.js with jose

The `jose` library requires an algorithm allow-list in `jwtVerify`, which makes the safe path natural.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(new URL(process.env.OIDC_JWKS_URI));
const { payload } = await jwtVerify(process.env.OIDC_ID_TOKEN, JWKS, {
  issuer: process.env.OIDC_ISSUER,
  audience: process.env.OIDC_CLIENT_ID,
  algorithms: ["RS256"],
  requiredClaims: ["iss", "sub", "aud", "exp", "iat"],
});
console.log(payload.sub);
```

Omitting the `algorithms` option is the dangerous variant, because verification then follows the token header. Expected output is the subject value. A forged HS256 token throws a verification error. Testing: run the same lab token through this code and confirm rejection.

## Lab Demonstration with Synthetic Keys

Purpose: construct an HS256 token using a public key as the secret and observe that a correctly configured verifier rejects it. Prerequisites: Python 3.9 or later and OpenSSL. Dependencies: `PyJWT`. Installation: `python -m pip install PyJWT`. All keys and claims are synthetic; no production material is used.

Generate a synthetic RSA key pair in a temporary directory and export the public key.

```bash
mkdir -p /tmp/oidc-confusion-lab
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 \
  -out /tmp/oidc-confusion-lab/private.pem
openssl pkey -in /tmp/oidc-confusion-lab/private.pem \
  -pubout -out /tmp/oidc-confusion-lab/public.pem
```

The first command creates a private key; the second derives the public key. Expected output is two PEM files. Error handling: if OpenSSL reports an unsupported option, check the installed version and use the documented equivalent. Security considerations: these keys are for the lab only; delete the directory during cleanup.

Create and verify the forged token. The script reads the public key from a file and uses it as an HMAC secret, then attempts verification with an explicit RS256 allow-list.

```python
import os
import time
import jwt

pub = open("/tmp/oidc-confusion-lab/public.pem", "rb").read()
claims = {
    "iss": "http://localhost:8080/realms/synthetic",
    "sub": "attacker-test",
    "aud": "synthetic-client",
    "iat": int(time.time()),
    "exp": int(time.time()) + 300,
}
forged = jwt.encode(claims, pub, algorithm="HS256")
print("header alg:", jwt.get_unverified_header(forged)["alg"])
try:
    jwt.decode(forged, pub, algorithms=["RS256"])
except jwt.InvalidAlgorithmError:
    print("rejected: algorithm not allowed")
```

Expected output format is the line `header alg: HS256` followed by `rejected: algorithm not allowed`. The signature is not even checked, because the allow-list rejects the algorithm first. Security considerations: the forged token is synthetic and must not be sent to a real system. Limitations: this demonstrates the algorithm gate only; the key filter gate is exercised by the safe code above.

## Related Variants

Key type confusion is a cousin of algorithm confusion. A verifier that selects a key only by `kid` might use an elliptic curve key with an RSA routine or the wrong curve. A maintained library checks the key type and curve as part of verification. Application code that extracts key parameters and calls a low-level primitive can easily get this wrong.

Critical header parameters are another variant. The `crit` header lists extensions that the receiver must understand. If your library reports an unhandled critical parameter and the application ignores the warning, the token may rely on a processing rule you did not apply. Reject such tokens.

Unencoded payloads, defined in RFC 7797, change the way the signing input is built. A verifier that does not support the option must reject the token. Again, a maintained library handles the detail; custom code often does not.

## Why Library Defaults Changed

Early JWT libraries often accepted any algorithm named in the token, because the format was designed for flexible interoperability. Security researchers showed that this flexibility could be turned into authentication bypasses in several products. The lesson was that the token header is input, not configuration.

Modern maintained libraries therefore require the caller to supply an algorithm allow-list. PyJWT requires the `algorithms` argument for `jwt.decode`. The `jose` library for JavaScript requires the `algorithms` option in `jwtVerify`. This is an intentional breaking change from older behaviour. Code written against an old tutorial may no longer run, or may run only after the developer adds a permissive option that defeats the protection.

When upgrading a library, read the release notes for verification changes. If an upgrade causes tokens to be rejected, investigate the configured algorithms and key types rather than adding a broad allow-list. A broad list that includes both symmetric and asymmetric algorithms is almost always a sign of a design problem.

## Detection and Logging

Algorithm confusion attempts leave recognisable traces. A token whose header names an algorithm your provider never uses is suspicious. A token whose `kid` is unknown, or whose key type does not match the algorithm, is suspicious. A token with `alg` set to `none` is an outright attack in a web login.

Log the algorithm, key identifier, issuer, and rejection reason. Do not log the token. Add a metric for each rejection category and alert on a sudden increase. A single rejected token may be a test or a stale client; a burst suggests active probing.

A useful hardening step is to reject tokens that contain header parameters your application does not use. If the provider never sends `jwk`, `jku`, or `x5u`, reject tokens that contain them. This reduces the attack surface and makes unexpected tokens easy to spot.

## Test Suite for the Defence

Purpose: prove that the verification code rejects every algorithm confusion variant. Prerequisites: Python 3.9 or later and `PyJWT`. Use synthetic claims and locally generated keys.

Write four tests. The first signs a token with RS256 using a synthetic private key and confirms acceptance. The second changes the header to HS256 and signs with the public key, confirming rejection. The third sets `alg` to `none`, confirming rejection. The fourth signs with HS256 using a random secret, confirming rejection.

```python
import os
import time
import jwt

pub = open("/tmp/oidc-confusion-lab/public.pem", "rb").read()
claims = {"iss": "issuer", "sub": "alice-test", "aud": "client",
          "iat": int(time.time()), "exp": int(time.time()) + 60}

def rejected(token):
    try:
        jwt.decode(token, pub, algorithms=["RS256"])
    except jwt.PyJWTError:
        return True
    return False

hs_forged = jwt.encode(claims, pub, algorithm="HS256")
none_token = jwt.encode(claims, key="", algorithm="none")
random_hmac = jwt.encode(claims, os.urandom(32), algorithm="HS256")

assert rejected(hs_forged)
assert rejected(none_token)
assert rejected(random_hmac)
print("all confusion variants rejected")
```

Expected output is `all confusion variants rejected`. An assertion failure means the allow-list is not being enforced. Error handling: a `KeyError` on the public key file means the lab setup was not run. Security considerations: all values are synthetic. Limitations: the test exercises the algorithm gate only; add issuer, audience, and nonce cases in [[ID-Token-Validation-Lab]].

## Defence-in-Depth Checklist

Review an implementation by asking six questions. Is the algorithm allow-list a constant in application code? Does the verifier receive that list explicitly? Are keys filtered by identifier, use, algorithm, and key type? Is `none` rejected? Are embedded key headers rejected or ignored? Are failures logged without token material?

Then check the operational side. Confirm that the provider is configured to use one signing algorithm. Confirm that key rotation does not introduce a key of a different family without an explicit policy change. Confirm that the test suite runs in continuous integration, so a future refactor cannot silently remove the allow-list.

## Key Type Confusion in Detail

An RSA key and an elliptic curve key can both appear in the same JWK Set. Each has different parameters. An RSA public key carries a modulus and exponent. An elliptic curve public key carries a curve name and coordinates. A verifier that selects a key by identifier alone may hand the wrong structure to a verification routine.

A maintained library detects this mismatch and raises an error. Custom code often parses the JWK manually and extracts only the fields it expects. If the attacker can add or influence a key entry, they may craft one that the custom parser interprets in a surprising way. This is another reason to keep key parsing inside the library.

Curve confusion is a related issue within elliptic curve signatures. ES256 requires the P-256 curve. A key on a different curve must be rejected for that algorithm. The library checks the curve as part of verification. Application code that reads `crv` and assumes P-256 can be tricked into accepting a token under a weaker or unsupported curve.

The practical rule is simple. Let the library parse JWKs, select keys from a trusted document, and perform verification. Use application code only to filter by the values you understand, such as `use`, `alg`, and `kty`, and to enforce your algorithm allow-list.

## Operational Runbook Review

Algorithm policy is part of deployment configuration, not just source code. A runbook should state which algorithm the provider uses, which algorithms the relying party accepts, and who approves a change. It should also state how to respond when a token arrives with an unexpected algorithm.

The response is always rejection and investigation. Do not add the new algorithm to the allow-list until you know why it appeared. If the provider changed its configuration, update both sides deliberately and run the full validation test matrix. If the token came from an attacker, record the issuer, key identifier, and time, and check whether any session was created from a similar token.

Include the algorithm check in code review checklists. A change that touches validation should show the allow-list explicitly in the diff. A change that removes the allow-list option, or replaces it with a value read from the token, should be treated as a security regression.

## Relationship to Key Source Selection

Algorithm confusion and key substitution are separate weaknesses that often appear together. Algorithm confusion abuses the `alg` header. Key substitution abuses the source of keys, through headers such as `jwk`, `jku`, or `x5u`, or through a JWK Set that an attacker can modify.

A verifier that fixes the algorithm but fetches keys from the token is still vulnerable. An attacker can supply a public key they generated and sign HS256 tokens with the matching secret, or supply their own RSA public key and sign RS256 tokens with their own private key. The allow-list alone does not help if the key source is untrusted.

Conversely, a verifier that fetches keys only from the fixed discovery address but lets the token choose the algorithm is vulnerable to the attack described in this note. Both controls are needed. The complete sequence in [[27-ID-Token-Validation-Steps]] applies them together.

## Reviewing Real Configuration Files

When reviewing a deployment, search for verification calls and confirm that each one passes an explicit algorithm list. Search also for options named `verify_signature`, `algorithms`, `ignore_exp`, or similar. A disabled signature check is a critical finding. A permissive algorithm list is a critical finding.

Check that the code path handling ID tokens is separate from the path handling access tokens. Access tokens may use a different algorithm or a different key set. Sharing a verification helper between the two can lead to a token being accepted in the wrong context. [[03-ID-Token-vs-Access-Token]] explains why the two token types must stay separate.

## Common Mistakes

The first mistake is reading `alg` from the token and passing it to the verifier. The second is accepting `none`. The third is omitting the algorithm option in a library that makes it optional. The fourth is selecting a key by `kid` without checking its type, use, and algorithm.

The fifth mistake is assuming that a provider's published algorithms are acceptable without an application policy. The sixth is treating a signature failure as a warning. The seventh is writing a custom verifier to support an algorithm the library does not offer; the correct response is to change provider configuration or upgrade the library.

An eighth mistake is leaving an old verification helper in the codebase after migrating to a maintained library. Dead code still gets copied into new features. Remove the old helper and add a test that fails if a verification call is made without an explicit algorithm list.

### Evidence and Limitations

The forged tokens in this note are generated from local synthetic keys. No live service was contacted while writing it, and the code is `NOT_TESTED`. Record the observed rejection reasons and the library versions in the lab report. Do not paste token material into notes.

A passing test shows that the configured allow-list rejected the token. It does not prove that every other gate works. Run the complete validation matrix from [[27-ID-Token-Validation-Steps]] as well.

### Residual Risk

A fixed allow-list does not protect a client whose private key is stolen. An attacker with the signing key can mint tokens that pass every check. Protect provider keys in a hardware module or managed key service and restrict signing to a narrow interface.

A second residual risk is a permissive library upgrade. A major version may change defaults around required claims or algorithm handling. Pin versions and re-run the negative tests after every upgrade.

## Summary

Algorithm confusion turns a public key into an HMAC secret by changing the `alg` header. It works only when the verifier lets the token choose the algorithm. The defence is a fixed allow-list in application code, a key whose type and algorithm match that list, rejection of `none` and unknown algorithms, and keys fetched only from the fixed discovery address. Use maintained libraries and test with a synthetic forged token before deployment.

## References

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 7515: JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — IETF. Accessed 2026-11-27.
- [RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
