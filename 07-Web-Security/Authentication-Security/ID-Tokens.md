---
title: ID Tokens
aliases:
  - OIDC ID Token
  - ID Token Validation
tags:
  - web-security
  - authentication
  - openid-connect
  - jwt
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# ID Tokens

> [!info]+ Key idea
>
> An ID token is a signed JSON Web Token that carries claims about an authentication event and the user. It is the evidence a client uses to identify a user in OpenID Connect, and it must be fully validated before its claims are trusted.

## 1. Fundamentals

### 1.1 What an ID token is

An ID token is defined by OpenID Connect Core 1.0. It is a JSON Web Token (JWT) that asserts that a user was authenticated and contains claims about that user and the authentication event. The token is signed by the OpenID Provider so the client can verify its origin.

Unlike an access token, an ID token is not meant to be sent to APIs. It is meant to be consumed by the client that requested it. Its audience is the client, not a resource server.

### 1.2 Why a signed token is used

A client needs evidence that cannot be forged by the user or an attacker. A plain JSON object sent in a redirect could be edited. A signed JWT carries a cryptographic signature that the client verifies with the provider's public key. If any claim is changed, the signature no longer matches.

### 1.3 Simple example

After a user logs in, the client receives an ID token whose payload includes `sub` as `user-123`, `iss` as the provider URL, `aud` as the client ID, and an expiry. The client verifies the signature and claims, then creates a local session for `user-123`.

### 1.4 Terminology

- Claim: a name and value pair inside the JWT payload, such as `sub: "user-123"`.
- Subject: the `sub` claim, a stable identifier for the user at the provider.
- Issuer: the `iss` claim, the URL of the provider that issued the token.
- Audience: the `aud` claim, the client ID or list of recipients for which the token is intended.
- Authentication context: optional claims that describe how the user was authenticated.

## 2. Architecture and Technical Internals

### 2.1 Structure of a JWT

A compact JWT has three parts separated by dots.

```text
HEADER.PAYLOAD.SIGNATURE
```

Each of the first two parts is base64url encoded JSON. The third part is the signature over the encoded header and payload. The header names the algorithm and key.

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "key-2026-01"
}
```

Explanation of header fields: `alg` names the signing algorithm, `typ` declares the token type, and `kid` is a key identifier that tells the client which public key to use from the JSON Web Key Set. See [[JWKS]].

### 2.2 Required claims

OpenID Connect Core requires these claims in an ID token.

| Claim | Meaning | Validation |
|---|---|---|
| `iss` | Issuer identifier | Must match the expected provider exactly |
| `sub` | Subject identifier | Must be unique and stable at the issuer |
| `aud` | Audience | Must contain the client ID |
| `exp` | Expiration time | Must be in the future |
| `iat` | Issued-at time | Used with expiry to limit lifetime |

### 2.3 Additional important claims

- `auth_time`: the time the user last authenticated. Used for reauthentication policies.
- `nonce`: the value from the authentication request, required to prevent replay. See [[State-and-Nonce]].
- `acr`: authentication context class reference, a string that describes the assurance level.
- `amr`: authentication methods references, a list such as `["pwd", "otp"]`.
- `azp`: authorized party, used when the audience has multiple values.
- `at_hash` and `c_hash`: hashes that bind an access token or code to the ID token.

### 2.4 Payload example

```json
{
  "iss": "http://auth.localhost",
  "sub": "user-123",
  "aud": "web-app",
  "exp": 1790000000,
  "iat": 1789999640,
  "auth_time": 1789999000,
  "nonce": "n-xyz789",
  "acr": "urn:example:aal2",
  "amr": ["pwd", "otp"]
}
```

All values shown are illustrative. A client must not treat the presence of a claim as proof of a security property. For example, an `acr` value only means something if the client trusts the provider's definition.

### 2.5 The validation sequence

A client validates an ID token in a strict order.

```mermaid
flowchart TD
  A["Receive ID Token"] --> B["Parse Header and Get Key ID"]
  B --> C["Fetch Matching Public Key from JWKS"]
  C --> D["Verify Signature and Algorithm"]
  D --> E["Check Issuer"]
  E --> F["Check Audience"]
  F --> G["Check Expiry and Issued At"]
  G --> H["Check Nonce"]
  H --> I["Accept Subject and Create Session"]
