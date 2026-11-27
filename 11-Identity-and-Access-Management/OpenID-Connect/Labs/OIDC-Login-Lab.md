---
title: OIDC Login Lab
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - lab
  - pkce
  - login
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc7636
  - https://www.rfc-editor.org/rfc/rfc9700
---

# OIDC Login Lab

> [!info]+ Key idea
>
> This lab runs a complete authorization code flow with PKCE against the local provider. The reader observes state, nonce, and the PKCE verifier at each step, then proves that a code cannot be exchanged without the verifier.

## Lab Title

OIDC Login Lab

## Objective

Implement and observe a complete OpenID Connect login using the authorization code flow with PKCE. Generate state, nonce, and a code verifier, exchange the code, validate the ID token, and test that replay and missing verifier attempts are rejected. By the end, the reader can explain what each value protects.

## Difficulty

Advanced. The reader should have completed [[OIDC-Provider-Setup-Lab]] and read [[35-OIDC-Login-Flow]], [[25-Nonce-and-Auth-Time]], and [[15-Authorization-Code-with-PKCE]].

## Estimated Duration

75 to 120 minutes.

## Prerequisites

- The local provider from [[OIDC-Provider-Setup-Lab]] is running.
- A confidential client named `synthetic-client` is registered with redirect address `http://localhost:9000/callback`.
- The synthetic users `alice-test` and `bob-test` exist.
- Python 3.9 or later with `requests` and `PyJWT` installed.
- A browser for completing the interactive login.
- The configuration values are available as environment variables, never as literals in source.

> [!warning]+ Authorized practice only
>
> Use only the local provider and synthetic identities. Do not point this code at a production provider, and do not paste real tokens, codes, or secrets into notes or shared terminals.

## Environment

The lab uses two local components. A small Python web application listens on port 9000 and implements the login endpoints. The provider listens on port 8080. The browser moves between them.

```mermaid
flowchart TD
  B["Browser on localhost"] --> A["Client app on port 9000"]
  B --> P["Provider on port 8080"]
  A --> P
  A --> S["Server-side session store"]
  S --> N["State nonce and PKCE verifier"]
  P --> T["Authorization code and ID token"]
```

The client stores the per-request values in its session and sends only the PKCE challenge to the provider. The provider never sees the verifier until the token request.

## Required Tools

- Python 3.9 or later.
- `requests` and `PyJWT` installed with `python -m pip install requests PyJWT`.
- `Flask` installed with `python -m pip install Flask`.
- A browser.
- `curl` for optional direct inspection of the callback.

Install dependencies in a virtual environment to keep the lab isolated. On Windows, activate the environment with the `Scripts\Activate.ps1` script; on Linux or macOS, use `bin/activate`.

## Setup Instructions

Set the configuration from the provider setup lab. The secret is read from the environment at run time.

```bash
export OIDC_ISSUER="http://localhost:8080/realms/synthetic"
export OIDC_CLIENT_ID="synthetic-client"
export OIDC_CLIENT_SECRET="<from your local secret store>"
export OIDC_REDIRECT_URI="http://localhost:9000/callback"
export OIDC_JWKS_URI="$OIDC_ISSUER/protocol/openid-connect/certs"
export SESSION_SIGNING_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
```

Replace the placeholder for the secret with the value generated during client registration. Do not write it into a file that can be committed. On Windows PowerShell, use `$env:OIDC_ISSUER = "..."` for each variable.

