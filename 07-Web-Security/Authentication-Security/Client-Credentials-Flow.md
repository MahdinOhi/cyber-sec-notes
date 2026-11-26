---
title: Client Credentials Flow
aliases:
  - Client Credentials Grant
  - Machine to Machine OAuth
tags:
  - web-security
  - authentication
  - oauth
  - service-authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Client Credentials Flow

> [!info]+ Key idea
>
> The Client Credentials grant lets an application obtain an access token using only its own identity, with no user involved. It is the correct OAuth 2.0 grant for machine-to-machine calls, but it requires strong protection of the client secret or a private-key credential.

## 1. Fundamentals

### 1.1 What makes this grant different

Most OAuth grants involve a resource owner who approves access. The Client Credentials grant does not. The client acts on its own behalf. There is no browser redirect, no login screen, and no consent step. The client authenticates to the authorization server and receives a token whose subject is the client itself.

RFC 6749 defines this grant in Section 4.4. It is intended for confidential clients and for backend processes that need to call an API without a user context. A nightly job that reads a report API is a typical example.

### 1.2 When to use it

Use the Client Credentials grant when:

- the application is a backend service or daemon;
- no user is present at the time of the call;
- the API permissions belong to the service, not to a person;
- the client can protect a secret or a private key.

Do not use it for a browser app or a mobile app, because those clients cannot keep a secret. Do not use it when the action must be attributed to a person, because no user identity is present. In that case use the Authorization Code flow described in [[Authorization-Code-Flow]].

### 1.3 Simple example

A billing service needs to read transactions from a payments API. The billing service is registered as a client with the authorization server. It sends its client ID and secret to the token endpoint with `grant_type=client_credentials`. The server returns an access token with the scope `read:transactions`. The billing service calls the payments API with that token. No human is involved.

### 1.4 Terminology

- Service account: an identity that represents a program rather than a person.
- Machine-to-machine (M2M): communication between two programs without human interaction.
- Client assertion: a signed JWT that proves the client's identity instead of a shared secret.
- Token audience: the API for which the token is intended.

## 2. Architecture and Technical Internals

### 2.1 The sequence

The flow has only two messages: a token request and a token response. The following diagram shows it.

```mermaid
flowchart LR
  C["Backend Client Service"] -->|"Token request with client credentials and scopes"| AS["Authorization Server"]
  AS -->|"Access token scoped to the service"| C
  C -->|"Bearer token on API call"| RS["Resource Server API"]
```

The direct client-to-server request is the only exchange. Because no browser is involved, the entire interaction is a back-channel call. The client must authenticate strongly.

### 2.2 Token request details

```http
POST /token HTTP/1.1
Host: auth.localhost
Content-Type: application/x-www-form-urlencoded
Authorization: Basic YmlsbGluZy1zZXJ2aWNlOkVYQU1QTEUtU0VDUkVU

grant_type=client_credentials&
scope=read%3Atransactions
```

Parameter meanings:

- `grant_type=client_credentials` selects this grant.
- `scope` is optional and lists requested permissions. Many servers apply a default set if it is omitted.
- The `Authorization: Basic` header carries the client ID and secret, encoded as base64. The value shown is illustrative only.

The server authenticates the client, checks that the requested scopes are allowed for that client registration, and returns a token.

### 2.3 Token response

```json
{
  "access_token": "EXAMPLE-M2M-ACCESS-TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "read:transactions"
}
```

Note that no refresh token is returned. RFC 6749 states that a refresh token should not be included for this grant. When the token expires, the client simply requests a new one using its credentials again. This is safe because the client can authenticate at any time.

### 2.4 Stronger client authentication with a JWT assertion

A shared secret can leak. RFC 7523 defines a profile where the client signs a JSON Web Token (JWT) with its private key and sends it as a client assertion. The authorization server holds only the public key. This avoids sending a reusable secret over the network.