```

Each step must pass before the next. A failure at any point rejects the token. Skipping signature verification makes every later check meaningless because the claims could be forged.

### 2.6 Key selection and algorithm pinning

The client uses the `kid` value to select a key from the provider's JWKS. It must also pin the expected algorithm. A client that blindly trusts the `alg` header is exposed to algorithm confusion attacks, where an attacker changes `RS256` to `HS256` and signs with a value derived from the public key. This class of flaw is documented in RFC 8725. See [[JWT-Mistakes]].

## 3. Security Analysis

### 3.1 Forged tokens from missing signature checks

Root cause: the client decodes the payload without verifying the signature. Prerequisite: an attacker can supply a token. Mechanism: the attacker crafts a payload with any subject. Impact: complete authentication bypass. Mitigation: verify with a trusted library and pin the algorithm.

### 3.2 Audience confusion

An ID token issued to another client may be presented to this client. If the audience is not checked, the attacker who owns that other account is accepted. Mitigation: require the client ID in `aud`, and check `azp` when present.

### 3.3 Replay

An old ID token may be replayed until it expires. Mitigation: nonce, short token lifetime, and checking `auth_time` for sensitive operations.

### 3.4 Algorithm confusion

If the client accepts whatever algorithm the header says, an attacker may switch from an asymmetric algorithm to a symmetric one and forge a signature using the public key as a shared secret. Mitigation: configure the library with the exact allowed algorithm.

### 3.5 Key compromise and rotation

If the provider's signing key is compromised, an attacker can mint valid tokens. Rotation limits the window. Clients must refresh JWKS on an unknown `kid` and must not disable verification during rotation.

### 3.6 Detection

Log validation failures with the issuer, audience, key ID, and failure reason. Alert on unknown key IDs, audience mismatches, and tokens with unusual `acr` or `amr` values. Never log full token strings.

## 4. Practical Implementation

### 4.1 Verifying with a trusted library

The following Python example uses PyJWT. Install it with `pip install pyjwt cryptography` in the lab.

```python
import jwt

def verify_id_token(id_token, jwks, issuer, audience, nonce):
    public_key = select_key(jwks, id_token)
    claims = jwt.decode(
        id_token,
        public_key,
        algorithms=["RS256"],
        audience=audience,
        issuer=issuer,
        options={"require": ["exp", "iat", "iss", "aud", "sub"]},
    )
    if claims.get("nonce") != nonce:
        raise ValueError("Nonce mismatch")
    return claims
```

Explanation: `jwt.decode` verifies the signature with the selected RSA public key, enforces the allowed algorithm list, and checks audience, issuer, and required claims. The explicit `algorithms` list prevents algorithm confusion. The nonce check is performed after decode. Expected output is a validated claims dictionary. A common error is to pass `verify=False` or to omit the algorithm list.

### 4.2 Selecting the key

```python
def select_key(jwks, token):
    header = jwt.get_unverified_header(token)
    kid = header.get("kid")
    for key in jwks["keys"]:
        if key.get("kid") == kid:
            return jwt.algorithms.RSAAlgorithm.from_jwk(key)
    raise ValueError("Unknown key id")
```

Explanation: the function reads only the unverified header to find the key ID, then looks it up in the JWKS. It does not trust claims from the header for any other decision. A common error is to fall back to the first key when no match exists, which can accept a token signed by a retired key. See [[JWKS]].

### 4.3 Vulnerable and corrected claim checks

Here is a vulnerable check.

```python
# Vulnerable: audience checked with a substring test.
def vulnerable_audience(claims, client_id):
    return client_id in str(claims.get("aud"))
```

Here is the corrected check.

```python
# Corrected: exact membership check on a string or list.
def safe_audience(claims, client_id):
    aud = claims.get("aud")
    if isinstance(aud, list):
        return client_id in aud
    return aud == client_id
