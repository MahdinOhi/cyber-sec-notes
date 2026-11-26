---
title: Token Validation Testing
aliases:
  - JWT Validation Testing
  - Access Token Testing
tags:
  - web-security
  - authentication
  - testing
  - jwt
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Token Validation Testing

> [!info]+ Key idea
>
> Token validation testing confirms that a service rejects forged, expired, misaudienced, and wrongly signed tokens. Tests use locally generated tokens and a local verifier, never a production issuer.

## 1. Fundamentals

### 1.1 What is tested

A token is accepted only after a full set of checks. Testing verifies each check by removing or altering one property at a time and confirming rejection. Common targets are the signature, algorithm, issuer, audience, expiry, and required claims. See [[JWT-Verification]] and [[ID-Tokens]].

### 1.2 Why it matters

A token verifier that skips one check can accept a forged token. A single missing audience check can let a token from another service work here. These flaws are easy to find with a systematic test set.

### 1.3 Simple example

A tester changes the `alg` header from `RS256` to `none` and removes the signature. The verifier accepts the token. The fix is to pin the allowed algorithm to `RS256`.

### 1.4 Terminology

- Claim: a name and value pair in a token payload.
- Audience: the intended recipient of the token.
- Issuer: the entity that issued the token.
- Algorithm confusion: tricking a verifier into using the wrong algorithm.
- Key identifier: a value that selects a verification key.

### 1.5 Safety boundary

Generate all tokens locally with a test key. Do not send crafted tokens to a real service.

## 2. Architecture and Technical Internals

### 2.1 The validation sequence

```mermaid
flowchart TD
  A["Receive Token"] --> B["Parse Header"]
  B --> C["Pin Algorithm and Select Key"]
  C --> D["Verify Signature"]
  D --> E["Check Issuer"]
  E --> F["Check Audience"]
  F --> G["Check Time Claims"]
  G --> H["Check Required Claims"]
  H --> I["Accept"]
```

Each step corresponds to one class of attack. A test should disable or alter each step and confirm rejection.

### 2.2 Creating test tokens

Use a maintained library such as PyJWT with a locally generated key pair. Keep the private key in the lab. Publish the public key through a local JWKS if the verifier uses one. See [[JWKS]].

### 2.3 Negative cases

Prepare tokens with the following defects.

- No signature.
- Algorithm changed to `none`.
- Algorithm changed to a symmetric one.
- Wrong issuer.
- Wrong audience.
- Expired.
- Issued in the future.
- Missing required claim.
- Signed with a different key.
- Unknown key identifier.

### 2.4 Claims under test

A verifier should check `iss`, `aud`, `exp`, `iat`, and any application-specific claims required by policy. For ID tokens, check `nonce`. See [[JWT-Claims]].

### 2.5 Verification output

A correct verifier returns claims only after all checks pass. Any failure rejects the token without processing its content.

## 3. Security Analysis

### 3.1 Root causes

Flaws come from trusting token headers, decoding instead of verifying, partial claim checks, and permissive key selection.

### 3.2 Impact

A flaw allows token forgery or replay, which leads to authentication bypass or privilege escalation.

### 3.3 Detection in tests

Each negative token must be rejected. Any acceptance is a finding. Record the exact token defect and the observed response.

### 3.4 Prevention

Use a trusted library, pin algorithms, validate all claims, select keys by identifier, and consume nonces.

### 3.5 Limitations

Testing a verifier does not prove the issuer is safe. Key management and issuance policy are separate concerns.

## 4. Practical Implementation

### 4.1 Generating a signed test token

```python
import jwt
from cryptography.hazmat.primitives.asymmetric import rsa

key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
token = jwt.encode(
    {"iss": "http://auth.localhost", "aud": "local-api", "exp": 1790000000},
    key,
    algorithm="RS256",
    headers={"kid": "test-key-1"},
)
```

Explanation: the code generates a key and signs a token with PyJWT. Dependency is `pyjwt` and `cryptography`. Expected output is a compact JWT. A common error is to use the public key for signing.

### 4.2 Testing algorithm pinning

```python
def decode_safely(token, public_key):
    return jwt.decode(
        token,
        public_key,
        algorithms=["RS256"],
        issuer="http://auth.localhost",
        audience="local-api",
    )
```