Create a virtual environment and install dependencies.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install requests PyJWT Flask
```

Expected output is the pip installation log. An error means Python or pip is not on the path.

## Test Identities

| Principal | Username | Email | Purpose |
|---|---|---|---|
| Test user A | `alice-test` | `alice-test@example.invalid` | Main successful login |
| Test user B | `bob-test` | `bob-test@example.invalid` | Cross-user comparison |
| Administrator | `lab-admin` | none | Provider configuration only |

All values are synthetic. Use the reserved `.invalid` domain for addresses.

## Step-by-Step Procedure

1. Start the client application on port 9000.
2. Open `http://localhost:9000/login` in the browser.
3. Observe that the client generated state, nonce, and a verifier before the redirect. Record only the fact that they were generated; do not paste their values into shared notes.
4. The browser redirects to the provider. Sign in as `alice-test`.
5. The provider redirects to `http://localhost:9000/callback` with a code and state.
6. The client checks state, exchanges the code with the verifier, and validates the ID token.
7. The client prints a successful login page showing the synthetic subject.
8. Repeat the callback with the same code and confirm the provider rejects it.
9. Repeat with a modified state and confirm the client rejects it.
10. Attempt a token exchange without the verifier and confirm rejection.
11. Sign in as `bob-test` in a new browser session and confirm the subject changes.

## Commands and Code

Purpose: implement the login endpoints. Prerequisites: the setup above. Dependencies: Flask, requests, PyJWT. The code reads all values from environment variables and stores per-request values in a server-side dictionary suitable for a lab.

```python
import base64
import hashlib
import os
import secrets
import time
import jwt
import requests
from flask import Flask, session, redirect, request

app = Flask(__name__)
app.secret_key = os.environ["SESSION_SIGNING_KEY"]
app.config.update(SESSION_COOKIE_HTTPONLY=True, SESSION_COOKIE_SAMESITE="Lax")

ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
CLIENT_SECRET = os.environ["OIDC_CLIENT_SECRET"]
REDIRECT_URI = os.environ["OIDC_REDIRECT_URI"]
JWKS_URI = os.environ["OIDC_JWKS_URI"]
flows = {}

def b64url(data):
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")

@app.route("/login")
def login():
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)
    verifier = secrets.token_urlsafe(32)
    challenge = b64url(hashlib.sha256(verifier.encode("ascii")).digest())
    flows[state] = {
        "nonce": nonce, "verifier": verifier, "expires": time.time() + 300
    }
    meta = requests.get(
        ISSUER.rstrip("/") + "/.well-known/openid-configuration", timeout=10
    ).json()
    params = {
        "response_type": "code", "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI, "scope": "openid profile email",
        "state": state, "nonce": nonce,
        "code_challenge": challenge, "code_challenge_method": "S256",
    }
    query = "&".join(f"{k}={requests.utils.quote(str(v))}" for k, v in params.items())
    return redirect(meta["authorization_endpoint"] + "?" + query)

@app.route("/callback")
def callback():
    state = request.args.get("state", "")
    code = request.args.get("code", "")
    record = flows.pop(state, None)
    if record is None or time.time() > record["expires"]:
        return "Invalid login flow", 400
    meta = requests.get(
        ISSUER.rstrip("/") + "/.well-known/openid-configuration", timeout=10
    ).json()
    token_response = requests.post(
        meta["token_endpoint"],
        data={
            "grant_type": "authorization_code", "code": code,
            "redirect_uri": REDIRECT_URI,
            "code_verifier": record["verifier"],
            "client_id": CLIENT_ID, "client_secret": CLIENT_SECRET,
        },
        timeout=10,
    )
    if token_response.status_code != 200:
        return "Token exchange failed", 400
    tokens = token_response.json()
    keys = requests.get(JWKS_URI, timeout=10).json()["keys"]
    kid = jwt.get_unverified_header(tokens["id_token"]).get("kid")
    key_data = next(k for k in keys if k.get("kid") == kid)
    key = jwt.algorithms.RSAAlgorithm.from_jwk(key_data)
    claims = jwt.decode(
        tokens["id_token"], key, algorithms=["RS256"],
        issuer=ISSUER, audience=CLIENT_ID,
        options={"require": ["iss", "sub", "aud", "exp", "iat"]},
    )
    if claims.get("nonce") != record["nonce"]:
        return "Nonce mismatch", 400
    return "Signed in as " + claims["sub"]

if __name__ == "__main__":
    app.run(port=9000)
```

