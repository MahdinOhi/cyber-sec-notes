---
title: "API2:2023 Broken Authentication"
aliases:
  - Broken Authentication
  - API Authentication Failures
tags:
  - web-security
  - api-security
  - owasp-api-top-10
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API2:2023 Broken Authentication

> [!info]+ Key idea
>
> Broken Authentication means the API cannot reliably decide who is calling. Attackers steal, guess, forge, or replay credentials and tokens, then act as another user. OWASP ranks this as API2 in the 2023 API Security Top 10.

## 1. Fundamentals

### What authentication means for an API

Authentication is the process of proving an identity. A web application often does this with a username and password, then remembers the result in a server-side session. An API has no browser page to render, so it usually authenticates every request. The client sends a credential: a bearer token (a string that grants access to its holder), an API key (a long secret tied to a client), a client certificate, or a signed request.

The API validates the credential before it runs any business logic. Validation means more than checking that a string is present. It means confirming the signature, the issuer, the audience, the expiry, and the algorithm, then binding the resulting identity to the request.

Broken Authentication is the failure of that process. The official OWASP description says authentication mechanisms are often implemented incorrectly, allowing attackers to compromise tokens or exploit implementation flaws to assume another user's identity temporarily or permanently. Because the API's ability to identify its client underpins every other control, a failure here undermines the whole security model.

### Why APIs are different

APIs face problems that browser-only applications do not:

- They serve non-browser clients such as mobile apps, scripts, partner systems, and other services. A browser cookie is not always available.
- They are stateless by design, so revocation and session lifecycle require extra machinery.
- Tokens travel in headers, bodies, and URLs, and each location has different leakage risks.
- Machine credentials are long-lived. A leaked API key may work for months.
- Automated requests are cheap. An attacker can try thousands of credentials without a human clicking.

The learning plan places this note after Chapter 4 because token validation, JWT (JSON Web Token) structure, and OAuth 2.0 (an authorisation framework that also issues access tokens) are taught there. In vault terms, see `04-Authentication-Security/` for the full treatment of password hashing, session lifecycle, and JWT verification. This note focuses on the API-specific failures.

### A simple example

Suppose a local mock API accepts `Authorization: Bearer <token>`. A correct server verifies the token's signature with a trusted key and reads the subject claim. A broken server does one of the following:

1. Trusts the `alg: none` header in a JWT and skips signature verification.
2. Decodes the token without checking expiry.
3. Accepts a token issued for a different audience, such as a sibling service.
4. Reads the user identity from a request body field instead of the token.
5. Allows unlimited login attempts so a password can be guessed.

Each item is a distinct Broken Authentication failure. They share one consequence: the attacker becomes somebody else.

### Terminology

| Term | Meaning |
|---|---|
| Principal | The identity the API believes is calling. |
| Bearer token | A token that grants access to whoever possesses it. |
| API key | A static secret identifying a client application rather than a user. |
| JWT | A signed, Base64URL-encoded structure carrying claims. See `04-Authentication-Security/`. |
| Claim | A statement inside a token, such as issuer, subject, or expiry. |
| JWKS | JSON Web Key Set, a published collection of public keys used to verify signatures. |
| Replay | Reusing a captured credential or request later. |
| Credential stuffing | Trying username and password pairs leaked from another site. |
| Brute force | Trying many credentials until one works. |

> [!warning]+ Authentication is not authorisation
>
> A perfectly verified token tells you who is calling. It does not tell you whether that caller may read a particular object or use a particular function. Those decisions belong to API1 and API5. See [[API1-2023-Broken-Object-Level-Authorization]] and [[API5-2023-Broken-Function-Level-Authorization]].

### Why the failure persists

Broken Authentication survives in mature codebases for a predictable set of reasons. First, authentication code is often written once, early in a project, when the API has one endpoint and one client. The developer hardcodes an issuer, skips audience validation because there is only one audience, and omits rate limiting because traffic is low. As the system grows, new clients, new environments, and partner integrations arrive, but the original validation code stays unchanged. A token issued for a staging client may then be accepted by production.

Second, authentication sits at a boundary shared by many teams. The identity provider is owned by one group, the gateway by another, and the application handlers by a third. Each team assumes another one performs a check. The result is a gap that no single team sees. A written contract that lists exactly which claims each component validates closes that gap.