Explanation: the function pins the algorithm and checks issuer and audience. Expected behavior is rejection of any token that does not match. A common error is to derive the algorithm list from the token header.

### 4.3 Vulnerable and corrected verifier

Here is a vulnerable verifier.

```python
# Vulnerable: decodes without verifying.
import base64, json
def vulnerable_claims(token):
    payload = token.split(".")[1]
    return json.loads(base64.urlsafe_b64decode(payload + "=="))
```

Here is the corrected verifier.

```python
# Corrected: signature and claims are verified by a library.
def safe_claims(token, public_key):
    return jwt.decode(
        token,
        public_key,
        algorithms=["RS256"],
        issuer="http://auth.localhost",
        audience="local-api",
        options={"require": ["exp", "iat", "iss", "aud"]},
    )
```

### 4.4 Lab verification checklist

1. Confirm a valid token is accepted.
2. Confirm `alg=none` is rejected.
3. Confirm a wrong algorithm is rejected.
4. Confirm a wrong issuer and audience are rejected.
5. Confirm an expired token is rejected.
6. Confirm a token signed with another key is rejected.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Key selection tests

Publish two keys in a local JWKS and confirm the verifier selects by `kid`. Present an unknown `kid` and confirm rejection or a bounded refresh.

### 5.2 Opaque tokens

Not all tokens are self-contained. An opaque token requires introspection. Testing should confirm that introspection failures are handled safely. See [[Opaque-Tokens-and-Introspection]].

### 5.3 Clock handling

Test with a small clock tolerance. Confirm that a token just outside the window is rejected and that a token within it is accepted.

### 5.4 Standards context

RFC 8725 records JWT best practices. OWASP provides a JWT cheat sheet. These sources support the test cases here.

## 6. Worked Examples and Deeper Analysis

### 6.1 Algorithm confusion reproduced

A tester takes a valid RS256 token, changes the header to HS256, and signs it with the public key bytes as an HMAC secret. A verifier that trusts the header accepts it. The fix is a fixed algorithm list.

### 6.2 Audience confusion reproduced

A token issued to `other-api` is sent to the local verifier expecting `local-api`. A verifier without an audience check accepts it. The fix is exact audience membership.

### 6.3 Expiry gap

A token with an expiry far in the future is accepted. A tester confirms that no maximum lifetime policy exists. Add a policy that rejects unusually long lifetimes.

### 6.4 Testing locally

1. Generate a valid token and confirm acceptance.
2. Generate each negative variant and confirm rejection.
3. Confirm no claim is trusted before signature verification.
4. Confirm errors do not leak key material.
5. Record observed results.

### 6.5 Common errors

- Trusting the header algorithm. Fix: pin it.
- Decoding without verifying. Fix: verify first.
- Ignoring audience. Fix: exact check.
- Accepting unknown key IDs. Fix: reject or bounded refresh.

## 7. Test Case Checklist

1. Valid token accepted.
2. No signature rejected.
3. `alg=none` rejected.
4. Wrong algorithm rejected.
5. Wrong issuer rejected.
6. Wrong audience rejected.
7. Expired token rejected.
8. Future issued-at rejected.
9. Missing required claim rejected.
10. Wrong key rejected.

## 8. Final Notes

Token validation testing is a matrix of negative cases. If any negative case passes, the verifier has a flaw. Keep the test tokens local and generated with a test key.

## 9. Extended Discussion

### 9.1 Why each claim matters

Issuer identifies who issued the token. Audience identifies who should use it. Expiry limits the replay window. Issued-at helps detect anomalies. Nonce proves freshness for identity tokens. Each claim answers a different question.

### 9.2 Library configuration

Most libraries are safe when configured correctly. The common mistake is passing options that disable checks. Review settings such as `verify`, `algorithms`, `audience`, and `issuer`.

### 9.3 Error handling

A verifier should reject without revealing why in detail to the caller. Internal logs can record the reason. Detailed errors help an attacker tune a forged token.

### 9.4 Reporting

A finding should name the missing check, show the crafted token structure, and state the impact. Avoid including a working forged token in a shared report.

