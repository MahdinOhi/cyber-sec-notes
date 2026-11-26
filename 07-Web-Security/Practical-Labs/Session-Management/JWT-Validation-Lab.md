---
title: JWT Validation Lab
aliases:
  - JWT Validation Lab
  - Token Verification Exercise
tags:
  - web-security
  - lab
  - session
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JWT Validation Lab

> [!info]+ Key idea
>
> A token is safe only when every relevant claim is checked. You will build a local validator that verifies signature, algorithm, expiry, issuer, audience, and not-before, then show how skipping each check lets a crafted token pass.

## Title

JWT Validation Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Create a local API that accepts JWTs for a dummy user. Demonstrate failures when validation omits the algorithm list, expiry, issuer, or audience. Then enable strict validation with a trusted library and confirm each crafted token is rejected while a valid token still works.

Use the dummy issuer `lab.issuer.local` and audience `lab.api.local`. All keys and tokens are lab-only. Do not accept tokens from any external issuer.

## Difficulty

Advanced

## Learning Outcomes

1. Verify a signature with an explicit algorithm allowlist.
2. Enforce exp and nbf with a small clock-skew tolerance.
3. Validate iss and aud against exact expected values.
4. Explain algorithm confusion and the none algorithm attack.
5. Reject a token whose claims have wrong types.
6. Explain why library defaults must be configured, not assumed.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[JWT-Verification]], [[JWT-Claims]], [[JWT-Mistakes]], [[JWT-Signing-Algorithms]].

Complete the JWT Creation lab or understand that a token has a header, payload, and signature. The lab uses PyJWT for all cryptographic work.

## Required Tools

Python with PyJWT. A second script crafts invalid tokens for testing. curl sends them to the local API.

| Tool | Purpose in this lab |
|---|---|
| Docker Engine 27.x | Runs the isolated vulnerable application and helper services on a private bridge network. |
| `curl` 8.x | Sends hand-built HTTP requests and shows raw headers and bodies. |
| Python 3.12 with `requests` 2.32 | Drives the application and checks responses in scripts. |
| Burp Suite Community 2025.x or OWASP ZAP 2.16 | Intercepts and replays requests through a local proxy. |
| Chromium or Firefox (current stable) | Runs the browser side of the lab and exposes developer tools. |
| A text editor | Lets you read and change the lab source files. |

Install every tool inside the lab host or a dedicated virtual machine. Do not install test tooling on a production host.

## Software Versions

| Component | Version used in this lab | Notes |
|---|---|---|
| Docker Engine | 27.x | Confirmed with `docker version --format '{{.Server.Version}}'`. |
| Docker Compose | v2.29.x | Plugin form `docker compose version`. |
| Python | 3.12.x | Confirmed with `python3 --version`. |
| `requests` | 2.32.x | Confirmed with `python3 -c "import requests; print(requests.__version__)"`. |
| curl | 8.x | Confirmed with `curl --version`. |
| Base image | `python:3.12-slim` | Pinned by digest in a real lab; a tag is fine for this local exercise. |

Version numbers are the ones this lab was written against. Newer compatible versions usually work. Record the exact versions you run in your lab report.

## Lab Architecture

```mermaid
flowchart TD
  A["Token arrives"] --> B["Check algorithm allowlist"]
  B --> C["Verify signature with key"]
  C --> D["Check exp and nbf"]
  D --> E["Check issuer and audience"]
  E --> F["Check claim types"]
  F --> G["Accept or reject"]
```

Validation is a chain. A token must pass every step. The lab disables one step at a time to show what each check prevents.

## Environment Setup

Create the lab folder and start the service.

```bash
mkdir -p ~/jwt-validation-lab && cd ~/jwt-validation-lab
docker compose up --build -d
curl -s http://127.0.0.1:5000/
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the app and issue a valid token for `lab-user`. Confirm the API accepts it.
2. Craft an expired token and confirm acceptance with the weak validator. Record the result.
3. Craft a token with the wrong issuer and one with the wrong audience. Confirm both are accepted by the weak validator.
4. Craft an unsigned token with `alg: none` and confirm the weak validator accepts it if it trusts the header.
5. Switch to strict validation with explicit options. Repeat steps 2 to 4 and confirm all are rejected.
6. Craft a token where `exp` is a string. Confirm the strict validator rejects the wrong type.
7. Add a small leeway for clock skew and confirm a token just outside the window is handled as intended.
8. Confirm the valid token still works.
9. Write notes listing each check and the attack it prevents.

## Commands and Code

The weak validator relies on defaults and trusts the token header.

```python
import jwt
from flask import request, abort