```json
{
  "iss": "billing-service",
  "sub": "billing-service",
  "aud": "http://auth.localhost/token",
  "exp": 1790000000,
  "iat": 1789999640,
  "jti": "unique-request-id"
}
```

Explanation of claims: `iss` and `sub` identify the client, `aud` binds the assertion to the token endpoint, `exp` and `iat` limit its lifetime, and `jti` is a unique identifier that lets the server reject replay. The JWT is signed with the client's private key using a strong algorithm such as RS256 or ES256. The server verifies the signature with the registered public key.

### 2.5 Token subject and audit identity

A token from this grant has no end user. The subject is the client. Resource servers and logs should record the client ID clearly so that audit trails attribute the action to the service. If a human accountability trail is required, the service should pass an additional context value in a separate header that the API logs.

## 3. Security Analysis

### 3.1 Secret leakage

The main risk is theft of the client secret. A leaked secret lets an attacker mint tokens for the service. Mitigations include storing the secret in a secrets manager, rotating it, restricting source IP ranges where possible, and using a signed JWT assertion instead of a shared secret.

### 3.2 Over-scoped tokens

Because there is no user to approve scopes, the client registration is the only control on permission. A developer who grants broad scopes to the service creates a high-value token. Use least privilege and separate registrations for separate jobs.

### 3.3 Token audience confusion

If the authorization server issues a token with no audience restriction, a compromised API could accept a token meant for another API. Use resource indicators from RFC 8707 and require the resource server to check the audience claim.

### 3.4 Replay of client assertions

A signed JWT assertion can be stolen and replayed. The `exp`, `iat`, and `jti` claims limit the window. The server must store recently seen `jti` values and reject duplicates. This is similar to nonce handling in OpenID Connect.

### 3.5 Detection

Monitor the token endpoint for requests from unexpected IPs, for secret use at unusual times, for many token requests in a short period, and for assertion replay. Alert on scope escalation attempts. See [[Authentication-Logging]].

### 3.6 Limitations

The grant has no user context, no consent, and no proof that a specific human initiated the action. It is not suitable for end-user sign-in. It also depends entirely on the client's ability to protect its credential.

## 4. Practical Implementation

### 4.1 Requesting a token with curl

The following template runs against a local server. All values are illustrative.

```bash
curl -s -X POST http://127.0.0.1:9000/token \
  -u "billing-service:EXAMPLE-SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d grant_type=client_credentials \
  -d scope=read:transactions
```

Explanation: the `-u` flag supplies HTTP Basic credentials. Each `-d` adds a form field. The expected response is the token JSON from Section 2.3. No real output is shown because it depends on a running lab server. Common errors are a wrong secret, a scope not allowed for the client, and a missing `grant_type`.

### 4.2 Requesting a token in Python

```python
import os
import requests

def get_service_token(token_url):
    response = requests.post(
        token_url,
        auth=(os.environ["SERVICE_CLIENT_ID"], os.environ["SERVICE_CLIENT_SECRET"]),
        data={"grant_type": "client_credentials", "scope": "read:transactions"},
        timeout=10,
    )
    response.raise_for_status()
    return response.json()["access_token"]
```

Explanation: the function reads credentials from environment variables, uses the `requests` library for the POST, sets a timeout to avoid hanging, and raises on HTTP errors. The dependency is `requests`. Expected output is an access token string. A common error is to hard-code the secret in source code or to omit the timeout.

### 4.3 Vulnerable and corrected secret handling

Here is a vulnerable pattern.

```python
# Vulnerable: secret stored in source code.
CLIENT_SECRET = "hardcoded-secret-123"
```

Here is the corrected pattern.

```python
# Corrected: secret loaded from environment or secret manager.
import os
CLIENT_SECRET = os.environ["SERVICE_CLIENT_SECRET"]
```

The vulnerable secret is exposed to anyone who reads the repository. The corrected version loads it at runtime. In production, prefer a secrets manager with rotation over plain environment variables.