## 10. Deep Dive

### 10.1 Building a token test suite

Organize the suite around one valid baseline token and a set of mutations. Each mutation changes exactly one property. This makes it clear which check failed. Store the tokens in the test code as generated values rather than pasted strings, so they can be regenerated with a new key.

### 10.2 Signature verification order

A verifier must parse the header, pin the algorithm, select the key, and verify the signature before reading claims. A tester can confirm this by constructing a token with an invalid signature but a valid payload. If the verifier returns a claim value, it is reading untrusted data.

### 10.3 Key selection tests

Publish two keys in a local JWKS with different identifiers. Sign tokens with each and confirm both verify. Present a token with an unknown identifier and confirm rejection or a single bounded refresh. Confirm that a token signed by a key not in the set is rejected.

### 10.4 Claim validation tests

For each required claim, create a token with that claim missing or altered. Confirm rejection. For audience, test both a string and a list form to confirm the verifier handles both. For time claims, test values just inside and just outside the accepted window.

### 10.5 Algorithm confusion in detail

The attack changes `alg` from an asymmetric algorithm to a symmetric one and signs with the public key bytes. A verifier that trusts the header treats the public key as a shared secret. Test by presenting such a token and confirming rejection. The fix is a fixed algorithm allowlist. See [[JWT-Mistakes]].

### 10.6 Opaque token tests

An opaque token cannot be validated locally. The verifier must call an introspection endpoint. Test that a failure to reach introspection results in denial rather than acceptance. Test that an inactive token is rejected. See [[Opaque-Tokens-and-Introspection]].

### 10.7 Error handling

A verifier should not return the reason for rejection in detail to the caller. A tester can observe error bodies and confirm they are generic. Internal logs may record the reason for operators.

### 10.8 Testing locally

1. Generate a valid token and confirm acceptance.
2. Generate each mutation and confirm rejection.
3. Confirm claims are not read before signature verification.
4. Test key selection with two published keys.
5. Confirm errors are generic.

Record observed results and mark untested steps.

### 10.9 Common errors

- Trusting the header algorithm. Fix: pin it.
- Accepting a token with no expiry. Fix: require expiry.
- Ignoring audience. Fix: exact membership.
- Falling back to the first key. Fix: exact identifier match.

### 10.10 Reporting

A finding should name the missing check and show a token structure that exploits it. Avoid publishing a working forged token in a shared document.

## 11. Extended Material

### 11.1 The trust boundary at validation

A token crosses from the issuer to the verifier. The verifier must treat it as untrusted input until every check passes. A tester should confirm that no claim influences application behavior before signature verification. A simple way is to present a token with a valid payload and an invalid signature and observe whether any claimed privilege is applied.

### 11.2 Key distribution and rotation

A verifier fetches public keys from a JWKS and selects by key identifier. Rotation adds a new key and removes the old one after token expiry. A tester should publish two keys locally and confirm that tokens signed with either verify. Present an unknown identifier and confirm rejection. See [[JWKS]].

### 11.3 Claims and their purposes

Issuer names who issued the token. Audience names who should use it. Expiry limits replay. Issued-at helps detect anomalies. Subject identifies the user. Nonce proves freshness for identity tokens. A tester should create a mutation for each claim and confirm rejection. See [[JWT-Claims]].

### 11.4 Algorithm restrictions

An allowlist of algorithms prevents confusion attacks. A tester should present tokens with `none`, with a symmetric algorithm, and with an unexpected asymmetric algorithm. All should be rejected. The verifier should never take its algorithm list from the token header.

### 11.5 Time tolerance

A small tolerance handles clock skew between issuer and verifier. A tester should create tokens just inside and just outside the tolerance. Confirm that the accepted range matches policy. A large tolerance increases replay risk.

### 11.6 Required claims policy

A verifier should define which claims are mandatory. A tester should omit each one and confirm rejection. For access tokens, required claims might include issuer, audience, expiry, and subject. For identity tokens, nonce is also required.

### 11.7 Opaque token behavior

An opaque token requires introspection. A tester should confirm that an unreachable introspection endpoint results in denial. Many systems fail open by mistake. Confirm that an inactive token is rejected even if its format looks valid.