Explanation. The `/login` route creates the three values and stores them keyed by state. It sends only the S256 challenge to the provider. The `/callback` route consumes the record, checks state implicitly by lookup, exchanges the code with the verifier, and validates the token before showing the subject.

Expected output format is a page containing `Signed in as alice-test`. Error handling: an invalid flow returns HTTP 400; a token exchange failure returns HTTP 400. Security considerations: values are held server-side, the secret comes from the environment, and no token is logged. Limitations: the session store is a dictionary and the flow does not create an application session; [[38-OIDC-Session-Creation]] adds that step.

Run the application with `python app.py`. On Windows, use `python app.py` in PowerShell with the environment variables set for that session.

## Expected Results

- The browser reaches the provider login page.
- After signing in as `alice-test`, the callback shows `Signed in as alice-test`.
- The ID token has a valid signature from a published key.
- The issuer and audience values match configuration.
- Reusing the same code produces a token exchange failure.
- A callback with a modified state produces `Invalid login flow`.
- An exchange without the verifier produces a token exchange failure.
- Signing in as `bob-test` shows that subject instead.

These outcomes assume the provider version from the setup lab. Provider error messages differ; record the status code rather than relying on exact wording.

## Technical Explanation

PKCE binds the code exchange to the client that started the flow. The client generates a verifier and derives a challenge with SHA-256. Only the challenge goes through the browser. An attacker who intercepts the code cannot exchange it because they do not have the verifier. RFC 7636 defines the mechanism and RFC 9700 requires it for public clients and recommends it for confidential clients.

State binds the callback to a browser session. The provider returns the same value it received. A client that receives a response with an unexpected state stops before exchanging the code. This prevents an attacker from injecting a foreign response into a login.

Nonce binds the ID token to the request. It is copied into the token by the provider and checked after validation. A token from another login carries a different nonce and is rejected.

Code exchange happens server to server. The browser never sees the client secret or the verifier. The redirect address sent at exchange must equal the one sent at authorization, which the provider enforces.

### Common Implementation Pitfalls

A frequent mistake is storing the PKCE verifier in the browser session as a plain cookie value. That would expose it to script and defeat the purpose of the challenge. Keep the verifier in the server-side flow record and send only the challenge. If your application is a single-page application with no server, use a maintained client library that manages the verifier in memory.

Another mistake is using a different redirect address at the authorization and token endpoints. The provider must see the identical string in both requests. A trailing slash or an added query parameter at exchange time will produce an invalid grant error. The same rule applies to the post-logout redirect address, described in [[OIDC-Logout-Lab]].

A third pitfall is reading the authorization response before checking state. A response that arrives with an error parameter and no code should still be handled through the same state check. If the state is missing or unknown, stop. An attacker can craft a callback URL and hope the application exchanges a code that belongs to another flow.

### Scope and Consent Choices

The authorization request asks for `openid`, `profile`, and `email` in this lab. The `openid` scope is required for an ID token. The other two request profile attributes that the UserInfo endpoint may return. A provider may show a consent screen listing these scopes; approve it as the synthetic user.

Keep scope requests narrow. Every extra scope increases the data carried in tokens and the information exposed if a token leaks. If the application does not display a name or email, request only `openid`. [[04-Claims-and-UserInfo]] explains how scopes map to claims.

### Token Storage After Login

The harness in this lab returns the subject directly and does not build an application session. A real application creates a session after validation, using the steps in [[38-OIDC-Session-Creation]]. The access token may be kept in a server-side store for API calls, but it must not be placed in a browser-readable cookie or in local storage.

A refresh token, if requested, is long lived and deserves stronger protection. RFC 9700 requires refresh tokens for public clients to be sender-constrained or rotated. For a confidential client, keep the refresh token in the protected store and rotate it according to provider policy.

## Verification

Run the following checks and record each result.