### 4.4 Lab verification checklist

1. Confirm the token endpoint rejects a request with no client authentication.
2. Confirm it rejects a scope not registered for the client.
3. Confirm no refresh token is returned.
4. Confirm the resource server rejects the token when the audience is wrong.
5. Confirm a rotated secret invalidates the old credential.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Workload identity and short-lived credentials

Cloud platforms now offer workload identity, where a service receives a signed identity document that it exchanges for tokens. This removes long-lived static secrets entirely. It is the modern successor to the shared client secret and fits well with the JWT client assertion pattern.

### 5.2 Separate registrations per service

An enterprise should register each service separately with its own credential and scopes. Sharing one credential across many services makes revocation and attribution difficult. A registry of clients with owners and expiry dates is part of good identity governance.

### 5.3 Caching tokens safely

A service should cache its token until shortly before expiry rather than requesting one per call. The cache must be in memory or a protected store, never in logs. A safety margin avoids using a token at the exact moment it expires.

### 5.4 Interaction with API gateways

An API gateway may terminate OAuth for backend services. The gateway authenticates callers and passes a signed identity header to internal services. This pattern centralizes token validation but moves trust to the gateway, so the internal network must be protected. See `API-Security/REST-API-Authentication.md` in this vault for more on gateway patterns.

### 5.5 Standards direction

RFC 7523 provides the JWT client assertion profile. RFC 8707 provides audience restriction. The OAuth 2.0 Attestation-Based Client Authentication draft explores hardware-backed proof for clients, which would further reduce secret risk. These developments point toward replacing shared secrets with cryptographic identity.

## 6. Worked Examples and Deeper Analysis

### 6.1 Comparison with other grants

Choosing the wrong grant is a common design error. The following table compares the major grants.

| Grant | User present | Credential used | Typical use |
|---|---|---|---|
| Authorization Code with PKCE | Yes | User login plus code verifier | Web, mobile, and browser apps |
| Client Credentials | No | Client secret or signed assertion | Backend services and daemons |
| Device Authorization | Yes, on another device | User code entered on second device | TVs, consoles, command-line tools |
| Implicit, deprecated | Yes | None, token in fragment | Legacy single-page apps |
| Password, deprecated | Yes | User password given to client | Legacy native apps |

The Client Credentials grant is the only core grant with no user interaction. That makes it simple but also means it cannot express user consent or user attribution. If an operation must be tied to a person, use a user-based grant.

### 6.2 Designing service identities

A service identity should be as narrow as possible. Give each service its own client registration with its own scopes. Avoid a shared "platform" credential used by many jobs. A shared credential makes it impossible to revoke access for one job without breaking the others, and it weakens audit attribution.

Name service clients clearly, for example `billing-reader` rather than `app1`. Record an owner and an expiry date for each registration. Review the list periodically and remove unused clients. This is identity governance applied to machines rather than people.

### 6.3 Token caching and lifetime

A service should not request a token for every API call. Cache the token in memory and reuse it until shortly before expiry. A safety margin of a few seconds avoids using a token at the exact moment it expires. When the token expires, request a new one with the same client credential.

The cache must never be written to disk in plain text or included in debug output. In a container, keep it in process memory. If the service restarts, simply obtain a fresh token. There is no refresh token to preserve for this grant, which simplifies the design.

### 6.4 Case study: leaked secret in a repository

A developer commits a client secret to a source repository. An attacker scans public repositories, finds the secret, and calls the token endpoint. The attacker obtains a token with the service's scopes and reads the protected API. The root cause is secret storage, not a flaw in OAuth. The fix is to revoke the secret immediately, generate a new one, store it in a secrets manager, and add secret scanning to the build pipeline. Moving to a signed client assertion would also remove the reusable secret.

### 6.5 Case study: cross-API token replay

