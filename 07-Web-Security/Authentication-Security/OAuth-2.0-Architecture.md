---
title: OAuth 2.0 Architecture
aliases:
  - OAuth 2.0 Framework
  - Delegated Authorization Architecture
tags:
  - web-security
  - authentication
  - oauth
  - authorization
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OAuth 2.0 Architecture

> [!info]+ Key idea
>
> OAuth 2.0 is an authorization framework that lets an application access a user's resources on another service without receiving the user's password. It works by issuing short-lived access tokens through a set of roles, endpoints, and grant types. OAuth 2.0 answers "what may this app do" and does not, by itself, answer "who is the user".

## 1. Fundamentals

### 1.1 The problem OAuth 2.0 solves

Before OAuth, a third-party application that wanted access to a user's data on another service had only one practical option: ask the user for that service's username and password. The application then stored those credentials and acted as the user. This pattern created serious problems.

The user gave a full credential to an application that did not need full control. The application could read everything the user could read. There was no way to limit the permission to a single action or a single resource. If any one application was breached, the attacker obtained the password to the original service. Revoking that access meant changing the password everywhere the user had reused it. There was no standard way to grant or revoke access without changing the password.

OAuth 2.0 was designed to remove this password-sharing problem. Instead of giving a password, the user grants limited access to an application. The service issues a token (a string that represents a permission) to the application. The token has a limited lifetime and a limited scope (a defined set of permissions). The user can revoke the token without changing the password.

### 1.2 Definition and purpose

OAuth 2.0 is an authorization framework defined by the Internet Engineering Task Force (IETF) in RFC 6749, published in October 2012. RFC 6749 obsoleted the earlier OAuth 1.0 protocol. The word "framework" matters. OAuth 2.0 does not define a single fixed protocol with one rigid message format. It defines a family of flows (called authorization grants) and a set of roles and endpoints. Implementations choose the grant that fits their situation.

The formal purpose stated in RFC 6749 is to enable a third-party application to obtain limited access to an HTTP service. It does this either on behalf of a resource owner by orchestrating an approval interaction, or by allowing the third-party application to obtain access on its own behalf.

> [!important]+ OAuth 2.0 is authorization, not authentication
>
> OAuth 2.0 decides what an application may do. It does not prove the identity of the user to the application. An access token is like a hotel key card: it opens a door, but it does not reliably say who is carrying it. OpenID Connect (defined in a separate specification) adds an identity layer on top of OAuth 2.0. See [[OpenID-Connect]] and the comparison in Section 5.1.

### 1.3 Short history and evolution

OAuth began as a draft in 2006, developed by a small group working on OpenID and social APIs. OAuth 1.0 was published as RFC 5849 in 2010. It required clients to sign every request with a cryptographic key, which was hard to implement correctly and caused interoperability problems. OAuth 2.0 replaced that signing requirement with transport security (HTTPS) and bearer tokens. This made the protocol simpler and more widely adopted, but it shifted security responsibility onto correct deployment of TLS and token handling.

RFC 6749 (2012) is the core. Subsequent RFCs extend it:

- RFC 6750 (2012) defines bearer token usage.
- RFC 6819 (2013) documents the threat model and security considerations.
- RFC 7636 (2015) adds Proof Key for Code Exchange (PKCE) for public clients.
- RFC 8252 (2017) gives best practices for native apps.
- RFC 8414 (2018) defines authorization server metadata.
- RFC 8628 (2019) defines the Device Authorization Grant.
- RFC 8707 (2020) defines resource indicators.
- RFC 8725 (2020) records JSON Web Token best practices.

An ongoing effort called OAuth 2.0 Security Best Current Practice, and a draft often called OAuth 2.1, consolidate stricter rules such as requiring PKCE for all authorization code clients. These are drafts or best-practice documents, not yet a replacement RFC, so this vault treats RFC 6749 as the normative core and cites the best-practice documents as guidance.

### 1.4 Essential terminology

Readers should learn these terms before exploring the architecture.

- Resource owner: the entity that owns the data and can grant access. Usually the end user.
- Client: the application requesting access. It may be a server, a browser app, a mobile app, or a device.
- Authorization server: the service that authenticates the resource owner and issues tokens.
- Resource server: the service that hosts the protected data and accepts access tokens.
- Access token: a string that represents the permission granted to the client.
- Refresh token: a longer-lived string used to obtain a new access token without asking the user again.
- Authorization grant: the evidence that the user approved the request. OAuth 2.0 defines several grant types.
- Scope: a string that names a specific permission, such as `read:profile`.
- Consent: the user's act of approving a requested set of scopes.

