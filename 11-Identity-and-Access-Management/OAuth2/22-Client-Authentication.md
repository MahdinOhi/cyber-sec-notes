---
title: Client Authentication
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - client-authentication
  - token-endpoint
  - secrets
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Client Authentication

> [!info]+ Key idea
>
> Client authentication proves to the authorization server that the application calling the token endpoint is the registered client. Confidential clients authenticate with a secret or a private key; public clients cannot keep a secret and use PKCE instead. Never place a client secret in browser code or a mobile application.

## 1. Introduction: two different identities

OAuth 2.0 involves two distinct identities. The resource owner is usually a person who grants access. The client is the application that receives the delegation. Confusing these identities is one of the most common errors in OAuth implementations.

When a user logs in at the authorization server, the server authenticates the user. That is user authentication, and in OpenID Connect it produces an ID token. When the client calls the token endpoint to exchange an authorization code, the server may also need to authenticate the client. That is client authentication, and it produces an access token bound to the client.

The need for client authentication comes from the nature of the authorization code. A code is a bearer credential for a short time. Anyone who holds the code and can satisfy the token endpoint requirements can obtain an access token. If the client is a confidential server application, the authorization server can require a secret that only that application knows. If the client is a browser or mobile application, no secret can be kept safely, so the protocol uses other controls.

> [!warning]+ Do not build an authorization server from scratch
>
> Client authentication involves secret storage, constant-time comparison, key management, and replay defence. Use a maintained authorization server such as Keycloak, ORY Hydra, or a managed identity provider. The code in this note illustrates client-side usage and review checks, not a do-it-yourself server.

## 2. Confidential and public clients

RFC 6749 divides clients by their ability to keep a credential secret.

A confidential client runs on a server that the client owner controls. A web application with a backend, a command-line tool with a protected credential store, and a service running on a managed host are confidential clients. They can hold a client secret or a private key.

A public client runs in an environment where users can inspect the code and storage. Browser applications, mobile applications, and desktop applications are public clients. Shipping a secret in such an application is pointless: an attacker can extract it from the binary or the JavaScript bundle. RFC 9700 requires public clients to use PKCE, and it requires that they not authenticate with a static secret.

The distinction is about the execution environment, not about the importance of the application. A mobile banking app is still a public client, because the app package is in the user's hands.

## 3. Registration and metadata

Before a client can authenticate, it registers with the authorization server. Registration produces a `client_id`, which is public, and may produce a credential, which is not. The client registration record also contains allowed redirect URIs, allowed grant types, allowed scopes, and the authentication method the client will use.

RFC 8414 defines Authorization Server Metadata at `/.well-known/oauth-authorization-server`. The metadata document lists endpoints and supported features, including `token_endpoint_auth_methods_supported` and `token_endpoint_auth_signing_alg_values_supported`. A client library reads this document so that deployment does not depend on hardcoded endpoint URLs. See [[09-Authorization-Server-Metadata]].

## 4. Authentication methods

### 4.1 client_secret_basic

The client sends its identifier and secret in the HTTP Basic Authorization header on the token request. The header value is `Base64(client_id:client_secret)` after URL-encoding each component when needed. This is the default method in RFC 6749 and remains common.