Third, developers confuse decoding with verifying. A library function that returns a payload is not necessarily a function that checked the signature. Reading documentation carefully and writing a negative test with a tampered token removes the ambiguity. The test is more reliable than memory or code review alone.

Fourth, machine credentials drift. A key created for a one-off migration remains valid for years because nobody knows which service uses it. An inventory that records owner, audience, creation date, and last use makes rotation possible. Without it, teams fear breaking production and never rotate.

These causes are organisational as much as technical. The technical controls in this note work only when someone owns the validation pipeline end to end.

## 2. Technical Internals

### Token validation pipeline

A robust API validates a bearer token in a fixed order. The order matters because cheap checks should reject bad tokens before expensive ones:

1. Parse the three JWT parts: header, payload, signature.
2. Read the algorithm from the header and compare it with an allowlist.
3. Select the verification key from a trusted JWKS, matched by key id.
4. Verify the signature over the encoded header and payload.
5. Check the issuer claim against the expected issuer.
6. Check the audience claim against this API's identifier.
7. Check expiry and not-before claims with a small clock skew.
8. Check token type and scope for the endpoint being called.
9. Build the principal object from validated claims only.

Skipping any step creates a specific attack. Skipping step 2 enables algorithm confusion. Skipping step 3 enables key substitution. Skipping step 6 allows a token meant for another service. Skipping step 7 allows an expired token.

### Where credentials travel

| Location | Example | Risk |
|---|---|---|
| Authorization header | `Bearer eyJ...` | Preferred for bearer tokens. Logs and proxies may still record headers. |
| Custom header | `X-API-Key: abc` | Common for service clients. Must not be accepted from browsers without CORS controls. |
| Query string | `?token=eyJ...` | Leaks into access logs, referrers, browser history, and screenshots. Avoid. |
| Cookie | `Set-Cookie: session=...` | Works for browsers; needs SameSite, Secure, HttpOnly and CSRF protection for APIs. |
| Request body | `{"token": "..."}` | Unusual for REST; appears in some GraphQL and RPC designs. |

A key implementation rule is to define exactly one accepted location per credential type. If the server accepts a token from both a header and a query parameter, an attacker can use whichever is harder to detect.

### Request flow diagram

```mermaid
flowchart TD
  C["Client sends credential"] --> P["API extracts credential from allowed location"]
  P --> A{"Algorithm and signature valid?"}
  A -- "No" --> R["Return 401"]
  A -- "Yes" --> I{"Issuer audience and time valid?"}
  I -- "No" --> R
  I -- "Yes" --> S{"Scope allows this endpoint?"}
  S -- "No" --> F["Return 403"]
  S -- "Yes" --> B["Build principal and run handler"]
```

The diagram separates authentication steps from authorisation. A `401` response means the identity was not established. A `403` means the identity is known but not permitted. Mixing the two makes debugging and detection harder.

### Vulnerable and corrected validation code

The following example uses Python and the `PyJWT` library in a local lab. The vulnerable version decodes without verification:

```python
# Vulnerable local mock - DO NOT USE
import jwt

def get_principal_wrong(request):
    token = request.headers.get("Authorization", "").removeprefix("Bearer ")
    payload = jwt.decode(token, options={"verify_signature": False})
    return payload.get("sub")
```

This function reads the subject claim from an unverified token. An attacker can craft any payload and become any user. It needs the `PyJWT` package installed with `pip install pyjwt`. The expected behaviour is that it returns whatever `sub` the caller wrote. No real deployment should use it.

```python
# Corrected local mock validation
import jwt
from fastapi import HTTPException

PUBLIC_KEY = load_trusted_public_key()   # from a local lab JWKS
EXPECTED_ISS = "https://issuer.lab.local"
EXPECTED_AUD = "orders-api"

def get_principal(request):
    header = request.headers.get("Authorization", "")
    if not header.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Unauthorized")
    token = header.split(" ", 1)[1]
    try:
        payload = jwt.decode(
            token,
            PUBLIC_KEY,
            algorithms=["RS256"],
            audience=EXPECTED_AUD,
            issuer=EXPECTED_ISS,
            options={"require": ["exp", "iat", "iss", "aud", "sub"]},
        )
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Unauthorized")
    return payload["sub"]
```