### 1.5 A simple everyday analogy

Imagine a hotel. A guest (the resource owner) goes to the front desk (the authorization server) and shows identification. The guest asks the desk to give a limited key card to a cleaning contractor (the client). The desk issues a card that opens only the room's door and only until noon. The contractor never learns the guest's password or identity document details. When noon arrives, the card stops working. The guest can ask the desk to cancel the card at any time. This is the essence of delegated authorization.

### 1.6 Where OAuth 2.0 is used

OAuth 2.0 appears in several common settings.

- Social login "Sign in with X" buttons, where the identity layer is actually OpenID Connect.
- Third-party applications that post content or read contacts with user permission.
- Command-line tools that obtain access to cloud APIs through a browser-based login.
- Machine-to-machine service calls using the Client Credentials grant, described in [[Client-Credentials-Flow]].
- Smart devices and TVs that display a code for the user to approve on another device, described in [[Device-Authorization-Grant]].

## 2. Architecture and Technical Internals

### 2.1 The four roles and their trust relationships

OAuth 2.0 defines four roles. The interaction between them forms the architecture.

| Role | Also called | Responsibility | Trusts |
|---|---|---|---|
| Resource owner | User, end user | Approves access to their data | Authorization server |
| Client | Application | Requests and uses tokens | Authorization server, resource server indirectly |
| Authorization server | Identity provider, IdP | Authenticates the user and issues tokens | Resource owner's credential, client registration |
| Resource server | API, protected resource | Validates tokens and serves data | Authorization server |

The client and the resource server do not necessarily trust each other directly. They are linked by a token that the authorization server issued. This separation is the key architectural idea. The resource server does not need to know the user's password. It only needs to verify that a token came from a trusted authorization server and carries the required permission.

### 2.2 Endpoints

An OAuth 2.0 deployment exposes several HTTP endpoints. RFC 6749 defines authorization and token endpoints. RFC 8414 adds a metadata endpoint, and other specifications add more.

- Authorization endpoint: the URL where the user is sent to authenticate and approve. It is used only in grants that involve the user (front channel). It uses `GET` and `POST`.
- Token endpoint: the URL where the client exchanges a grant for an access token. It is server-to-server (back channel) and uses `POST`.
- Resource endpoint: the protected API that accepts the access token.
- Metadata endpoint: a well-known URL that publishes the other endpoint addresses and capabilities, defined in RFC 8414 and OpenID Connect Discovery.
- Introspection endpoint: lets a resource server ask whether an opaque token is active, defined in RFC 7662. See [[Opaque-Tokens-and-Introspection]].
- Revocation endpoint: lets a client invalidate a token, defined in RFC 7009.

### 2.3 Front channel and back channel

Understanding the two communication channels is essential to understanding OAuth security.

The front channel passes through the user's browser. It is visible to the user and potentially to malicious scripts. It is used for the authorization request and the redirect carrying an authorization code. Because it passes through the browser, it is exposed to interception and injection. This is why the front channel carries only a short-lived authorization code, never a long-lived token.

The back channel is a direct server-to-server call from the client to the authorization server. It is not visible to the browser. The client authenticates itself here (when it is a confidential client) and exchanges the authorization code for tokens. Sensitive values belong on the back channel.

```mermaid
flowchart LR
  RO["Resource Owner and Browser"] --> AS["Authorization Server"]
  AS --> RO
  RO --> C["Client Application"]
  C --> AS
  C --> RS["Resource Server and API"]
  RS --> AS
```

In this diagram the browser-facing interactions (resource owner to authorization server, and authorization server back to the client through a redirect) are the front channel. The direct client-to-authorization-server exchange and the optional resource-server-to-authorization-server check are the back channel. Labeling the trust boundary helps readers see why some values must never travel through the browser.

### 2.4 The authorization grant abstraction

An authorization grant is the client's proof that the user approved access. RFC 6749 defines four core grants, and extensions define more.

- Authorization Code: the client receives a short-lived code and exchanges it at the token endpoint. This is the most common and most secure grant for most applications. See [[Authorization-Code-Flow]].
- Implicit: the token is returned directly in the URL fragment. This grant is deprecated in current best practice because tokens leak through browser history and referrer headers.
- Resource Owner Password Credentials: the client collects the user's password and sends it to the authorization server. This grant is deprecated because it preserves the very password-sharing problem OAuth was meant to solve.
- Client Credentials: the client acts on its own behalf, with no user. See [[Client-Credentials-Flow]].