KEY = "lab-key"

@app.get("/resource")
def resource():
    token = request.headers.get("Authorization", "").replace("Bearer ", "")
    alg = jwt.get_unverified_header(token)["alg"]
    # Trusting the token to choose the algorithm is unsafe.
    payload = jwt.decode(token, KEY, algorithms=[alg],
                         options={"verify_exp": False,
                                  "verify_aud": False,
                                  "verify_iss": False})
    return {"user": payload.get("sub")}
```

The strict validator pins every expectation.

```python
from jwt import InvalidTokenError

@app.get("/resource")
def resource():
    token = request.headers.get("Authorization", "").replace("Bearer ", "")
    try:
        payload = jwt.decode(
            token, KEY,
            algorithms=["HS256"],
            issuer="lab.issuer.local",
            audience="lab.api.local",
            leeway=30,
            options={"require": ["exp", "iat", "iss", "aud", "sub"]},
        )
    except InvalidTokenError:
        abort(401)
    if not isinstance(payload.get("sub"), str):
        abort(401)
    return {"user": payload["sub"]}
```

`algorithms=["HS256"]` blocks algorithm confusion. `issuer` and `audience` are exact comparisons. `leeway=30` allows a small clock difference. `require` makes missing claims an error. The explicit `sub` type check closes a subtle gap.

Crafting an invalid token for the test:

```python
import jwt, time

expired = jwt.encode(
    {"sub": "lab-user", "exp": int(time.time()) - 10,
     "iss": "lab.issuer.local", "aud": "lab.api.local"},
    KEY, algorithm="HS256")