```http
POST /token HTTP/1.1
Host: as.example.test
Authorization: Basic bGFiLXdlYi1jbGllbnQ6c2VjcmV0LXZhbHVlLWZyb20tc2VjcmV0LXN0b3Jl
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=8xLOxBtZp8
&redirect_uri=https%3A%2F%2Fapp.example.test%2Foauth%2Fcallback
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

Explanation: the Authorization header carries the credential, not the body. Putting it in the header keeps it out of URLs and reduces accidental logging in request bodies. Use TLS always.

### 4.2 client_secret_post

The client sends `client_id` and `client_secret` as form fields in the request body. This is less preferred because request bodies are more often logged by intermediaries, but it is still permitted. Prefer Basic unless the authorization server requires post.

### 4.3 client_secret_jwt

The client proves possession of its secret by signing a JSON Web Token (JWT) with HMAC using the secret as the key. The JWT is sent as a client assertion. This avoids sending the secret itself on the wire. It is defined in RFC 7523 together with private_key_jwt.

### 4.4 private_key_jwt

The client holds a private key and sends a signed JWT assertion. The authorization server validates the signature with the client's registered public key. No shared secret exists. This is a strong method for service-to-service clients, and it supports key rotation through registration of several public keys.

The assertion contains claims such as `iss` (the client identifier), `sub` (the client identifier), `aud` (the token endpoint or issuer), `iat`, `exp`, and `jti` (a unique identifier for replay protection). All claims must be validated by the server.

### 4.5 mutual TLS client authentication

The client presents an X.509 certificate during the TLS handshake. RFC 8705 defines `tls_client_auth`, where the authorization server maps the certificate subject or SAN to a registered client, and `self_signed_tls_client_auth`, where a self-signed certificate is bound to the registration. Mutual TLS can also bind the resulting access token to the certificate, so a stolen token cannot be used without the certificate. See [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

### 4.6 Public clients: no authentication

Public clients send only `client_id` and rely on PKCE to bind the code exchange to the original request. The authorization server must not accept a static secret from a public client. Some servers issue rotating secrets to native applications through platform attestation, but that requires platform-specific infrastructure and is outside the basic model.

```mermaid
flowchart TD
    A["Token endpoint request arrives"] --> B{"Client type"}
    B -->|"Confidential"| C{"Configured method"}
    C -->|"Secret"| D["Verify secret with constant-time comparison"]
    C -->|"Private key JWT"| E["Verify signature, claims, jti"]
    C -->|"mTLS"| F["Validate certificate against registration"]
    B -->|"Public"| G["Require valid PKCE verifier and exact redirect"]
    D --> H["Issue tokens"]
    E --> H
    F --> H
    G --> H
```

The diagram shows that authentication and PKCE are alternative ways to satisfy different risks. Confidential clients still benefit from PKCE, because it protects against code injection even when a secret exists.

## 5. Security analysis

| Threat | Mechanism | Mitigation |
|---|---|---|
| Client impersonation | Attacker uses another client's identifier and secret | Strong secret or key, secure storage, registration binding |
| Secret leakage in source control | Secret committed to a repository | Environment variables or secret manager, pre-commit scanning |
| Secret leakage in logs | Secret in URL or body log | Use Basic header or JWT assertion, redact logs |
| Brute force at token endpoint | Attacker guesses a weak secret | High-entropy generated secrets, rate limiting, account lockout policy |
| Replay of client assertion | Attacker resends a captured assertion | Short `exp`, unique `jti`, server-side replay cache |
| Downgrade to none | Attacker omits credentials | Server enforces registered authentication method |
| Token replay by client impersonator | Stolen bearer token used elsewhere | Sender-constrained tokens (DPoP or mTLS) |

The most common real-world failure is not a broken cryptographic method. It is a secret stored in a place the attacker can read. Fix storage before debating which method is strongest.

## 6. Practical implementation

### 6.1 Confidential Flask client with Authlib

This example uses Flask and Authlib with the client secret supplied through an environment variable. The code assumes a registered confidential client with `client_secret_basic`.

```python
import os
from flask import Flask, session, redirect, url_for, request
from authlib.integrations.flask_client import OAuth

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET_KEY"]

oauth = OAuth(app)
oauth.register(
    name="lab_as",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ["OAUTH_CLIENT_SECRET"],
    client_secret_method="client_secret_basic",
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
    client_kwargs={"scope": "read:profile"},
)


@app.route("/login")
def login():
    return oauth.lab_as.authorize_redirect(
        url_for("callback", _external=True), state=os.urandom(24).hex()
    )


@app.route("/oauth/callback")
def callback():
    token = oauth.lab_as.authorize_access_token()
    session["token"] = token
    return redirect("/profile")
```

Explanation: `client_secret` is read from the environment at process start. In production, load it from a secret manager such as HashiCorp Vault, AWS Secrets Manager, or Azure Key Vault rather than a `.env` file. `client_secret_method` fixes the authentication method so a server cannot be tricked into a weaker one. Authlib constructs the Basic header and performs the token request.

Prerequisites: Python 3.10+, Flask 3.x, Authlib 1.x. Install with `pip install flask authlib`. The authorization server must publish metadata and register the exact callback URL. This code is `NOT_TESTED` here.

Expected output format: a successful callback stores a token dictionary with at least `access_token`, `token_type`, and `expires_in`. A failure raises an OAuth error that should be caught and returned as a generic error page, not a stack trace.

### 6.2 Private key JWT client assertion

For a higher-assurance service client, use a private key JWT. The maintained `authlib` library can construct the assertion; `cryptography` generates and stores the key in a lab. In production, keep the private key in a hardware security module or a managed key store.

```python
import os
import time
import uuid
import jwt  # PyJWT

