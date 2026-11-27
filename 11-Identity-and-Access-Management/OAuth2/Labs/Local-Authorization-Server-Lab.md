---
title: Local Authorization Server Lab
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - lab
  - authorization-server
  - keycloak
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Local Authorization Server Lab

> [!info]+ Key idea
>
> This lab builds an isolated OAuth 2.0 authorization server and a sample client on a local network. It uses synthetic users and a maintained product, so the reader can observe real authorization requests and token responses without touching a production identity system.

## Lab Title

Local Authorization Server with a Registered Confidential Client

## Objective

By the end of this lab the reader will be able to deploy a local authorization server, register a confidential client with an exact redirect URI, disable legacy grants, obtain an access token with the authorization code and PKCE flow, and inspect the resulting requests and responses. The reader will also verify that wildcard redirect URIs and the Resource Owner Password Credentials grant are rejected.

## Difficulty

Intermediate. The reader needs basic Linux commands, Docker, and familiarity with HTTP requests. No prior authorization server administration experience is required.

## Estimated Duration

90 to 120 minutes, including image download time.

## Prerequisites

- A Linux or macOS host, or Windows with Docker Desktop and WSL2.
- Docker 24 or newer and Docker Compose v2.
- Python 3.10 or newer with `pip`.
- A browser for the interactive authorization step.
- Basic understanding of the roles described in [[02-Resource-Owner-Client-AS-RS]].

## Environment

The lab runs entirely on a local Docker network using the synthetic domain `as.lab.test`. No external identity provider is involved. All user accounts are created inside the lab and contain no real personal data.

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.0
    command: start-dev --http-port=8080
    environment:
      KEYCLOAK_ADMIN: lab-admin
      KEYCLOAK_ADMIN_PASSWORD: ${LAB_ADMIN_PASSWORD}
    ports:
      - "8080:8080"
    networks:
      - oauth-lab

networks:
  oauth-lab:
    driver: bridge
```

Explanation: the environment variable `LAB_ADMIN_PASSWORD` is supplied from a local `.env` file that is never committed. The container publishes port 8080 only on the host loopback interface in a hardened setup. The image tag is a lab baseline; check the current release before repeating the lab.

## Required Tools

- Docker Engine and Docker Compose v2.
- `curl` for HTTP requests.
- Python 3.10+ with `authlib`, `flask`, and `requests`, installed with `pip install authlib flask requests`.
- A text editor for the compose file and Python client.
- `openssl` for generating any local certificates, if TLS is added.

## Setup Instructions

1. Create a working directory such as `oauth-lab` and place the compose file from the Environment section into `docker-compose.yml`.
2. Create a `.env` file with a single line `LAB_ADMIN_PASSWORD=<a long random value generated locally>`. Do not reuse a password from another system. Add `.env` to `.gitignore`.
3. Start the server with `docker compose up -d` and wait for the log message indicating that the server is listening.
4. Open `http://localhost:8080` and sign in to the administration console with the synthetic administrator account.
5. Create a realm named `lab-realm`. Create a user named `lab-user` with a locally generated password. Create a second user named `other-user` for injection tests.
6. Create a confidential client named `lab-web-client`. Set the redirect URI to the exact string `http://localhost:9000/oauth/callback`. Disable the implicit flow and the Resource Owner Password Credentials grant. Enable the authorization code flow and PKCE.
7. Create a client scope named `read:profile` as a custom scope and assign it to the client.
8. Start the sample client application described in the Commands and Code section on port 9000.

> [!warning]+ Authorized lab only
>
> Keep the server bound to the local host. Do not expose port 8080 to the internet. Use only synthetic users and passwords generated for this lab.

## Test Identities

| Identity | Purpose | Credential source |
|---|---|---|
| `lab-admin` | Administration console | Generated value in `.env` |
| `lab-user` | Normal authorization flow | Locally generated, stored in the lab password manager |
| `other-user` | Code injection demonstration | Locally generated, stored in the lab password manager |
| `lab-web-client` | Confidential client | Secret copied into the client environment only |

No real credentials, tokens, or personal data appear in this lab.

## Step-by-Step Procedure

1. Confirm the server metadata endpoint returns a document containing `authorization_endpoint`, `token_endpoint`, and `issuer`.
2. Open the client login page in a browser. Observe the redirect to the authorization endpoint. Note the `state`, `code_challenge`, `code_challenge_method`, `redirect_uri`, `client_id`, and `scope` parameters in the browser network panel.
3. Sign in as `lab-user` and approve consent if prompted.
4. Observe the redirect back to `http://localhost:9000/oauth/callback` with `code` and `state`.
5. Confirm in the application log that the token exchange used the PKCE verifier and client authentication.
6. Call a test user-info endpoint with the access token and observe the subject claim.
7. Attempt a token request with the Resource Owner Password Credentials grant. Confirm the server rejects it.
8. Attempt an authorization request with a redirect URI that differs only by a trailing slash. Confirm rejection by exact matching.
9. Repeat the login with `other-user` and confirm that the resulting subject differs.