Extensions include the Device Authorization Grant in RFC 8628 and the JWT Bearer grant in RFC 7523.

### 2.5 Access tokens and refresh tokens

The authorization server returns a JSON response at the token endpoint. A typical successful response looks like this. Note that all values shown are illustrative placeholders, not real tokens.

```json
{
  "access_token": "EXAMPLE-ACCESS-TOKEN-VALUE",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "EXAMPLE-REFRESH-TOKEN-VALUE",
  "scope": "read:profile read:email"
}
```

This JSON object has several important fields.

- `access_token` is the credential the client sends to the resource server.
- `token_type` is usually `Bearer`, meaning anyone who holds the token may use it. RFC 6750 defines how bearer tokens are sent.
- `expires_in` is the lifetime in seconds. Short lifetimes limit damage from theft.
- `refresh_token` is optional and lets the client obtain a new access token after expiry.
- `scope` states the granted permissions, which may be a subset of what was requested.

A client sends the access token to the resource server in the `Authorization` header, as defined by RFC 6750.

```http
GET /api/profile HTTP/1.1
Host: api.localhost
Authorization: Bearer EXAMPLE-ACCESS-TOKEN-VALUE
Accept: application/json
```

The resource server reads the header, validates the token, checks the scope, and returns the resource. It never sees the user's password.

### 2.6 Scopes and consent

Scope strings define the permission boundary. The client requests scopes in the authorization request. The authorization server presents them to the user during consent. The user approves or denies. The final token carries only the approved scopes. Scopes are the mechanism that makes OAuth access "limited" rather than total. Section 3 of [[OAuth-Scopes-and-Consent]] explains scope design in depth.

### 2.7 A complete request and response walkthrough

The following steps show the Authorization Code flow at the level of raw messages. This gives a concrete view of the architecture.

Step 1: the client redirects the browser to the authorization endpoint.

```http
GET /authorize?response_type=code&client_id=demo-client&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
scope=read%3Aprofile&state=xyz123 HTTP/1.1
Host: auth.localhost
```

Step 2: the user authenticates and approves. The authorization server redirects back with a code.

```http
HTTP/1.1 302 Found
Location: http://127.0.0.1:8000/callback?code=EXAMPLE-CODE&state=xyz123
```

Step 3: the client exchanges the code at the token endpoint over the back channel.

```http
POST /token HTTP/1.1
Host: auth.localhost
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=EXAMPLE-CODE&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&client_id=demo-client&
client_secret=EXAMPLE-SECRET
```

Step 4: the authorization server returns the token JSON shown earlier. The client then calls the resource server with the bearer header.

Each step is explained further in [[Authorization-Code-Flow]]. The architecture lesson here is the separation of roles: the authorization server authenticates, the client holds tokens, and the resource server validates them.

## 3. Security Analysis

### 3.1 The threat model

RFC 6819 catalogs the threats against OAuth 2.0. The architecture creates several attack surfaces.

- The front channel is exposed to the browser and to network observers. Codes can be intercepted if redirect URIs are weak.
- The client may be a public client that cannot keep a secret, such as a single-page app or mobile app.
- Bearer tokens are like cash: possession is enough to use them. There is no built-in proof of possession.
- Redirect URIs can be abused to send codes to an attacker.
- The `state` value can be omitted, allowing cross-site request forgery against the callback.
- Users can be tricked into approving scopes they did not intend.

### 3.2 Root causes of common failures

Most OAuth failures reduce to a few root causes.

1. Treating OAuth 2.0 as authentication. This leads applications to trust an access token as proof of identity. The fix is OpenID Connect with an ID token. See [[OpenID-Connect]] and [[ID-Tokens]].
2. Sending tokens through the front channel. The implicit grant and fragments leak tokens. The fix is Authorization Code with PKCE.
3. Weak redirect URI validation. Attackers register a URI they control or exploit open redirects. The fix is exact matching and an allowlist. See [[Redirect-URI-Validation]].
4. Missing or predictable `state`. This allows an attacker to inject their own code. The fix is a random, single-use `state` bound to the browser session. See [[State-and-Nonce]].
5. Long-lived or over-scoped tokens. This increases the value of a stolen token. The fix is short lifetimes, narrow scopes, and rotation.

