---
title: ID Token Validation Lab
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - lab
  - validation
  - attacks
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc9700
  - https://pyjwt.readthedocs.io/
---

# ID Token Validation Lab

> [!info]+ Key idea
>
> This lab exercises every validation gate with a real token from the local provider and synthetic forged tokens. The reader proves that decoding is not validation by constructing a token that looks correct but fails signature, algorithm, issuer, audience, nonce, or time checks.

## Lab Title

ID Token Validation Lab

## Objective

Build a validation test harness that accepts a valid ID token and rejects tokens with signature errors, algorithm confusion, issuer mismatch, audience mismatch, nonce mismatch, and expiration. Explain which attack each check prevents and record the observed rejection reason for each case.

## Difficulty

Advanced. The reader should have completed [[OIDC-Login-Lab]] and read [[27-ID-Token-Validation-Steps]], [[29-Signature-and-Algorithm-Confusion]], and [[36-ID-Token-Validation-Code]].

## Estimated Duration

90 to 150 minutes.

## Prerequisites

- The local provider from [[OIDC-Provider-Setup-Lab]] is running.
- A second synthetic realm or second client exists for cross-issuer and cross-audience tests.
- Python 3.9 or later with `PyJWT`, `requests`, and `cryptography` installed.
- A synthetic ID token captured from a login in [[OIDC-Login-Lab]].
- All expected values are available as environment variables.

> [!warning]+ Authorized practice only
>
> Every token and key in this lab is synthetic and local. Do not send forged tokens to a real system. Do not copy a production token into this harness.

## Environment

The harness runs locally. It reads a token from an environment variable, fetches keys from the local provider, and applies validation checks. Forged tokens are generated with locally created keys and fictional claims.

```mermaid
flowchart TD
  T["Synthetic ID token"] --> A["Algorithm allow-list"]
  A --> B["Signature with published JWK"]
  B --> C["Issuer check"]
  C --> D["Audience and azp check"]
  D --> E["Time checks"]
  E --> F["Nonce check"]
  F --> G["Accept and return claims"]
  A --> X["Reject with reason"]
  B --> X
  C --> X
  D --> X
  E --> X
  F --> X
```

Each gate has a reject path. The harness records which gate fired, because a token rejected for the wrong reason does not prove that the intended check works.

## Required Tools

- Python 3.9 or later.
- `PyJWT`, `requests`, and `cryptography`. Installation: `python -m pip install PyJWT requests cryptography`.
- `curl` and `jq` for inspecting tokens and metadata.
- A virtual environment for isolation.

## Setup Instructions

Set the configuration variables from the provider setup lab.

```bash
export OIDC_ISSUER="http://localhost:8080/realms/synthetic"
export OIDC_CLIENT_ID="synthetic-client"
export OIDC_JWKS_URI="$OIDC_ISSUER/protocol/openid-connect/certs"
export OIDC_EXPECTED_NONCE="<nonce from your local login flow>"
export OIDC_ID_TOKEN="<synthetic token from your local login flow>"
```

For Windows PowerShell, set each variable with `$env:NAME = "value"`. Do not store the token in a file that is shared or committed.