## Commands and Code

Purpose: provide a minimal Flask client that performs the authorization code flow with PKCE and prints sanitized request details.

Prerequisites: the authorization server from Setup, Python 3.10+, and the dependencies listed above.

```python
import os
import secrets
import hashlib
import base64
from flask import Flask, redirect, request, session
from authlib.integrations.flask_client import OAuth

app = Flask(__name__)
app.secret_key = os.environ["LAB_FLASK_SECRET"]
oauth = OAuth(app)
oauth.register(
    name="lab",
    client_id=os.environ["LAB_CLIENT_ID"],
    client_secret=os.environ["LAB_CLIENT_SECRET"],
    server_metadata_url="http://localhost:8080/realms/lab-realm/.well-known/openid-configuration",
    client_kwargs={"scope": "read:profile"},
)


def pkce():
    verifier = secrets.token_urlsafe(48)
    digest = hashlib.sha256(verifier.encode()).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
    return verifier, challenge


@app.route("/login")
def login():
    verifier, challenge = pkce()
    state = secrets.token_urlsafe(32)
    session.update(verifier=verifier, state=state)
    return oauth.lab.authorize_redirect(
        "http://localhost:9000/oauth/callback",
        state=state,
        code_challenge=challenge,
        code_challenge_method="S256",
    )


@app.route("/oauth/callback")
def callback():
    if request.args.get("state") != session.pop("state", None):
        return "state mismatch", 400
    token = oauth.lab.authorize_access_token(code_verifier=session.pop("verifier"))
    session["token"] = token
    return f"token type: {token.get('token_type')}, expires in: {token.get('expires_in')}"
```

Explanation: the verifier and state stay in the server-side session. The callback checks state before exchange. The response deliberately omits token values. This code is `NOT_TESTED` in this environment; run it in the lab.

```bash
export LAB_CLIENT_ID=lab-web-client
export LAB_CLIENT_SECRET='<value copied from the lab client settings>'
export LAB_FLASK_SECRET='<locally generated random value>'
flask --app client.py run --port 9000
```

## Expected Results

The metadata request succeeds. The authorization request contains an S256 challenge and a random state. The callback contains a code and the same state. The token response contains a bearer access token, a token type, and an expiry value. The ROPC request returns an `invalid_grant` or unsupported-grant error. The trailing-slash redirect request returns an `invalid_request` error. All rejected requests produce no token.

## Technical Explanation

The lab demonstrates the roles in OAuth 2.0. The authorization server authenticates the synthetic user and issues a code. The client exchanges the code with the verifier and its own secret. PKCE binds the code to the client instance; state binds the response to the browser session; exact redirect matching keeps the code on the registered path; client authentication proves the client's identity at the token endpoint.

Disabling ROPC and implicit follows RFC 9700 (BCP 240, January 2025), which states that ROPC MUST NOT be used and the implicit grant SHOULD NOT be used. The full set of controls is summarised in [[30-RFC-9700-OAuth-Security-BCP]].

## Verification

1. Confirm the client received a token only after state validation succeeded.
2. Confirm that removing state from the callback URL causes a 400 response and no token request.
3. Confirm that changing the redirect URI by one character causes rejection at the authorization endpoint.
4. Confirm that a token request using the ROPC grant is rejected.
5. Confirm that the client secret is not present in the browser network panel.

Record each result with a timestamp and status code. Do not record token values.

## Troubleshooting

- If the metadata URL returns 404, confirm the realm name and that the server is fully started.
- If the token endpoint returns `invalid_client`, confirm the client secret and the authentication method.
- If the callback returns `invalid_grant`, confirm that the redirect URI strings match exactly and that the code has not already been used.
- If PKCE verification fails, confirm that the challenge was computed with SHA-256 and base64url without padding.
- If the browser blocks the callback, confirm that the client is listening on port 9000.

## Security Considerations

Use synthetic identities only. Keep the server bound to loopback. Never commit the `.env` file. Delete the lab realm when the work is complete. Do not reuse the generated passwords or secrets in another environment. Do not add real user accounts or connect the lab to a production directory.

## Cleanup

Stop the containers with `docker compose down -v`. Delete the `.env` file and any token files created by the client. Remove the virtual environment if it was created only for this lab. Confirm that port 8080 and port 9000 are no longer listening.

## Review Questions

1. Which parameter binds the authorization response to the browser session?
2. Which value never leaves the client during the PKCE flow?
3. Why is exact redirect URI matching required instead of a prefix check?
4. What request proves client identity at the token endpoint?
5. Why does RFC 9700 prohibit the Resource Owner Password Credentials grant?

### Extension Activities

1. Enable refresh token rotation for the client and observe that each refresh returns a new refresh token. Present the old value again and confirm that the family is revoked.
2. Register a second client with a different redirect URI and confirm that a code issued to one client is rejected at the other client's token endpoint.
3. Enable issuer identification in authorization responses and observe the `iss` parameter in the callback.
4. Configure a sender-constrained token mechanism if the server supports it and confirm that a stolen token without the proof is rejected.
5. Disable the authorization code grant temporarily and confirm that legacy grants cannot be used as a fallback.