### 3.3 Impact

A successful attack can let an attacker read or modify the user's data at the resource server, impersonate the user within the limits of the granted scopes, or escalate permissions by obtaining broader tokens. Because OAuth often sits at the center of single sign-on, a flaw can affect many connected applications.

### 3.4 Detection

Defensive teams can detect OAuth abuse through logging and monitoring.

- Log authorization requests with client ID, redirect URI, scopes, and `state`.
- Alert on token endpoint requests with mismatched redirect URIs.
- Monitor for many failed token exchanges from one client, which may indicate code brute force.
- Track refresh token reuse, which can signal token theft.
- Watch for consent approvals with unusual scopes or from unusual locations.

See [[Authentication-Logging]] for structured logging practice.

### 3.5 Prevention and mitigation

The core mitigations follow directly from the root causes.

- Always use HTTPS from end to end. RFC 6749 requires transport security for authorization and token endpoints.
- Prefer Authorization Code with PKCE for all clients that can use it. See [[PKCE]].
- Register redirect URIs exactly and compare them with exact string matching.
- Use cryptographically random `state` and `nonce` values.
- Keep access tokens short-lived and scopes minimal.
- Use refresh token rotation with replay detection.
- Validate tokens carefully, as described in [[JWT-Verification]].

### 3.6 Limitations of the framework

OAuth 2.0 is deliberately flexible, and that flexibility creates risk. The specification leaves many decisions to implementers: token format, token lifetime, client authentication method, exact error handling. Two deployments can be very different. A reader must never assume that "uses OAuth" means "is secure". The security depends on the chosen profile and the correct implementation of each validation step. The OAuth 2.0 Security Best Current Practice document exists precisely because early deployments made unsafe choices.

## 4. Practical Implementation

### 4.1 A minimal local authorization request builder

The following Python function builds an authorization URL. It is intended for a local lab at `127.0.0.1`. It shows the correct practice of generating a random `state` and encoding parameters.

```python
import secrets
import urllib.parse

def build_authorization_url(base, client_id, redirect_uri, scopes):
    state = secrets.token_urlsafe(32)
    params = {
        "response_type": "code",
        "client_id": client_id,
        "redirect_uri": redirect_uri,
        "scope": " ".join(scopes),
        "state": state,
    }
    return base + "?" + urllib.parse.urlencode(params), state
```

Purpose and explanation: this code creates the authorization endpoint URL and returns the `state` value so the caller can store it in the session. `secrets.token_urlsafe` produces a cryptographically random string, which is required for a safe `state`. `urllib.parse.urlencode` correctly escapes the redirect URI and scopes. The dependency is the Python standard library only. Expected output is a URL string and a random state string. A common error is to build the URL by string concatenation without encoding, which breaks when a redirect URI contains a colon or slash.

### 4.2 Vulnerable and corrected redirect handling

The next pair of code blocks shows a common mistake and its fix. The vulnerable version accepts any redirect URI supplied by the caller.

```python
# Vulnerable: trusts a caller-supplied redirect URI.
def vulnerable_callback(request_uri, code):
    redirect_to = request_uri           # attacker controlled
    return "Redirect to " + redirect_to + "?code=" + code
```

```python
# Corrected: compares against a fixed allowlist.
ALLOWED_REDIRECTS = {"http://127.0.0.1:8000/callback"}

def safe_callback(request_uri, code):
    if request_uri not in ALLOWED_REDIRECTS:
        raise ValueError("Unregistered redirect URI")
    return "Redirect to " + request_uri + "?code=" + code
```

The vulnerable function forwards the code to whatever address the caller supplies, which is exactly the open-redirect and code-interception problem described in RFC 6819. The corrected function uses an exact string comparison against a set of pre-registered URIs. In a real server the comparison must be a full exact match of scheme, host, port, and path, as discussed in [[Redirect-URI-Validation]]. These examples illustrate the logic only; they are not a complete web server.

### 4.3 A local token exchange with curl

The following command performs a token exchange against a server running on localhost. It is a template, not a captured result.

```bash
curl -s -X POST http://127.0.0.1:9000/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=EXAMPLE-CODE" \
  -d "redirect_uri=http://127.0.0.1:8000/callback" \
  -d "client_id=demo-client" \
  -d "client_secret=EXAMPLE-SECRET"
```