Create a virtual environment and install dependencies.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install PyJWT requests cryptography
```

Expected output is the installation log. Verify with `python -c "import jwt, requests; print('ok')"`.

## Test Identities

| Principal | Username | Email | Purpose |
|---|---|---|---|
| Test user A | `alice-test` | `alice-test@example.invalid` | Valid token subject |
| Test user B | `bob-test` | `bob-test@example.invalid` | Cross-user claim |
| Forged principal | `attacker-test` | none | Synthetic forged token subject |

No real personal data is used. The forged principal exists only inside local test tokens.

## Step-by-Step Procedure

1. Capture a valid ID token from a login as `alice-test`.
2. Set the expected nonce to the value used in that login.
3. Run the harness and confirm the valid token is accepted.
4. Change one byte in the token signature and confirm rejection at the signature gate.
5. Generate an HS256 token signed with a locally generated public key and confirm rejection at the algorithm gate.
6. Generate a token with a different issuer and confirm rejection at the issuer gate.
7. Generate a token with a different audience and confirm rejection at the audience gate.
8. Generate a token with the wrong nonce and confirm rejection at the nonce gate.
9. Generate an expired token and confirm rejection at the time gate.
10. Use a token from a second client and confirm rejection at audience validation.
11. Record the rejection reason for every case in a local table.

## Commands and Code

Purpose: validate a token against expected values with PyJWT. Prerequisites: setup above. Dependencies: PyJWT and requests.

```python
import os
import time
import jwt
import requests

ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
JWKS_URI = os.environ["OIDC_JWKS_URI"]
NONCE = os.environ["OIDC_EXPECTED_NONCE"]
LEEWAY = 30

def validate(token):
    header = jwt.get_unverified_header(token)
    if header.get("alg") != "RS256":
        return "reject: algorithm not allowed"
    keys = requests.get(JWKS_URI, timeout=10).json()["keys"]
    match = [k for k in keys if k.get("kid") == header.get("kid") and k.get("use") == "sig"]
    if len(match) != 1:
        return "reject: no suitable key"
    key = jwt.algorithms.RSAAlgorithm.from_jwk(match[0])
    try:
        claims = jwt.decode(
            token, key, algorithms=["RS256"],
            issuer=ISSUER, audience=CLIENT_ID, leeway=LEEWAY,
            options={"require": ["iss", "sub", "aud", "exp", "iat"]},
        )
    except jwt.ExpiredSignatureError:
        return "reject: expired"
    except jwt.InvalidIssuerError:
        return "reject: issuer"
    except jwt.InvalidAudienceError:
        return "reject: audience"
    except jwt.InvalidSignatureError:
        return "reject: signature"
    except jwt.PyJWTError:
        return "reject: other library error"
    if claims.get("nonce") != NONCE:
        return "reject: nonce"
    return "accept: " + claims["sub"]

print(validate(os.environ["OIDC_ID_TOKEN"]))
```

The function returns a reason string so that each test case can be verified. Expected output for the valid token is `accept: alice-test`. An error string identifies the gate. Security considerations: the unverified header supplies only the key identifier. Limitations: the harness does not consume the nonce or check authentication time.

Forged token generator. Prerequisites: `cryptography` installed. Use synthetic keys only.

```python
import time
import jwt
from cryptography.hazmat.primitives.asymmetric import rsa

key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
pub = key.public_key()
now = int(time.time())
claims = {
    "iss": "http://localhost:8080/realms/synthetic",
    "sub": "attacker-test",
    "aud": "synthetic-client",
    "iat": now,
    "exp": now + 300,
    "nonce": "test-nonce-1234567890",
}
valid_shape = jwt.encode(claims, key, algorithm="RS256")
expired = jwt.encode({**claims, "exp": now - 10}, key, algorithm="RS256")
wrong_issuer = jwt.encode({**claims, "iss": "http://localhost:8080/realms/other"},
                          key, algorithm="RS256")