Record status codes and event categories only. Do not record token values.

### Background Notes

A maintained authorization server is used because client authentication, code binding, key management, and replay detection are easy to get wrong. RFC 9700 (BCP 240, January 2025) is the current security baseline. RFC 6749 defines the protocol roles, RFC 7636 defines PKCE, and RFC 8414 defines the metadata document that the client reads at startup.

The lab deliberately disables the implicit grant and ROPC. RFC 9700 states that the implicit grant SHOULD NOT be used and ROPC MUST NOT be used. A product that cannot disable them should be replaced or isolated from production use.

> [!note]+ Illustrative output
>
> All responses described in this lab are illustrative. No commands were executed in this environment, and code examples are `NOT_TESTED`. Version-specific console steps may differ between releases.

### Additional Review Questions

6. Which metadata field advertises the token endpoint?
7. Why should the administrator password come from an environment variable?
8. What happens when a code is presented twice?
9. Which control prevents a code from being delivered to an attacker-controlled URL?
10. Why is a local realm preferable to a shared test tenant?

### Case Study 1: Wildcard Registration

A developer registers a wildcard redirect URI for a staging client. An attacker finds a forwarding page on that host and receives a code through it. After the registration is replaced with an exact string, the same request is rejected at the authorization endpoint. Record the status codes, not the code value.

### Case Study 2: Legacy Grant Rejection

The client attempts the Resource Owner Password Credentials grant and receives an error. RFC 9700 states that ROPC MUST NOT be used. A product that cannot disable ROPC should be replaced or kept out of production.

### Case Study 3: Issuer Identification

Enable issuer identification in authorization responses and observe the `iss` parameter in the callback. Confirm that the client checks it against the expected issuer for the transaction. This is one defence against mix-up attacks. See [[27-Mix-Up-Attacks]].

### Operational Notes

Keep the server bound to loopback. Never commit the `.env` file. Use synthetic users and locally generated passwords. All responses described here are illustrative and the code is `NOT_TESTED`.

### Detailed Verification Matrix

| Check | Expected result | Meaning on failure |
|---|---|---|
| Metadata endpoint reachable | JSON with issuer and endpoints | Realm or server not ready |
| Authorization request has S256 challenge | Yes | Client not using PKCE |
| Callback state matches stored value | Yes | Transaction binding broken |
| Token exchange includes client auth | Yes | Client misclassified |
| ROPC request rejected | Error | Legacy grant still enabled |
| Trailing-slash redirect rejected | Error | Exact matching not enforced |
| Client secret absent from browser | Yes | Secret leaked to frontend |

Record status codes and error categories only. These procedures are `NOT_TESTED` here.

### Extended Case Study

A team deploys the lab client to a staging host and copies the client secret into a JavaScript configuration file so that a browser-only variant can use it. The secret is now public. The correct response is to reclassify the variant as a public client, remove the secret, and enable PKCE. A client's type is determined by its execution environment, not by the developer's intent.

### Additional Operational Notes

Keep the server bound to loopback. Use synthetic users and locally generated passwords. Rotate the lab administrator password if the container is exposed accidentally. Delete the realm when the work is complete. Confirm that no real credentials were used at any step.

### Additional Technical Notes

The metadata document is the client's source of truth for endpoints. A client that hardcodes endpoint URLs breaks when the realm configuration changes. Authlib reads the metadata URL and discovers the authorization, token, and revocation endpoints from it.

Client authentication method is registered, not negotiated on each request. A token request that omits the configured credential is rejected. A confidential client that sends its secret in a JavaScript bundle is a public client in practice and should be reclassified.

Exact redirect URI matching is enforced as a string comparison. A trailing slash, a different port, or a different host all cause rejection. Add a negative test for each variation.

### Additional Verification

Confirm that a callback with an unknown state produces no token request. Confirm that a code issued to one client is rejected at another client's token endpoint. Confirm that the client secret is absent from the browser network panel. Record status codes only. These procedures are `NOT_TESTED` here.

### Practice Questions With Answers

1. Which metadata field lists the token endpoint? `token_endpoint`.
2. Why use an environment variable for the administrator password? To keep it out of source control.
3. What happens when a code is used twice? The second request is rejected.
4. Which control prevents delivery to an attacker URL? Exact redirect URI registration and matching.
5. Why keep the lab local? To avoid affecting real identities.
6. Why disable ROPC? RFC 9700 says it MUST NOT be used.
7. What does the `iss` parameter do? It identifies the authorization server that produced a response.
8. Why use a maintained server? Client authentication and key management are error prone.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7636 — Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [Keycloak Documentation](https://www.keycloak.org/documentation) — Red Hat. Accessed 2026-11-27.
- [Authlib Documentation](https://docs.authlib.org/en/latest/) — Authlib project. Accessed 2026-11-27.