print(expired)
```

`alg: none` crafting uses a library option and is kept in the lab script only.

Request with curl:

```bash
curl -s -H "Authorization: Bearer PASTE_TOKEN" http://127.0.0.1:5000/resource
```

## Expected Output

The output below is illustrative and was not captured from a live run.

The weak validator returns `{"user": "lab-user"}` for expired, wrong-issuer, wrong-audience, and unsigned tokens.

The strict validator returns HTTP 401 for each crafted token. A valid token returns `{"user": "lab-user"}`. A token with a string `exp` returns HTTP 401.

## Technical Explanation

JWT validation is a sequence of independent checks. A library will not enforce every property unless the caller asks for it. Defaults differ between libraries and versions, so configure validation explicitly.

Signature verification answers whether the token was issued by a holder of the key. The algorithm must be pinned by the verifier. If the verifier reads the algorithm from the token header, an attacker can choose a different algorithm. The classic attack changes `RS256` to `HS256` and signs with the public key as an HMAC secret. Pinning the algorithm prevents this.

The `none` algorithm means no signature. A verifier that accepts it treats any token as valid. An explicit algorithms list removes that path.

`exp` is the expiry time. `nbf` is the not-before time. `iat` is the issue time. Time claims must be numeric dates in seconds. A string value may be ignored by some libraries, effectively disabling the check. Small clock skew across servers is normal, so a leeway of 30 to 60 seconds is common. A large leeway extends the window for a stolen token.

`iss` identifies the issuer and `aud` identifies the intended audience. Both must be compared with exact expected values. Without an audience check, a token issued for another service can be replayed against this one. Without an issuer check, any issuer using the same key could be accepted.

The `require` option ensures that expected claims exist. Missing `exp` is a frequent flaw because a token without expiry is valid forever.

Normalisation matters for string claims. A verifier should treat a number where a string is expected as invalid rather than coercing it. Coercion can turn a crafted value into an accepted identity.

Revocation is separate from validation. A valid signed token remains acceptable until expiry unless the verifier consults a revocation list keyed by `jti`.

Key rotation interacts with validation. When an issuer changes keys, verifiers need both the old and new public keys for a defined window. Select the key from a key identifier in the token header, and never select it from an unverified guess. Remove the old key only after every issued token using it has expired. Keep that window short to limit the value of a token signed with a compromised key.

Validation errors should be uniform to callers. A malformed token, an expired token, and a token with the wrong audience all produce the same generic rejection. Detailed reasons belong in server logs for an analyst. Revealing which check failed helps an attacker tune a crafted token.

Remember that validation protects the service, not the client. A token stored in local storage can still be stolen by script. A token in an HttpOnly cookie cannot be read by script but needs CSRF protection. Validation cannot distinguish the legitimate client from an attacker who holds the same token. That is why transport, storage, and lifetime controls are separate parts of the design.

## Security Analysis

The root cause addressed is incomplete validation of a bearer credential.

Prerequisites for the fix are a trusted library, a pinned algorithm, and exact expected claim values.

Impact of weak validation is authentication bypass and identity spoofing without possessing the signing key.

Detection involves crafting tokens that omit or alter each claim and confirming the service rejects them. Review code for calls that pass no algorithms list.

Prevention guidance has four parts. Pin the algorithm. Verify signature, time claims, issuer, and audience. Require expected claims and check their types. Keep leeway small.

Limitations include key rotation, which requires a verifier to accept more than one key for a window. A library upgrade can change default behaviour, so rerun the negative tests after upgrades. A revocation list adds state and a lookup on every request.

Negative tests belong in the build pipeline. Create a small token with each defect and assert that the service rejects it. Run those tests when the validation library is upgraded and when configuration changes. A single environment variable that disables expiry would otherwise pass unnoticed until an incident. Record the exact library version in your report so the result is reproducible.

Also verify the success path after a long series of failures. A validator that rejects everything is easy to write and useless. Keep one valid token in the suite and assert it still works. This catches configuration mistakes such as an audience value that no longer matches the issuer. Validation is a balance between strict rejection and reliable acceptance.

## Verification

Confirm each crafted token is rejected by the strict validator. Confirm the weak validator accepted them, which shows the value of each check.

Confirm the valid token succeeds. Confirm wrong types are rejected. Confirm leeway handles a small clock difference but rejects a token far outside the window.

Review the verification code and confirm every option is explicit. Record the library version, because defaults can change. Note that no external identity provider was contacted.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Valid token returns 401 after strict mode | Missing expected claim. | Issue tokens with all required claims. |
| Algorithm confusion test still passes | Verifier uses token header. | Pass `algorithms=["HS256"]`. |
| Expiry accepted far past deadline | `verify_exp` disabled by options. | Enable verification and set small leeway. |
| Audience error message unclear | Audience value is a list in your token. | Pass the exact expected string or handle lists deliberately. |


| Symptom | Likely cause | Fix |
|---|---|---|
| `curl: (7) Failed to connect` | The container is still starting or the port is not published. | Run `docker compose ps` and wait until the service shows `Up`. |
| Port already in use | Another process holds the host port. | Change the host port in the compose file or stop the conflicting process. |
| Empty response body | The route does not match the path or method. | Check the route table in the source and the `-X` method in your request. |
| Browser shows cached content | The browser cached an earlier response. | Hard reload with `Ctrl+F5` or clear site data in developer tools. |
| Script raises `ModuleNotFoundError` | A Python package is missing. | Install it inside the lab virtual environment with `pip install`. |

## Cleanup

Cleanup removes the containers, network, and files you created. Run it from the lab folder.

```bash
docker compose down --volumes --remove-orphans
docker network prune -f
rm -rf ./lab-artifacts
```

The `down` command with `--volumes` removes the named volumes that held dummy data. `--remove-orphans` removes containers from an older compose project with the same name. `network prune` removes unused bridge networks; run it only on a lab host. The `rm` command deletes local scratch output. Check with `docker ps -a` and `docker network ls` that no lab resource remains.

## Review Questions

1. Why must the verifier pin the algorithm instead of reading it from the token?
2. What attack does the none algorithm enable?
3. Why must exp be a number rather than a string?
4. What is the purpose of iss and aud checks?
5. Why is revocation a separate mechanism from validation?

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-26.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
