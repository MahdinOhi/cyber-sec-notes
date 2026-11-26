---
title: JWT Creation Lab
aliases:
  - JWT Creation Lab
  - Signed Token Exercise
tags:
  - web-security
  - lab
  - session
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JWT Creation Lab

> [!info]+ Key idea
>
> A JSON Web Token is a signed, URL-safe carrier of claims. You will build one locally with a trusted library, inspect its three parts, sign it with HMAC SHA-256, and compare with a weak token that has no signature or uses a guessable secret.

## Title

JWT Creation Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Create a local script that issues JSON Web Tokens for a dummy user with standard claims. Decode the header and payload to inspect them, sign with a strong random key using HS256, and show that the unsigned and weak variants can be altered. Finish by adding expiration, issuer, audience, and a unique token identifier.

Use only the dummy subject `lab-user` and a lab-only signing key. Never place a real credential in a token payload, because the payload is readable by anyone who holds the token.

## Difficulty

Intermediate

## Learning Outcomes

1. Describe the header, payload, and signature parts of a JWT.
2. Issue a token with a trusted library and a strong random key.
3. Explain why base64url encoding is not encryption.
4. Add exp, iat, iss, aud, sub, and jti claims with correct types.
5. Show that an unsigned token can be modified freely.
6. Explain why payload data must not be secret.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[JWT-Structure]], [[JWT-Claims]], [[JWT-Signing-Algorithms]], [[JWT-Mistakes]].

You should know that a JSON object is a set of name and value pairs. The lab prints the decoded object so no prior JWT experience is needed.

## Required Tools

Python with PyJWT installed in the container. Use `base64url` decoding through the library rather than writing a decoder by hand.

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
  A["Create header with alg HS256"] --> B["Create claims object"]
  B --> C["Encode both parts as base64url"]
  C --> D["Compute HMAC signature with secret key"]
  D --> E["Concatenate header.payload.signature"]
  E --> F["Send token to client"]
```

The signature covers the encoded header and payload. A change to either part invalidates the signature. The payload remains readable, which is why it must never contain secrets.

## Environment Setup

Create the lab folder and start the container.

```bash
mkdir -p ~/jwt-creation-lab && cd ~/jwt-creation-lab
docker compose up --build -d
docker compose exec app python issue.py
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the container and run the issue script. Record the full token string.
2. Split the token on the dot character and decode the first two parts with a standard base64url decoder. Confirm the header and payload are readable JSON.
3. Modify the payload of the unsigned token to change the subject. Confirm it is accepted by a naïve reader.
4. Use PyJWT's decode function with the correct key and confirm the signed token verifies.
5. Change one character in the signature and confirm verification fails.
6. Add `exp`, `iat`, `iss`, `aud`, `sub`, and `jti` with correct types. Confirm each appears in the decoded payload.
7. Issue a token with a short expiry and confirm decode rejects it after expiry.
8. Replace the strong key with a guessable one such as `secret`. Show that a guessed key verifies the token in the lab.
9. Write notes explaining which token parts are protected and which are only encoded.

## Commands and Code

A strong token uses a random key and standard claims.

```python
import jwt, secrets, time, os

KEY = os.environ.get("LAB_JWT_KEY") or secrets.token_urlsafe(48)

def issue(user):
    now = int(time.time())
    claims = {
        "sub": user,
        "iat": now,
        "exp": now + 900,
        "iss": "lab.issuer.local",
        "aud": "lab.api.local",
        "jti": secrets.token_hex(16),
    }
    return jwt.encode(claims, KEY, algorithm="HS256")

token = issue("lab-user")
print(token)
```

`HS256` is HMAC with SHA-256, defined in RFC 7518. `jti` gives the token a unique identifier that can support revocation.

Decode and verify with explicit expectations.

```python
payload = jwt.decode(
    token, KEY, algorithms=["HS256"],
    issuer="lab.issuer.local", audience="lab.api.local")
print(payload)
```

Passing an explicit algorithms list prevents algorithm confusion. Issuer and audience checks are separate validations.

A weak token has no signature.

```python
import base64, json

def weak_token(user):
    payload = base64.urlsafe_b64encode(
        json.dumps({"sub": user}).encode()).decode().rstrip("=")
    return "eyJhbGciOiJub25lIn0." + payload + "."

print(weak_token("lab-user"))
```

Anyone can rebuild this token with a different subject.

Inspect parts with a shell command using Python.

```bash
docker compose exec app python -c "import jwt,sys; print(jwt.decode(sys.argv[1], options={'verify_signature':False}))" 'PASTE_TOKEN'
```

## Expected Output

The output below is illustrative and was not captured from a live run. Token values are random.

A signed token looks like:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJsYWItdXNlciIsImV4cCI6MTc2NDE2NTAwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Decoded payload:

```json
{"sub": "lab-user", "iat": 1764164100, "exp": 1764165000, "iss": "lab.issuer.local", "aud": "lab.api.local", "jti": "9f2c...truncated"}
```