The corrected block pins the algorithm to `RS256`, uses a trusted public key, and requires issuer, audience, expiry, issued-at, and subject claims. Any validation error becomes `401`. The function returns a subject only from a verified payload. The issuer and audience are lab values; substitute values from your own identity provider in a real deployment.

## 3. Security Analysis

### Root cause

The root cause is a broken identity binding. The API accepts a credential without proving it, or it derives identity from a value the caller controls. Common mechanisms:

- Missing signature verification or algorithm confusion.
- Trusting a token from the wrong issuer or audience.
- No expiry check, or an expiry far in the future.
- Weak or guessable passwords for user accounts and weak secrets for service accounts.
- No rate limiting on login, token endpoints, or password reset.
- Credentials in URLs, logs, or client-side code.
- Failure to revoke tokens after logout, password change, or key compromise.
- Overloaded tokens where a single long-lived credential grants every permission.

### Prerequisites

For token attacks, the attacker needs a sample token, which is often visible in their own client, in a shared link, or in a proxy log. For guessing attacks, the attacker needs an authentication endpoint and the ability to send many requests. For API key abuse, the attacker needs a leaked key from a repository, a container image, a mobile binary, or a log file.

### Exploitation mechanism

A typical flow has four moves:

1. Obtain a credential or a token sample.
2. Modify or replay it. For JWT, change the payload, set `alg` to `none`, or swap the key id.
3. Send it to the API.
4. If accepted, use the resulting identity to reach data or functions.

Credential stuffing uses a different mechanism: automate login attempts with breached password pairs. Password spraying tries a few common passwords against many accounts to avoid lockout. Both succeed when an API has no rate limit, no anomaly detection, and no multi-factor authentication.

### Impact

The OWASP page states that compromising the system's ability to identify the client compromises API security overall. Practical consequences include account takeover, reading private data, performing actions as the victim, issuing further tokens, and pivoting to internal services. For machine credentials, a leaked key can allow a partner system or an attacker to call privileged endpoints for a long time.

### Detection

Detection signals include:

- A spike in `401` responses from one source.
- Login attempts across many accounts from one source.
- Tokens presented with unusual algorithms or key ids.
- A token used from two different addresses at the same time.
- A key used outside its expected network range.
- Expired or malformed tokens at volume.

Logs must record the credential type, issuer, subject after validation, key id, and failure reason, but never the raw token. See [[API-Logging]] in this domain for the broader logging design.

### Prevention and mitigation

1. Verify signature, algorithm, issuer, audience, and time on every request. Use a maintained library. Do not implement JWT verification from scratch.
2. Use short-lived access tokens and refresh tokens with rotation. See `04-Authentication-Security/` for the full lifecycle.
3. Enforce rate limits and account lockout on authentication endpoints. See [[API4-2023-Unrestricted-Resource-Consumption]] and [[Gateway-Rate-Limiting]].
4. Require multi-factor authentication for privileged accounts.
5. Store secrets in a managed store, rotate them, and never place them in source code. See [[Secrets-Management]].
6. Revoke tokens on logout, password change, and suspected compromise.
7. Prefer scoped credentials: each client receives only the permissions it needs.
8. Separate user tokens from service tokens and validate them through different paths.

> [!important]+ Do not build your own cryptography
>
> Use a maintained library for token signing and verification. The style guide and the vault rules require trusted libraries. Implement policy around the library, not a replacement for it.

### Common mistakes

- Decoding a JWT without verifying it, then trusting the payload.
- Accepting any algorithm offered by the token header.
- Using a symmetric secret that is shared across many services.
- Placing tokens in query strings.
- Treating an API key as proof of a specific user.
- No rotation after a developer leaves the team.
- Trusting a token issued for a different environment, such as staging tokens in production.

## 4. Practical Implementation

### Local lab setup

Use the same loopback mock API as the other API notes. Install the dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn pyjwt requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This creates an isolated environment, installs the libraries used below, and starts the mock on `127.0.0.1`. Expected output is a Uvicorn startup line, which is illustrative. All tokens are generated locally with a lab-only key.

### Testing with curl