### 11.8 Error handling

Rejection responses should be generic. A tester should compare error bodies for different token defects. If the body names the missing claim precisely, an attacker can use it to tune a forged token. Internal logs may record details.

### 11.9 Testing locally

Generate the baseline token and each mutation with a local key. Run them through the verifier and record the result. Confirm that claims are not read before verification. Confirm that no key material appears in errors or logs.

### 11.10 Reporting

A finding should name the missing check and show the token defect. Avoid including a working forged token in a shared report. Suggest a library configuration change rather than a custom parser.

### 11.11 Final checklist and reflection

1. Verify the signature with a trusted library.
2. Pin the allowed algorithm.
3. Select keys by exact identifier.
4. Check issuer and audience with exact comparison.
5. Check expiry and issued-at with a small tolerance.
6. Require all claims your policy needs.
7. Check nonce for identity tokens.
8. Treat introspection failures as denial.
9. Keep rejection errors generic.

A final reflection: token validation is a chain where every link matters. A verifier that performs nine checks correctly and one check incorrectly is still vulnerable. A test suite of negative cases is the only practical way to keep every link intact as code changes.

### 11.12 Additional study questions

1. Why verify the signature before reading claims? Unverified claims can be forged.
2. Why pin the algorithm? A token header is untrusted input and can request a confused algorithm.
3. Why check both issuer and audience? They answer different questions about origin and recipient.
4. Why keep the time tolerance small? A large window increases replay risk.
5. Why keep rejection errors generic? Detailed errors help an attacker tune forged tokens.

A student should also think about key rotation. A verifier must fetch new keys and reject unknown ones. A stale cache breaks valid tokens; an over-eager refresh can be abused for denial of service.

### 11.13 Final reflection

Token validation is a chain of checks, and every link matters. A negative test suite is the practical way to keep the chain intact as libraries and configurations change.

### 11.14 Final comparison table

| Defect | Correct verifier behavior |
|---|---|
| Missing signature | Reject |
| Algorithm none | Reject |
| Wrong issuer | Reject |
| Wrong audience | Reject |
| Expired | Reject |
| Missing required claim | Reject |
| Unknown key identifier | Reject or bounded refresh |
| Introspection failure | Deny |

Each row is a negative test. A verifier that accepts any of these has a findable flaw.

### 11.15 Last reminder

Use a trusted library and configure it strictly. Hand-written token parsers are a common source of validation gaps.

### 11.16 Additional worked scenario

A tester creates a valid token and sends it to the verifier. It is accepted. They then create a token with the same payload but no signature and confirm rejection. Next they change the algorithm header to `none` and confirm rejection. Then they change the audience and confirm rejection. Each step isolates one check.

A second scenario tests key rotation. The tester publishes a new key in the local JWKS, signs a token with it, and confirms the verifier refreshes and accepts. They present a token with an unknown key identifier and confirm rejection after one refresh. This confirms that key selection is correct.

A third scenario tests introspection. The tester stops the local introspection service and sends an opaque token. The verifier should deny access rather than allow it. A fail-open design here is a serious flaw.

### 11.17 Closing thought

A token verifier is a small piece of code with a large responsibility. A strict configuration and a complete negative suite are the best defenses.

### 11.18 Final note

When a validation library is upgraded, rerun the negative suite. A version change can alter default behavior around audience or algorithm handling. The suite catches the difference.

### 11.19 Closing remark

A token is only as trustworthy as the verifier. The negative suite in this note is the proof that the verifier checks what it claims to check. Keep it with the code.

### 11.20 Final thought

Run the suite with a freshly generated key pair. Stale test tokens can hide a broken configuration.

### 11.21 Final reminder

Generate the baseline token and every mutation in the test itself. Hard-coded tokens go stale and can make a passing suite meaningless.

### 11.22 Final note

Keep the negative suite under version control next to the verifier code. A reviewer can then see which attacks were considered and confirm that each still fails.

## Summary

Token validation testing confirms that signature, algorithm, issuer, audience, time, and required claims are all enforced. Generate negative tokens locally and confirm each one is rejected.

## References

- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, November 2020. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF, May 2015. Accessed 2026-11-26.
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