CLIENT_ID = os.environ["OAUTH_CLIENT_ID"]
TOKEN_ENDPOINT = os.environ["OAUTH_TOKEN_ENDPOINT"]
PRIVATE_KEY = os.environ["OAUTH_CLIENT_PRIVATE_KEY_PEM"]


def make_client_assertion() -> str:
    now = int(time.time())
    payload = {
        "iss": CLIENT_ID,
        "sub": CLIENT_ID,
        "aud": TOKEN_ENDPOINT,
        "iat": now,
        "exp": now + 60,
        "jti": str(uuid.uuid4()),
    }
    return jwt.encode(payload, PRIVATE_KEY, algorithm="RS256")


def exchange_code(code: str, verifier: str, redirect_uri: str) -> dict:
    import requests

    response = requests.post(
        TOKEN_ENDPOINT,
        data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": redirect_uri,
            "code_verifier": verifier,
            "client_id": CLIENT_ID,
            "client_assertion_type": (
                "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"
            ),
            "client_assertion": make_client_assertion(),
        },
        timeout=10,
    )
    response.raise_for_status()
    return response.json()
```

Explanation: the private key never leaves the client. The assertion lives for 60 seconds and carries a unique `jti` so the server can detect replay. The `aud` claim is the token endpoint, which prevents an attacker from replaying the assertion at another endpoint. Dependencies: PyJWT, requests, cryptography for key generation. Install with `pip install PyJWT requests cryptography`. Load the PEM from a secret store; the environment variable here is a placeholder for that mechanism, not a literal key.

Common errors: an incorrect `aud` value is rejected by strict servers; clock skew between client and server makes `iat` appear in the future; an expired assertion produces an `invalid_client` response.

### 6.3 Express client with openid-client

```javascript
import { Issuer } from "openid-client";

const issuer = await Issuer.discover(process.env.OAUTH_ISSUER);
const client = new issuer.Client({
  client_id: process.env.OAUTH_CLIENT_ID,
  client_secret: process.env.OAUTH_CLIENT_SECRET,
  token_endpoint_auth_method: "client_secret_basic",
  redirect_uris: [process.env.OAUTH_REDIRECT_URI],
  response_types: ["code"],
});