Changing one signature character makes `jwt.decode` raise `InvalidSignatureError`. The unsigned token can be rebuilt with `sub` set to any value and a naïve reader accepts it.

## Technical Explanation

A JSON Web Token has three parts separated by dots. The header is JSON describing the signing algorithm and token type. The payload is JSON containing claims. The signature is computed over the encoded header and encoded payload with a key. All three parts are base64url encoded, which makes them safe to place in URLs and headers.

Base64url encoding is not encryption. Anyone who holds the token can decode the header and payload. A token must therefore never carry passwords, secrets, or sensitive personal data. The only integrity guarantee comes from the signature.

HMAC SHA-256 uses a shared secret. The same key signs and verifies, so it must be known only to the issuer and the verifier. A key generated with a secure random source and at least 32 bytes is appropriate. A dictionary word is not.

Registered claims give standard meaning to common fields. `sub` is the subject. `iat` is the issued-at time. `exp` is the expiry. `iss` is the issuer. `aud` is the audience. `jti` is a unique token identifier. Numeric date claims must be numbers, not strings. Confusing a string for a number is a common implementation defect.

The unsigned `alg` value `none` exists in the specification for special cases. A verifier that accepts `none` treats any token as valid. Always pass an explicit algorithms list so only the intended algorithm is accepted. Never trust the token's own header to decide which algorithm to use.

An unsigned token illustrates the difference between encoding and signing. Changing the payload of a signed token changes the bytes the signature covers, so verification fails. Changing the payload of an unsigned token changes nothing that is checked.

JWTs are useful when a service needs to carry identity between components without a shared session store. They are less suitable when immediate revocation is required, because a signed token remains valid until it expires. A revocation list keyed by `jti` adds that capability.

Key management is part of token creation. An HMAC key shared by many services must be distributed securely and rotated periodically. During rotation, a verifier may need to accept tokens signed with the old key for a short window. A key identifier claim in the header lets the verifier select the right key. Without it, every service must switch keys at the same instant.

Asymmetric signing changes the trade-off. With RS256 or EdDSA, the issuer holds the private key and verifiers hold only the public key. A verifier that cannot sign cannot mint tokens. This is valuable when many independent services verify the same token. The cost is larger signatures and more key infrastructure.

Finally, consider what happens when a token leaks. A short expiry limits the window. A unique `jti` supports revocation. Auditing can record which token identifier was used for a sensitive action. All three are easier to add at creation time than after an incident, so include them in the initial design.

## Security Analysis

The root cause addressed is trusting a token whose integrity is not protected.

Prerequisites for a signed token are a strong secret, a maintained library, and a verifier that checks algorithm, expiry, issuer, and audience.

Impact of a weak token is identity spoofing. An attacker can change the subject and gain another user's rights.

Detection involves decoding tokens in transit and checking for `alg: none`, weak keys, missing expiry, and sensitive data in the payload.

Prevention guidance has four parts. Use a strong random key. Accept only an explicit algorithm. Include standard claims with correct types. Never place secrets in a payload.

Limitations include revocation difficulty and key distribution. A shared HMAC key must be available to every verifier, which broadens exposure. Asymmetric signing with RS256 or EdDSA keeps the private key with the issuer. Long-lived tokens increase the value of a stolen token.

Decide expiry before issuance and keep it short for access tokens. A token that lasts an hour is a much smaller prize than one that lasts a year. Refresh tokens can last longer, but they need the rotation and reuse detection covered in another lab. A token that never expires is a permanent credential and should be avoided.

Document who can sign. An HMAC key shared with a logging system, a test harness, or a third-party gateway is exposed to more people than intended. Use separate keys per environment and never reuse a production key in a lab. Check that your token issuer does not accept a key from a request parameter or a configuration file writable by an untrusted process.

## Verification

Confirm the header, payload, and signature are three dot-separated parts. Confirm decoding without verification shows readable JSON. Confirm verification with the correct key succeeds.

Confirm a changed signature fails. Confirm a changed payload fails. Confirm the unsigned token can be forged. Confirm expiry rejects an old token.

Confirm all six claims are present with correct types. Confirm the key is random and long. Record that the lab uses a dummy subject and a lab-only key.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Decode raises invalid signature | Key changed between issue and verify. | Use the same environment key in both commands. |
| Expired immediately | Clock mismatch or expiry set in milliseconds. | Use integer seconds from `time.time()`. |
| Algorithm confusion warning | Algorithms list not passed. | Pass `algorithms=["HS256"]` explicitly. |
| Payload shows secret data | You placed it there. | Move sensitive data to a server-side store. |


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

1. What are the three parts of a JWT?
2. Why is base64url encoding not a confidentiality control?
3. Why must a verifier pass an explicit algorithms list?
4. Which claims did you add and what does each mean?
5. Why does a signed token still need a revocation list for some applications?

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-26.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