wrong_audience = jwt.encode({**claims, "aud": "other-client"}, key, algorithm="RS256")
print(jwt.get_unverified_header(valid_shape)["alg"])
```

Expected output is `RS256`. These tokens are signed with a local key not published by the provider, so they fail the signature gate. To test other gates, the token must be signed by the provider's key; use the provider to issue tokens with modified claims where possible.

Algorithm confusion demonstration uses the public key as an HMAC secret. Prerequisites and warnings are in [[29-Signature-and-Algorithm-Confusion]].

```python
pem = pub.public_bytes(
    encoding=__import__("cryptography").hazmat.primitives.serialization.Encoding.PEM,
    format=__import__("cryptography").hazmat.primitives.serialization.PublicFormat.SubjectPublicKeyInfo,
)
confused = jwt.encode(claims, pem, algorithm="HS256")
print(jwt.get_unverified_header(confused)["alg"])
```

Expected output is `HS256`. Passing this token to `validate` must produce `reject: algorithm not allowed` before any key is used. This is the central lesson of the lab: the token does not choose how it is verified.

## Expected Results

- The valid token returns `accept: alice-test`.
- A modified signature returns `reject: signature`.
- An HS256 token returns `reject: algorithm not allowed`.
- A token with a different issuer returns `reject: issuer`.
- A token with a different audience returns `reject: audience`.
- An expired token returns `reject: expired`.
- A token with the wrong nonce returns `reject: nonce`.
- A token from a second client returns an audience error.
- No test uses a real token or real personal data.

Record the exact reason strings in the lab report. If a case produces a different reason, investigate before moving on.

## Technical Explanation

Validation is an ordered chain of gates. Algorithm selection happens first because the verifier must know how to check the signature. Key selection uses the identifier from the header as a lookup into a trusted set. Signature verification establishes that the claims were not changed after issuance. Only then do issuer, audience, time, and nonce checks become meaningful.

Algorithm confusion works because a public key is not secret. An attacker can change the algorithm to HMAC and use the public key as the secret. A verifier that follows the token header accepts the forged token. An explicit allow-list stops the attack at the first gate.

Issuer and audience checks answer whether the token belongs to this application. A token from another realm or client can have a perfect signature and still be the wrong token. [[28-Issuer-and-Audience-Validation]] explains why exact comparison matters.

Nonce and time checks answer whether the token belongs to this request and is still fresh. A replayed token passes signature and audience checks. Only the nonce distinguishes it.

### Why the Reasons Matter

A validation harness is useful only when it reports which gate rejected a token. A single generic error cannot distinguish a wrong configuration from an active attack. If a valid token from the local realm is rejected with a signature error, the key set or realm is wrong. If the same token is rejected with an audience error, the client identifier is wrong. Both are configuration problems with different fixes.

The reason strings also prove that a control exists. A test that expects an audience error but receives an expired error does not demonstrate audience validation. The token may have been rejected before the audience check ran. Asserting the exact reason catches this class of false confidence.

### Additional Gate Cases

Add three more cases to the harness after the main matrix is passing. First, remove the `iat` claim from a synthetic token and confirm the required-claims option rejects it. Second, change the key identifier to a value not present in the JWK Set and confirm rejection before signature verification. Third, present a token signed by a locally generated RSA key whose public half is not published and confirm a signature error.

These cases cover two failure modes that are easy to overlook. Missing claims can be accepted by libraries that treat them as optional. Unknown keys can trigger retries or fallback behaviour if the verification code is careless. Both should fail closed.

### Relationship to the Login Flow

The harness takes an ID token as input, but the token must come from a real flow to be meaningful. [[OIDC-Login-Lab]] shows how to obtain one through the authorization code flow with PKCE. That flow generates the nonce the harness expects. If you set the nonce to an arbitrary value, the valid token will be rejected, which is the correct behaviour.

This dependency matters in debugging. A nonce mismatch in the harness may mean the token was captured from a different login, not that validation is broken. Record which login produced the token and which nonce was stored for it.

### Library Version Awareness

Verification defaults change between library releases. Pin the version used in the lab and record it in the report. After an upgrade, re-run the full matrix before trusting the result. A release that adds a required claim check will change the rejection reason for some tokens, and a release that changes algorithm handling may reject the confusion token earlier than before.

## Verification

Confirm each of the following in the harness output.

1. The valid token is accepted and returns the synthetic subject.
2. Every forged token is rejected with the expected reason.
3. The `require` option causes a token missing `iat` to be rejected.
4. A token with an unknown key identifier is rejected.
5. A token signed with a locally generated key is rejected at signature verification.
6. The nonce comparison happens after library verification, not before.

A useful diagnostic inspects a token without validating it.

```bash
python -c "import os,jwt; print(jwt.get_unverified_header(os.environ['OIDC_ID_TOKEN']))"
```

Expected output is a header with `alg` and `kid`. This is diagnosis only. Never use the decoded payload to make a login decision.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Valid token rejected at signature | Wrong JWK Set or realm | Confirm `OIDC_JWKS_URI` |
| Valid token rejected at audience | Wrong client identifier | Copy from registration |
| Valid token rejected at nonce | Wrong stored nonce | Capture from same login |
| Every token says expired | Clock difference or milliseconds | Check system time and leeway |
| Algorithm error on valid token | Provider uses a different algorithm | Check provider metadata |
| Connection error | Provider not running | Restart the container |

Change one variable at a time and re-run the valid case before testing forged cases again.

## Security Considerations

All tokens in this lab are synthetic. The forged tokens are generated with local keys that must be deleted during cleanup. Do not send a forged token to any system other than the local harness. Do not record raw token values in a lab report; record only the rejection reasons.

The harness demonstrates why decoding a JWT is insufficient. A base64url decoder reads any payload, including one crafted by an attacker. Trust comes from verification with a trusted key and checks against expected values.

Clock leeway is set deliberately to thirty seconds. A larger value would accept expired tokens for longer. In a production system, measure clock skew and set the smallest reasonable value.

## Cleanup

Unset the environment variables and remove any temporary key or token files.

```bash
unset OIDC_ID_TOKEN OIDC_EXPECTED_NONCE
rm -f /tmp/forged-*.jwt /tmp/lab-*.pem
```

On Windows, remove the variables with `Remove-Item Env:OIDC_ID_TOKEN` and delete files with `Remove-Item`. Keep the provider running for the logout lab. Delete the virtual environment only when the whole series is complete.

## Review Questions

1. Why does algorithm selection happen before other checks?
2. Why is the `kid` header a hint rather than proof?
3. Why does a token from another client fail even with a valid signature?
4. What does the nonce detect that the expiration does not?
5. Why is the public key usable as an HMAC secret in the confusion attack?
6. What is the difference between a rejection reason and a decoded claim?
7. Why must a test assert the exact rejection reason?

### Lab Report Template

Record your observations in the following table. Fill the reason column with the exact string returned by the harness.

| Case | Expected reason | Observed reason |
|---|---|---|
| Valid token | accept alice-test | |
| Modified signature | reject signature | |
| HS256 confusion | reject algorithm not allowed | |
| Different issuer | reject issuer | |
| Different audience | reject audience | |
| Expired token | reject expired | |
| Wrong nonce | reject nonce | |
| Second client token | reject audience | |

If an observed reason differs from the expectation, describe the configuration you used and the provider version. Do not paste token values into the report.

### Notes on Evidence

All expected output in this lab is illustrative. No commands were executed against a live service while writing this note. The code is `NOT_TESTED`. Record your own observed reasons with the provider version and synthetic identities, and do not include raw token values.

### Extended Exercises

Add a case where the `iat` claim is removed and confirm the `require` option rejects the token. Add a case where the key identifier does not match any published key and confirm the harness rejects it before signature verification. These two cases demonstrate that missing claims and unknown keys are not warnings.

Add a multi-tenant case using a second realm. Select the configuration from a fixed variable naming the first realm, then present a token from the second realm. The token must be rejected even though its signature is valid under the second realm's key. [[30-Key-Substitution]] explains why the key source and issuer must be selected from trusted configuration.

### Reviewing the Harness Code

Before trusting any validation result, review five lines. Confirm the algorithm is a literal string in the code. Confirm the JWK Set address comes from configuration. Confirm the library call passes issuer and audience. Confirm the required claims list includes expiration and issued-at. Confirm the nonce comparison happens after the library call.

A harness that passes these five checks is a good template for a production module. [[36-ID-Token-Validation-Code]] shows a fuller version with assurance checks and normalized errors.

## References

- [OpenID Connect Core 1.0, Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-27.