const tokens = await client.grant({
  grant_type: "authorization_code",
  code,
  redirect_uri: process.env.OAUTH_REDIRECT_URI,
  code_verifier,
});
```

Explanation: `openid-client` is a maintained OAuth 2.0 and OIDC client library for Node.js. It reads discovery metadata, builds the request, and validates the response. Dependencies: Node 20+, `openid-client`. Install with `npm install openid-client`. Keep credentials in environment variables injected by the deployment platform. This snippet is `NOT_TESTED` here.

## 7. Advanced considerations

### 7.1 Secret rotation

Rotate client secrets on a fixed schedule and immediately after a suspected leak. A smooth rotation registers a second secret, updates clients, then removes the first secret. During the overlap, both secrets work. Keep the overlap short. Log which secret identifier was used so that the old one can be removed confidently.

Private key JWT clients rotate keys by registering a new public key and keeping the old one until all clients have switched. The JWT header `kid` selects the key. Replay caches must be shared across server instances, or a captured assertion could be accepted twice on different nodes.

### 7.2 Client authentication and token audience

Client authentication answers who is calling the token endpoint. It does not determine which API the resulting token may access. Audience restriction is a separate control implemented with the resource indicator parameter (RFC 8707) and JWT `aud` claims. See [[23-Token-Audience-and-Issuer]] and [[34-Token-Expiration-and-Audience]]. A perfectly authenticated client can still obtain a token that is accepted by the wrong API if audience checks are missing.

### 7.3 Workload identity and federation

Cloud workloads often use short-lived credentials from a platform metadata service instead of long-lived client secrets. OpenID Connect federation or JWT assertions issued by the cloud platform let a workload authenticate without a stored secret. The authorization server must validate the issuer, audience, signature, and lifetime of the platform token before trusting it. This pattern is increasingly common in zero-trust designs and is described in the machine identity notes in `11-Identity-and-Access-Management/IAM-Fundamentals/`.

### 7.4 Interaction with sender-constrained tokens

Client authentication protects the token endpoint. It does not protect a resource server from a stolen access token. DPoP (RFC 9449) and mTLS-bound tokens (RFC 8705) bind the token to a key or certificate so that possession of the token alone is insufficient. A high-value deployment should use strong client authentication plus sender-constrained tokens; these are complementary layers.

### 7.5 Deprecated practices

Do not use ROPC (resource owner password credentials) to avoid client authentication. RFC 9700 says ROPC MUST NOT be used. Do not embed a secret in a mobile application and call it confidential. Do not accept an unauthenticated client at the token endpoint unless it is a registered public client using PKCE. Do not trust the `client_id` in a request as proof of identity; it is a public identifier.

## 8. Common mistakes and misconceptions

- Believing that `client_id` is a secret. It is not; it appears in URLs.
- Shipping the same secret in every copy of a mobile application.
- Using a secret generated by a human instead of a random generator.
- Logging the Basic Authorization header at debug level.
- Accepting whichever authentication method the client offers, instead of enforcing the registered method.
- Confusing user authentication with client authentication. An ID token proves the user's authentication event; it does not authenticate the client at the token endpoint.
- Assuming client authentication replaces PKCE. PKCE also protects code injection, which client authentication does not address.

## 9. Summary

Client authentication binds a token request to a registered application. Choose the method from the client's environment: a secret or key for confidential server clients, no secret plus PKCE for public clients. Store credentials outside source code, rotate them, enforce the registered method, and combine the control with audience validation and sender-constrained tokens. Use a maintained authorization server rather than implementing the endpoint yourself.

## 10. How client authentication evolved

Early OAuth 2.0 deployments treated the client secret as a simple password stored in an application configuration file. That model worked for a server-side web application with one deployment, but it broke down as clients multiplied. Single-page applications had nowhere to hide a secret. Mobile applications could be reverse engineered. Services needed to authenticate without a human-managed password. The ecosystem responded with several layers of guidance.

RFC 6749 introduced the confidential and public distinction and the Basic authentication method. RFC 7523 added JWT client assertions, allowing a client to prove possession of a key without sending a shared secret. RFC 8705 added mutual TLS, which ties authentication to a certificate and can bind the resulting token to the same certificate. RFC 9449 added DPoP, a proof-of-possession mechanism that works for browser and mobile clients without requiring a client certificate. RFC 9700 (BCP 240, January 2025) collected the deployment rules: public clients must not use static secrets, confidential clients should use PKCE as well as authentication, and authorization servers must enforce the registered authentication method.

The trend is clear. Static shared secrets are the weakest method, and the industry is moving toward key-based or proof-of-possession methods. That does not mean every deployment must immediately migrate. It means a new deployment should prefer private key JWT or mutual TLS when the client is a server, and PKCE plus DPoP when the client is public.

> [!note]+ Standards status
>
> RFC 8705 and RFC 9449 are published RFCs and can be deployed today. Check current product support before choosing them, because not every authorization server or API gateway implements both. An OAuth 2.1 draft exists but is not a final specification; do not cite it as a standard.

## 11. Secret storage in practice

A client secret is a long-lived credential. Treat it like a privileged account password.

Use a secret manager rather than a configuration file committed to a repository. Common choices include HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, Google Secret Manager, and Kubernetes Secrets backed by an encryption provider. Inject the value into the process environment at startup. Do not write it to disk in plaintext, and do not expose it through a debugging endpoint.

Generate secrets with a cryptographically secure random generator. A 32-byte random value encoded as base64url is a reasonable baseline. Never derive a secret from a password, a user name, or a timestamp. Never reuse a secret across environments or clients.

Limit who can read the secret. In an orchestrated environment, use workload identity so the deployment pipeline can fetch the secret without a human holding it. Restrict access with policies, and log each read. Rotate on a schedule and after any incident that might have exposed the value.

Do not confuse a client secret with an access token. A secret authenticates the client at the token endpoint and is long lived. An access token authorizes API calls and is short lived. If a secret appears in an API request header, something is wrong.

## 12. Worked example of client impersonation

The following lab scenario shows why client authentication matters. Use only synthetic clients and an isolated authorization server.

Setup: a confidential client `lab-web-client` is registered with `client_secret_basic`. An attacker creates a look-alike application that uses the same `client_id` but no secret.

Step 1: the attacker starts an authorization flow with `client_id=lab-web-client`, a redirect URI they control that is registered for their own client, and no PKCE challenge. A permissive authorization server that checks only the `client_id` issues a code.

Step 2: the attacker calls the token endpoint with the stolen code. A server that enforces client authentication rejects the request because the Basic header is missing or wrong. A server that accepts unauthenticated requests for a confidential client issues an access token to the attacker.

Step 3: if the server also fails to bind the code to a redirect URI and PKCE challenge, the attacker may be able to replay a code obtained from the legitimate client. The combination of failures produces a full account takeover.

The fix is layered. Enforce the registered authentication method at the token endpoint. Bind each code to one client identifier, one exact redirect URI, and one PKCE challenge. Validate state at the client. Use issuer identification. No single control is sufficient, but together they close the path.

Detection: monitor the token endpoint for requests where the `client_id` in the body does not match the authenticated client from the Basic header or certificate. Alert on repeated `invalid_client` responses from one source. Review registration changes for new redirect URIs added to privileged clients.

## 13. Validation checklist for reviewers

Use these questions when reviewing a client or an authorization server configuration.

1. Is the client correctly classified as confidential or public for its execution environment?
2. Does the registration record state one specific authentication method?
3. Does the token endpoint reject requests that omit the required credential?
4. Is the secret or private key stored outside the codebase and outside the image?
5. Is the Basic header used instead of body fields, and are logs redacted?
6. For JWT assertions, are `iss`, `sub`, `aud`, `iat`, `exp`, and `jti` all validated?
7. Is there a replay cache for client assertions shared across all server instances?
8. Are secrets rotated on a schedule, with an overlap window and clear ownership?
9. Do public clients use PKCE with S256 and no static secret?
10. Are sender-constrained tokens enabled for high-value resource servers?
11. Are failed authentication attempts logged without exposing the submitted credential?
12. Is the authorization server a maintained product rather than custom code?

A single "no" in items 3, 8, or 9 should block deployment. The other items warrant a documented remediation plan.

## 14. Testing client authentication in a lab

In an authorized lab with a local authorization server and synthetic clients, perform these checks.

- Send a token request with the correct code but no Basic header. Expect `invalid_client`.
- Send a token request with a wrong secret. Expect `invalid_client` and a log entry without the submitted value.
- Send a valid JWT assertion twice. Expect the second request to fail because `jti` was replayed.
- Change the `aud` claim of a valid assertion. Expect rejection.
- Present a valid secret for client A with `client_id` of client B in the body. Expect rejection.
- For a public client, omit PKCE. Expect rejection under RFC 9700 rules.
- Rotate a secret with overlap and confirm both values work during the window, then confirm the retired value fails.

Record the HTTP status, error code, and whether a token was issued. Do not record secrets or tokens. These are `NOT_TESTED` procedures here; run them in [[Local-Authorization-Server-Lab]] or an equivalent isolated environment.

## 15. Relationship to the token lifecycle

Client authentication occurs at one point in the token lifecycle: the exchange of an authorization code, or a direct grant such as client credentials. It does not validate the token later at the resource server. That separation is deliberate. The resource server usually cannot verify a client secret, and it should not need to. Instead it validates the token's signature or introspection result, issuer, audience, and lifetime.

```mermaid
flowchart TD
    A["Client registration with credential"] --> B["Authorization request"]
    B --> C["Authorization code issued"]
    C --> D["Token request with client authentication"]
    D --> E["Access token and refresh token issued"]
    E --> F["Resource server validates token"]
    F --> G["Refresh request with client authentication"]
    G --> H["Rotation and revocation checks"]
```

The diagram shows that authentication repeats on refresh in many deployments. A confidential client authenticates again when it exchanges a refresh token, so a party that steals only the refresh token cannot necessarily use it. Public clients rely on refresh token rotation and sender constraints instead. See [[24-Refresh-Token-Rotation]] and [[40-Refresh-Token-Handling]].

## References

- [RFC 6749 — The OAuth 2.0 Authorization Framework, Sections 2.3 and 4.1.3](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7523 — JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication](https://www.rfc-editor.org/rfc/rfc7523) — IETF. Accessed 2026-11-27.
- [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 8414 — OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [Authlib Documentation — Client Authentication](https://docs.authlib.org/en/latest/client/) — Authlib project. Accessed 2026-11-27.
- [openid-client Documentation](https://github.com/panva/openid-client) — Panva and contributors. Accessed 2026-11-27.