```bash
# Valid request
curl -s -i "http://127.0.0.1:8000/api/me" \
  -H "Authorization: Bearer $VALID_LAB_TOKEN"

# No credential
curl -s -i "http://127.0.0.1:8000/api/me"

# Tampered token
curl -s -i "http://127.0.0.1:8000/api/me" \
  -H "Authorization: Bearer eyJhbGciOiJub25lIn0.eyJzdWIiOiJhdHRhY2tlciJ9."
```

The first request should return the profile of the token subject. The second should return `401`. The third should also return `401` because the `none` algorithm is rejected. These are expected results for the corrected lab API, not captured output. The tampered token is a locally constructed illustration with a fake subject.

### A scripted verification matrix

```python
import requests

BASE = "http://127.0.0.1:8000/api/me"

cases = {
    "valid": {"Authorization": "Bearer <lab-token>"},
    "missing": {},
    "none_alg": {"Authorization": "Bearer <tampered-token>"},
}

for name, headers in cases.items():
    r = requests.get(BASE, headers=headers, timeout=5)
    print(name, r.status_code)
```

This Python script sends three requests to the loopback mock and prints each status code. Install `requests` first. The expected classes are `200` for valid and `401` for the other two. The output lines are illustrative; run the script to see your lab's values.

### Framework notes

Django REST Framework supports token authentication and session authentication, plus Simple JWT for access and refresh tokens. Express applications commonly use a middleware that verifies the token and attaches the principal to the request object. FastAPI uses dependencies as shown above. In each case the framework provides a hook; the developer must configure the allowlists, issuer, and audience.

Related notes: [[REST-API-Authentication]] covers the REST-specific choices, [[API-Keys]] covers static client credentials, [[Microservice-Authentication]] covers service-to-service identity, and [[JWT-Mistakes]] lives in the authentication domain under `04-Authentication-Security/`.

## 5. Advanced Topics

### Distributed trust

In a microservice system, the gateway may verify the external token once and then pass a short-lived internal token to each service. This pattern reduces repeated verification but creates a new trust boundary at the gateway. Internal tokens must be tightly scoped, short-lived, and rejected when presented by an external client. Service meshes can enforce mutual TLS so that only enrolled workloads can call a service. See [[Service-Meshes]] and [[Mutual-TLS]].

### Token revocation at scale

Stateless JWTs cannot be individually revoked without extra state. Teams use a denylist keyed by token id, a short expiry with refresh rotation, or an introspection endpoint called by the gateway. Each option trades latency against control. A denylist gives precise revocation but adds a shared store. Short expiries reduce the window of abuse but increase token traffic. Introspection keeps control central but creates a single point of failure.

### Credential hygiene for machines

Machine credentials deserve the same care as user passwords. Store them in a secrets manager, inject them at runtime, rotate them automatically, and scope them to one audience and one set of operations. Never embed a key in a container image or a mobile binary. Use workload identity where the platform supports it, so the credential is minted at runtime and expires quickly.

### Automation and testing

Authentication tests belong in continuous integration. A suite should check that an expired token is rejected, a token for another audience is rejected, a token signed with the wrong key is rejected, and a `none` algorithm token is rejected. Burp Suite and OWASP ZAP can capture requests for manual replay; Postman collections can encode the positive and negative cases. See [[API-Security-Automation]] and [[API-Schema-Testing]].

### Trade-offs

Strict validation can break legitimate clients during key rotation. Publish keys through JWKS with overlapping validity windows, and support a key id transition. Clock skew causes spurious expiry failures; a small allowance is normal, but a large one extends the usable window of a stolen token. Balanced logging records enough to investigate without storing raw credentials.

> [!note]+ Unverified items
>
> All commands and code above are written for a local lab and were not executed in a live environment for this note. The issuer and audience values are illustrative. Verify the exact claim requirements of your own identity provider before deploying.

## References

- [OWASP API Security Top 10 2023 — API2:2023 Broken Authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. 2015. Accessed 2026-11-26.
- [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. 2020. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT maintainers. Accessed 2026-11-26.
- [CWE-287: Improper Authentication](https://cwe.mitre.org/data/definitions/287.html) — MITRE. Accessed 2026-11-26.
- [FastAPI Security — OAuth2 with Password and Bearer](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/) — FastAPI documentation. Accessed 2026-11-26.