Purpose and flags: `-X POST` selects the token endpoint method; each `-d` adds one form parameter; `-s` suppresses progress output. The expected response is a JSON token object like the one in Section 2.5. Common errors include a mismatched redirect URI (the server must receive the exact URI used in the authorization request) and an expired code. No real output is shown here because it depends on a running local server; the reader should run the command against their own lab. Never point this command at a system you do not own.

### 4.4 Verification checklist for a local deployment

A reader can verify their own lab by checking the following.

1. The authorization URL contains a fresh random `state` on every attempt.
2. The token endpoint rejects a code when the redirect URI differs by even one character.
3. The token response includes `expires_in` and a limited `scope`.
4. The resource server rejects a request with no `Authorization` header.
5. The resource server rejects a token with the wrong scope.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 OAuth 2.0 versus OpenID Connect

This distinction is fundamental and often confused.

| Question | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Main purpose | Delegated authorization | Authentication plus authorization |
| What it returns | Access token | Access token plus ID token |
| Does it identify the user reliably | No | Yes, through the ID token |
| Standard scope | Arbitrary scopes such as `read:profile` | Standard `openid` scope is required |
| Key specification | RFC 6749 | OpenID Connect Core 1.0 |
| Typical use | Grant an app access to an API | Sign a user in to an application |

OpenID Connect (OIDC) is a thin identity layer built on OAuth 2.0. It reuses the authorization code flow but adds the mandatory `openid` scope, an ID token that is a signed JSON Web Token, and a UserInfo endpoint. A client that needs to know who the user is should use OIDC, not plain OAuth 2.0. If an application only needs to call an API on the user's behalf, OAuth 2.0 is sufficient. Section 2 of [[OpenID-Connect]] explains the identity additions in detail.

### 5.2 Authorization server metadata and discovery

Hard-coding endpoint URLs makes clients brittle. RFC 8414 defines a standard metadata document published at `/.well-known/oauth-authorization-server`. OpenID Connect Discovery defines a parallel document at `/.well-known/openid-configuration`. A client fetches the document and learns the authorization endpoint, token endpoint, JWKS URI, supported scopes, and supported grant types. See [[UserInfo-and-Discovery]].

### 5.3 Resource indicators

RFC 8707 introduced the `resource` parameter. Without it, an access token could be replayed at any resource server that accepts tokens from the same authorization server. The resource indicator binds the token to a specific audience (the intended API). This limits the damage of token theft and is a recommended practice in modern deployments.

### 5.4 Distributed and multi-service concerns

Large systems use one authorization server for many APIs. Key design choices include the following.

- Token format: self-contained JWTs reduce database lookups but are hard to revoke. Opaque tokens with introspection give strong control but add a network call. See [[Opaque-Tokens-and-Introspection]].
- Key management: signing keys must be rotated and published through JWKS. See [[JWKS]].
- Consistency: refresh token rotation and replay detection require shared state across instances.
- Multi-tenancy: each tenant may need its own issuer and keys, and clients must validate the `iss` claim against the expected issuer.

### 5.5 Research and current direction

Current work focuses on raising the baseline. The OAuth 2.0 Security Best Current Practice document recommends PKCE for all authorization code clients, forbids the implicit grant, and discourages the password grant. The draft called OAuth 2.1 collects these changes. The FIDO and WebAuthn communities are also exploring binding tokens to proof-of-possession keys, which would reduce the risk of bearer token theft. Readers should treat these as evolving guidance and verify the latest documents.

### 5.6 Trade-offs summary

OAuth 2.0 trades simplicity of client implementation for a heavier burden on deployment correctness. It removed signature requirements from clients but made TLS and token handling essential. It gives great flexibility through grants and scopes, but flexibility means two deployments can have very different security. The careful reader learns the normative RFC, then applies the best-practice guidance and validates every step.

## Summary

OAuth 2.0 is a delegated authorization framework built from four roles, a small set of endpoints, and several grant types. Its central idea is to replace password sharing with limited, revocable tokens. Its main risk is that it does not prove identity and relies on bearer tokens, so correct use of PKCE, exact redirect matching, random `state`, short lifetimes, and careful token validation is essential. OpenID Connect adds the identity layer that OAuth 2.0 lacks.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF, June 2018. Accessed 2026-11-26.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF, February 2020. Accessed 2026-11-26.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, November 2020. Accessed 2026-11-26.
- [The OAuth 2.0 Authorization Framework: Bearer Token Usage and Security Best Current Practice draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-security-topics/) — IETF OAuth Working Group. Accessed 2026-11-26.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation, November 2014. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