```

The vulnerable substring test accepts an audience such as `web-app-evil`, which contains `web-app`. The corrected test accepts only exact values. This distinction has led to real vulnerabilities.

### 4.4 Lab verification checklist

1. Confirm a token signed by an unknown key is rejected.
2. Confirm a token with `alg` changed to `none` is rejected.
3. Confirm a token with the wrong audience is rejected.
4. Confirm a token with a wrong nonce is rejected.
5. Confirm an expired token is rejected.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 ID tokens are not API credentials

A common architectural error is to send the ID token to an API as a bearer credential. APIs should accept access tokens, not ID tokens. The audience of an ID token is the client, so an API that accepts it is accepting a token meant for someone else. Gateways should enforce this separation.

### 5.2 Pairwise subject identifiers

Providers may issue pairwise subject values so that different clients cannot correlate the same user. A client must store the subject together with the issuer and must not assume the same subject value appears at another provider. This protects user privacy but complicates identity linking.

### 5.3 Authentication context and assurance

The `acr` and `amr` claims can express how the user authenticated, such as password plus one-time password. A relying party can require a minimum assurance level for sensitive actions. This is useful but only trustworthy when the provider's assignment of those values is part of the trust agreement. NIST SP 800-63B describes authenticator assurance levels that can inform such policies.

### 5.4 Standards direction

RFC 8725 records best practices for JWTs, including algorithm pinning, key selection, and rejecting weak algorithms. OpenID Connect Core remains the normative source for ID token claims. Current deployments favor short-lived tokens, the code flow with PKCE, and strict claim validation.

## 6. Worked Examples and Deeper Analysis

### 6.1 Decoding a token safely for debugging

During development, a student may want to inspect a token. Decoding is not validation. The following command shows how to view the payload without trusting it.

```bash
python -c "import base64,json,sys; p=sys.argv[1].split('.')[1]; print(json.dumps(json.loads(base64.urlsafe_b64decode(p+'==')),indent=2))" EXAMPLE.ID.TOKEN
```

Purpose: the command splits the compact JWT, base64url decodes the payload, and prints formatted JSON. It performs no signature check and must never be used to make a login decision. Expected output is a JSON object of claims. A common error is to treat this display as proof that the token is genuine.

### 6.2 The validation order in detail

The order of checks matters for both correctness and security.

1. Parse the compact token into three parts. Reject anything with a different structure.
2. Read the header and extract `alg` and `kid` without trusting them for decisions.
3. Confirm `alg` is in the configured allowlist. Reject `none` and any symmetric algorithm if the provider uses asymmetric signing.
4. Select the public key by `kid` from a validated JWKS.
5. Verify the signature over the encoded header and payload.
6. Only then parse and trust claims.
7. Compare `iss` with the expected issuer using exact equality.
8. Check that `aud` contains this client's ID.
9. Check that `exp` is in the future and `iat` is not implausibly old.
10. Check the `nonce` against the stored value.
11. Optionally check `auth_time` and `acr` for sensitive operations.

A failure at any step rejects the token. Skipping step 5 makes every later check meaningless.

### 6.3 Claim semantics in detail

The `sub` claim is the most important identity value. It is unique and never reassigned at the issuer. A client should build its user key from the pair of issuer and subject. Using an email instead is unsafe because emails can change and are not unique across providers.

The `aud` claim may be a string or an array. A client must handle both forms. When multiple audiences are present, the `azp` claim identifies the authorized party and should match the client ID.

The `iat` and `exp` claims use numeric time values measured in seconds. A token with a very long lifetime should be treated with suspicion. A token whose `iat` is far in the future indicates a clock problem or an attack.

The `auth_time` claim records when the user actually authenticated, which may be earlier than `iat` if the provider reused an existing session. A client that needs a fresh authentication compares `auth_time` with a policy window.

### 6.4 Case study: signature skipped

A client decodes the token payload and reads `sub` without verifying the signature. An attacker crafts a token with `sub` set to an administrator, encodes it, and leaves the signature field empty. The client accepts it. This is a complete authentication bypass. The fix is to call a trusted verification library and reject any token that fails. A test should include an unsigned token and assert rejection.

### 6.5 Case study: substring audience check

A client checks audience with a substring test because it is written quickly. An attacker obtains a token issued to `web-app-evil` and presents it to the client whose ID is `web-app`. The substring test passes. The fix is exact membership as shown in Section 4.3. This class of bug appears in many token validation libraries that are used incorrectly.

### 6.6 ID tokens in front-channel and back-channel flows

The implicit flow delivered ID tokens in the URL fragment, exposing them to browser history and scripts. That flow is deprecated. The code flow delivers the ID token in the token response over the back channel, which is much safer. Current guidance recommends the code flow with PKCE for every client. See [[Authorization-Code-Flow]] and [[PKCE]].

### 6.7 Testing ID token validation locally

1. Obtain a valid ID token from a local provider using the code flow with PKCE.
2. Confirm the client accepts it and creates a session for the subject.
3. Change one character in the signature and confirm rejection.
4. Change the `aud` claim and confirm rejection.
5. Change the `iss` claim and confirm rejection.
6. Use an expired token and confirm rejection.
7. Use a token with a wrong nonce and confirm rejection.
8. Change `alg` to `none` and confirm rejection.

Record the actual outcomes. If a manipulation cannot be produced in the lab, note that the corresponding test is untested rather than claiming a result.

### 6.8 Common errors

- Decoding instead of verifying. Fix: use a trusted library.
- Trusting the algorithm from the token header. Fix: pin an allowlist.
- Treating the audience as a substring. Fix: exact membership.
- Ignoring nonce. Fix: compare with the stored value after verification.
- Sending the ID token to APIs. Fix: use the access token for APIs.
- Keying users by email. Fix: use issuer plus subject.

Each error has a direct negative test. A small test suite should cover all of them.

## 7. Design Review Checklist

A reviewer should confirm the following points for any client that consumes ID tokens.

1. Signature verification uses a maintained library, not hand-written cryptography.
2. The allowed algorithm list is fixed in configuration and excludes `none`.
3. The verification key is selected by exact `kid` from a validated JWKS.
4. The issuer is compared with an exact allowlist entry.
5. The audience is checked with exact membership, handling both string and array forms.
6. Expiry and issued-at time are checked with a sane clock tolerance.
7. Nonce is compared after signature verification and consumed once.
8. The `sub` claim is stored together with the issuer as the user key.
9. The ID token is never sent to an API as a bearer credential.
10. Logs record validation failures without recording full token strings.

Each point maps to a negative test in a local lab. For example, present a token with a wrong audience and assert rejection, then present an expired token and assert rejection. Record only observed results. If a manipulation cannot be produced locally, mark that test as untested.

## 8. Final Notes

Two habits prevent most ID token incidents. First, centralize validation in one well-reviewed function or library call, so no code path can skip a check. Second, write negative tests for every claim. A test that removes the audience check should fail, which proves the check is actually protecting something.

Clock handling also deserves care. Tokens are time bound, so a client with a badly skewed clock may reject valid tokens or accept expired ones. Use a reliable time source and allow only a small tolerance. In distributed systems, monitor clock drift across nodes. A few seconds of tolerance is reasonable; minutes are not.

One last practice helps during audits: keep the validation function small and readable. A reviewer should be able to see every required check in one place. If validation is spread across helpers and middleware, a check can be lost during refactoring without anyone noticing.

Keep a copy of the validation checklist beside the code and update it when the provider changes its configuration. A small amount of documentation prevents a large amount of debugging.

## Summary

The ID token is the identity evidence in OpenID Connect. It is a signed JWT with required claims that the client must verify in order: signature, issuer, audience, time, and nonce. Use a trusted library, pin the algorithm, select keys by `kid`, and never send an ID token as an API credential.

## References

- [OpenID Connect Core 1.0, Section 2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) — OpenID Foundation, 8 November 2014. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF, May 2015. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, November 2020. Accessed 2026-11-26.
- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517) — IETF, May 2015. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