1. Inspect the `/login` redirect URL and confirm it contains `code_challenge_method=S256`.
2. Confirm the verifier is not present in the authorization URL.
3. Confirm the callback checks the state before any token request.
4. Confirm the token exchange sends `code_verifier`.
5. Confirm ID token validation passes issuer and audience options.
6. Confirm the nonce comparison happens after validation.
7. Replay a code and confirm rejection.

A useful diagnostic command inspects the ID token header after a successful login. Use a synthetic token only.

```bash
export OIDC_ID_TOKEN="<synthetic token from the lab>"
python -c "import os,jwt; print(jwt.get_unverified_header(os.environ['OIDC_ID_TOKEN']))"
```

Expected output is a header object with `alg` and `kid`. Decoding the header is diagnostic only; it is not validation. [[21-JWT-Structure-and-JOSE]] explains the structure.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Invalid redirect address | URI mismatch | Copy the registered value exactly |
| Token exchange returns 401 | Wrong client secret | Read the secret from the environment |
| Token exchange returns invalid grant | Code reused or verifier wrong | Start a new login |
| Audience error | Wrong client identifier | Confirm `OIDC_CLIENT_ID` |
| Issuer error | Wrong realm or trailing slash | Copy issuer from discovery |
| Nonce mismatch | Session record lost | Restart the login flow |

Work through one cause at a time. A single value such as a trailing slash can produce an error that looks like a key problem.

## Security Considerations

Keep all values synthetic. Do not print the code, verifier, nonce, or token to a shared terminal. The lab uses plain HTTP on loopback; that is acceptable only here. Production clients must use HTTPS and exact redirect addresses.

The client secret is read from the environment. Do not place it in source. If it is exposed, generate a new secret in the provider and update the environment.

The flow record expires after five minutes. An abandoned login leaves no usable value. In production, use a shared store with atomic access so that concurrent logins do not overwrite each other.

Never treat a decoded token as validated. The code in this lab performs signature verification and claim checks before showing the subject.

## Cleanup

Stop the client application with `Ctrl+C`. Clear the environment variables in the shell or close the terminal. If you saved a token to a temporary file, delete it.

```bash
rm -f /tmp/lab-id-token.txt
```

Keep the provider container running for the next labs. When the whole series is complete, follow the cleanup steps in [[OIDC-Provider-Setup-Lab]].

## Review Questions

1. Why does the verifier travel only to the token endpoint?
2. What attack does state prevent?
3. What attack does nonce prevent?
4. Why must the redirect address match exactly at both endpoints?
5. Why is a reused code rejected?
6. Why is decoding the ID token not sufficient before showing the subject?
7. What changes when the client is public rather than confidential?

### Extended Practice

Add a second client registration with the same redirect address but a different client identifier. Sign in with that client and confirm that the original client rejects the token at the audience check. This demonstrates that a valid signature does not make a token yours.

Add two concurrent logins in separate browser tabs. Confirm that each flow keeps its own state, nonce, and verifier. If one login fails, the store is keyed incorrectly. This is a common bug when a single record is kept per user rather than per flow.

Finally, change the provider to use the plain PKCE method temporarily and observe that the challenge equals the verifier. Restore S256 immediately. The observation explains why the plain method is unsafe and why RFC 9700 wants downgrade protection.

### Related Reading

The OAuth 2.0 domain covers the underlying code grant at `OAuth2/14-Authorization-Code-Grant.md` and PKCE at `OAuth2/15-PKCE.md`. [[04-Claims-and-UserInfo]] explains the claims used in the returned token, and [[37-UserInfo-Retrieval]] shows how to fetch additional attributes after the login succeeds.

### Notes on Evidence

All output described in this lab is illustrative. No commands were executed against a live service while writing this note. The code is `NOT_TESTED`. Record your own observed results in a local lab report with the provider version and the synthetic identities used.

## References

- [OpenID Connect Core 1.0, Section 3.1](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [Flask documentation](https://flask.palletsprojects.com/) — Flask contributors. Accessed 2026-11-27.