A service obtains a token intended for a reporting API. A second API at the same provider accepts any token from that issuer without checking the audience. An attacker who obtains the token can use it at the second API, which may have more powerful endpoints. The fix is twofold: the client requests a resource indicator as defined in RFC 8707, and each resource server checks the audience claim. Both sides matter.

### 6.6 Workload identity and modern alternatives

Cloud platforms now offer workload identity, where a workload receives a short-lived signed document from the platform and exchanges it for an access token. This removes long-lived static secrets. The pattern maps cleanly onto the JWT client assertion from RFC 7523. The main difference is that the signing key is managed by the platform rather than by the application team.

For on-premise systems, a hardware security module can hold the client private key used for assertions. The public key is registered with the authorization server. This gives strong protection without depending on a cloud provider.

### 6.7 Testing the grant in a local lab

1. Register a confidential client on a local authorization server with scope `read:transactions`.
2. Confirm a token request with no credentials is rejected.
3. Confirm a token request with a wrong secret is rejected.
4. Confirm a token request for an unregistered scope is rejected.
5. Confirm the token response contains no refresh token.
6. Call a local resource server with the token and confirm access is granted.
7. Call a second resource server with a different audience and confirm access is denied.

Record the actual responses. Do not present invented output as captured evidence. If a step cannot be completed, note that it is untested.

### 6.8 Common implementation errors

- Shipping the client secret inside a browser or mobile application. Fix: use a user-based grant with PKCE.
- Hard-coding the secret in source code. Fix: load from a secret manager.
- Requesting broad scopes because it is convenient. Fix: register and request only what the service needs.
- Omitting a timeout on the token request. Fix: set a bounded timeout.
- Treating the token as an ID token. Fix: there is no user identity in this grant.
- Logging the token response. Fix: redact token fields.

Each error has a direct negative test, so a small local suite can catch them before deployment.

## 7. Design Review Checklist

Before deploying this grant, a reviewer should confirm the following points.

1. No user identity is required for the operation. If it is, use a user-based grant.
2. The client is a confidential backend service, not a browser or mobile app.
3. The credential comes from a secret manager or a hardware-backed key, not source code.
4. The registration grants only the scopes the service actually uses.
5. The token audience is restricted to the target API.
6. The service caches tokens in memory and refreshes before expiry.
7. Token endpoint requests have a bounded timeout and structured error handling.
8. Logs include the client ID but redact credentials and tokens.
9. Alerting covers unusual token request volume and new source addresses.
10. A rotation and revocation procedure exists and has been tested.

Each point can be verified in a local lab by registering a test client on `127.0.0.1` and exercising the negative cases. Do not point these tests at a production provider. Record observed results only and mark anything not run as untested.

## 8. Final Notes

A final point about attribution deserves emphasis. Because this grant has no user, every action taken with its token is attributed to the service. If many services share one credential, an incident cannot be traced to a specific one. This is both an audit problem and an incident response problem. Give each service its own identity and include that identity in structured logs at both the authorization server and the resource server.

Another point concerns rotation. When a credential is rotated, there is usually an overlap window where both old and new credentials work. Keep that window short and monitor use of the old credential during it. If the old credential is used after the service has switched to the new one, that is a strong signal of theft.

A service should also plan for credential expiry. If a secret has a rotation date, set a reminder well in advance and test the rotation procedure in a staging environment. An expired secret discovered during an incident is much harder to fix than one rotated on schedule.

## Summary

The Client Credentials grant is the right tool for backend services that call APIs without a user. It exchanges the client's own credential for a scoped access token, with no browser and no refresh token. Its security rests on protecting that credential, using least-privilege scopes, restricting the token audience, and monitoring token endpoint activity.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework, Section 4.4](https://www.rfc-editor.org/rfc/rfc6749#section-4.4) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 7523: JWT Profile for OAuth 2.0 Client Authentication and Authorization Grants](https://www.rfc-editor.org/rfc/rfc7523) — IETF, February 2015. Accessed 2026-11-26.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF, February 2020. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, October 2012. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
