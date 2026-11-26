---
title: OAuth 2.0 Roles
aliases:
  - OAuth Roles
  - OAuth Participants
tags:
  - web-security
  - authentication
  - oauth
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OAuth 2.0 Roles

> [!info]+ Key idea
>
> OAuth 2.0 divides a transaction among four roles: resource owner, client, authorization server, and resource server. Understanding which role holds which secret and which role makes which decision is the key to reasoning about OAuth security.

## 1. Fundamentals

### 1.1 Why roles matter

A protocol is easier to understand when each participant has a clear job. OAuth 2.0 assigns four jobs. The design goal is to avoid giving any one participant more power than it needs. The resource owner keeps the password. The client holds a limited token. The authorization server decides what to issue. The resource server only checks tokens.

When implementers blur these roles, security breaks. A client that collects the user's password has taken over the authorization server's job. A resource server that trusts a client-supplied identity claim has taken over the authorization server's job. A clear mental model of roles prevents these mistakes.

### 1.2 The four roles defined

- Resource owner: an entity capable of granting access to a protected resource. In most cases this is a person, the end user. RFC 6749 also allows a machine to be a resource owner, but the common case is a human.
- Client: an application that makes requests on behalf of the resource owner. "Client" does not mean a browser only. It can be a server, a mobile app, a desktop app, a command-line tool, or a device.
- Authorization server: the server that issues access tokens after authenticating the resource owner and obtaining approval. It is often called an identity provider when it also provides authentication.
- Resource server: the server that hosts protected resources and accepts access tokens. It is often just called the API.

### 1.3 Related but distinct terms

Readers often confuse several terms.

- User agent: the browser or app that the resource owner uses to interact with the authorization server. It is not a separate OAuth role but is important to the flow.
- Confidential client: a client that can keep a secret, such as a server-side application.
- Public client: a client that cannot keep a secret, such as a browser app or a mobile app whose code can be inspected.
- Issuer: the authorization server identified by a stable URL. OpenID Connect uses the `iss` claim to name the issuer.
- Audience: the intended recipient of a token, usually a specific resource server.

Section 4 explains client types in detail.

### 1.4 A simple example

Suppose a user named Ana uses a photo-printing app. Ana is the resource owner. The printing app is the client. The photo service that authenticates Ana and issues tokens is the authorization server. The photo storage API that holds her pictures is the resource server. The printing app never sees Ana's photo-service password. It receives a token that allows it to read pictures for one hour. This example will be reused throughout the note.

## 2. Architecture and Technical Internals

### 2.1 How the roles interact

The roles communicate over HTTP. Some interactions pass through the browser and some are direct server calls. The following diagram shows the relationships.

```mermaid
flowchart LR
  U["Resource Owner Ana"] -->|"Approves in browser"| AS["Authorization Server"]
  U -->|"Operates"| C["Client Printing App"]
  C -->|"Authorization request via browser"| AS
  AS -->|"Authorization code via browser"| C
  C -->|"Code for token back channel"| AS
  C -->|"Bearer token"| RS["Resource Server Photo API"]
  RS -->|"Optional introspection"| AS
```

The arrows show that the authorization server is the trusted center. It is the only role that authenticates Ana and the only role that issues tokens. The resource server may call the authorization server to introspect a token, but it does not have to if tokens are self-contained.

### 2.2 Responsibilities in detail

Each role has specific duties at specific points in the flow.

#### 2.2.1 Resource owner duties

The resource owner authenticates to the authorization server and reviews the requested permissions. The owner decides whether to approve. After approval, the owner may later revoke access. The resource owner does not send credentials to the client. If a client asks for the owner's password, that is a strong signal of a nonstandard and unsafe design.

#### 2.2.2 Client duties

The client does several things.

- Registers with the authorization server and obtains a client ID.
- Builds a valid authorization request with the right response type, scopes, redirect URI, and `state`.
- Protects the `state` value and, when used, the PKCE verifier.
- Exchanges the authorization code at the token endpoint.
- Stores tokens safely and attaches them to resource requests.
- Refreshes tokens when needed and handles revocation.

#### 2.2.3 Authorization server duties

The authorization server is the most complex role.

- Authenticates the resource owner.
- Maintains client registrations, including redirect URIs and client authentication methods.
- Validates every authorization request parameter.
- Obtains consent from the user for requested scopes.
- Issues short-lived authorization codes and access tokens.
- Optionally issues refresh tokens and handles revocation and introspection.
- Publishes metadata so clients can discover endpoints.

#### 2.2.4 Resource server duties

The resource server protects the data.

- Extracts the bearer token from the request.
- Validates the token signature, issuer, audience, expiry, and scopes.
- Enforces object-level authorization in addition to token scope.
- Returns a proper error when the token is missing or invalid.

### 2.3 Client registration and client identity

Before a client can use an authorization server, it must be registered. RFC 7591 defines a dynamic registration protocol, but many servers still use manual registration. Registration records the following information.

| Field | Purpose |
|---|---|
| client_id | Public identifier for the client |
| client_secret | Secret for confidential clients only |
| redirect_uris | Exact list of allowed redirect targets |
| grant_types | Which grants the client may use |
| scopes | Which scopes the client may request |
| token_endpoint_auth_method | How the client authenticates at the token endpoint |

The client ID is not a secret. The client secret is a secret and must be stored only on a confidential client. Public clients should use PKCE instead of a secret. See [[PKCE]].

### 2.4 Client authentication at the token endpoint

For a confidential client, the token endpoint requires authentication. RFC 6749 defines HTTP Basic authentication with the client ID and secret. Other methods include `client_secret_post` and, in newer guidance, private-key JWT client assertion as defined in RFC 7523. Public clients are identified by `client_id` only and are authenticated by the PKCE verifier.

The following request shows HTTP Basic client authentication. The credential shown is illustrative only.

```http
POST /token HTTP/1.1
Host: auth.localhost
Authorization: Basic ZGVtby1jbGllbnQ6RVhBTVBMRS1TRUNSRVQ=
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=EXAMPLE-CODE&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback
```

The `Authorization: Basic` header carries the base64 encoded client ID and secret. This is a back-channel request, so the browser never sees the secret. A common error is to send the secret from browser JavaScript, which exposes it. Transport security with HTTPS is mandatory.

### 2.5 Token audience and the resource server role

Tokens are issued for a purpose. A well-designed token names its audience. When a resource server validates a token, it must check that it is the intended audience. Without an audience check, a token issued for one API could be accepted by another API. RFC 8707 defines the resource indicator parameter that lets a client declare the target API during the authorization request.

### 2.6 Trust boundaries

Trust boundaries are the points where data crosses between roles.

- Browser to authorization server: the user types a password here. It must be TLS protected.
- Authorization server to client browser: the code travels through a redirect. It must be bound to one client and one session.
- Client to authorization server: the token exchange. It must be server-to-server for confidential clients.
- Client to resource server: the bearer token. It must be TLS protected and scoped.

Anything crossing the browser boundary can be observed or manipulated. That is why sensitive long-lived secrets stay on the back channel.

## 3. Security Analysis

### 3.1 Threats grouped by role

#### 3.1.1 Resource owner threats

An attacker may trick the owner into approving a malicious client or into approving broader scopes than intended. Phishing can lead the owner to a fake authorization server. Mitigation includes user education, clear consent screens, and phishing-resistant login methods described in [[Origin-Binding-and-Phishing-Resistance]].

#### 3.1.2 Client threats

A public client cannot hide secrets. An attacker can extract any embedded secret from a mobile app or browser script. Client impersonation happens when an attacker registers a client with a misleading name. Code interception happens when the client's redirect URI is weak. Mitigations include PKCE, exact redirect matching, and careful client vetting.

#### 3.1.3 Authorization server threats

An attacker may try to guess authorization codes, replay codes, or abuse the token endpoint. The server must issue codes with high entropy, accept each code once, and bind it to a client and redirect URI. It must protect its signing keys, described in [[JWKS]].

#### 3.1.4 Resource server threats

A resource server that fails to validate tokens will accept forged or expired tokens. A resource server that ignores scope will grant more access than intended. A resource server that trusts a client-supplied identity will allow impersonation. Mitigations are complete token validation and independent object-level authorization. See [[Token-Validation-Testing]].

### 3.2 Root causes of role confusion

The most damaging mistakes come from confusing roles.

1. Client acts as authorization server: the client collects the password. This defeats the whole design and is exactly what the deprecated password grant did.
2. Resource server acts as authorization server: the resource server decides identity from a self-asserted claim. This allows trivial impersonation.
3. Front channel treated as trusted: the client accepts a code or token from a redirect without validating `state`. This allows cross-site request forgery.
4. Public client treated as confidential: a secret is shipped in browser code. Anyone can read it.

### 3.3 Impact and detection

Role confusion typically leads to account takeover or unauthorized API access. Detection relies on logs from all four roles. A defender should look for a token endpoint call with a client ID that does not match the code's registered client, for a resource server receiving tokens with unexpected audiences, and for consent screens requested with unusual scope combinations. See [[Authentication-Logging]].

### 3.4 Prevention

Keep role duties separate. Never send user credentials to the client. Never accept identity from a token the resource server did not validate. Use the right client type. Apply the principle of least privilege to scopes and token lifetimes. Use the back channel for all secrets.

## 4. Practical Implementation

### 4.1 Modeling a confidential client in Python

The following Flask-style example models a confidential client that keeps its secret in environment variables rather than in source code. It is a local lab skeleton.

```python
import os
import secrets

CLIENT_ID = os.environ["DEMO_CLIENT_ID"]
CLIENT_SECRET = os.environ["DEMO_CLIENT_SECRET"]
REDIRECT_URI = "http://127.0.0.1:8000/callback"

def begin_login(session):
    state = secrets.token_urlsafe(32)
    session["oauth_state"] = state
    return state
```

Explanation: the code reads credentials from environment variables, which keeps them out of version control. It fixes the redirect URI to a localhost value. It stores a random `state` in the server-side session. The dependency is Flask for the session object. Expected behavior is a stored state string that can later be compared with the callback value. A common error is to store the state in a client-side cookie without integrity protection.

### 4.2 Modeling a public client safely

A browser application is a public client. It must not hold a secret. The safe pattern is Authorization Code with PKCE.

```javascript
async function beginLogin() {
  const verifier = crypto.randomUUID() + crypto.randomUUID();
  const encoder = new TextEncoder();
  const data = encoder.encode(verifier);
  const digest = await crypto.subtle.digest("SHA-256", data);
  const challenge = btoa(String.fromCharCode(...new Uint8Array(digest)))
    .replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
  sessionStorage.setItem("pkce_verifier", verifier);
  return challenge;
}
```

Explanation: this browser code generates a high-entropy verifier, hashes it with SHA-256, and base64url encodes the result as the challenge. It keeps the verifier in session storage for the later exchange. The Web Crypto API is built into modern browsers. Expected output is a challenge string suitable for the `code_challenge` parameter. A common error is to skip the encoding or to store the verifier in a place shared across tabs. See [[PKCE]] for the full flow.

### 4.3 Vulnerable and corrected token audience checks

A resource server must check the audience. Here is a vulnerable check followed by a corrected one.

```python
# Vulnerable: ignores the token audience.
def vulnerable_check(payload):
    return payload.get("exp", 0) > 0
```

```python
# Corrected: checks issuer, audience, and expiry.
def safe_check(payload, expected_issuer, expected_audience, now):
    if payload.get("iss") != expected_issuer:
        return False
    if expected_audience not in payload.get("aud", []):
        return False
    if payload.get("exp", 0) <= now:
        return False
    return True
```

The vulnerable function accepts any token that has a positive expiry, so a token minted for a different service would pass. The corrected function checks the issuer, the audience, and the expiry. Note that a real implementation must also verify the signature before trusting any claim, as explained in [[JWT-Verification]]. These snippets show the claim logic only.

### 4.4 Verification in the lab

A reader can validate role separation with these checks.

1. Confirm the client never receives the user's password.
2. Confirm the token endpoint rejects a request with no client authentication for a confidential client.
3. Confirm the resource server rejects a token with the wrong audience.
4. Confirm a public client uses PKCE and no secret.
5. Confirm the client stores `state` and compares it on callback.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Backend for Frontend pattern

In a modern browser or mobile application, the Backend for Frontend (BFF) pattern makes the browser talk to a small server-side component that performs the OAuth flow. The BFF is a confidential client that keeps secrets and holds tokens. The browser holds only a session cookie. This reduces token exposure to browser scripts and is recommended in OAuth 2.0 for Browser-Based Apps best practice.

### 5.2 Multiple resource servers and token audience

An enterprise often has many APIs. A single token accepted by all of them is dangerous. Architects use audience restriction and resource indicators so each token works at only one API. Gateways may exchange an incoming token for a service-specific token. This is a form of token translation and must be audited carefully.

### 5.3 Role consolidation risk

Some deployments combine the authorization server and resource server in one product. That is acceptable when the trust boundary is intentional, but it can hide validation bugs. A combined server still needs separate validation logic for the two functions. Developers should keep the concepts distinct even when the code shares a deployment.

### 5.4 Standards interplay

OAuth roles map onto OpenID Connect with small additions. The authorization server becomes an OpenID Provider. The client becomes a Relying Party. The resource owner becomes the End User. The ID token adds identity information. See [[OpenID-Connect]]. NIST SP 800-63B discusses similar roles using the terms Credential Service Provider and Verifier, and it ties them to authenticator assurance levels.

### 5.5 Trade-offs

Confidential clients give stronger security because they can authenticate at the token endpoint, but they require server infrastructure. Public clients are simpler to deploy but must rely on PKCE and careful storage. A BFF adds a component but reduces browser risk. Architects choose based on the platform and the sensitivity of the data.

## 7. Common Errors and Lab Checklist

Several role-confusion errors appear repeatedly.

- A client asks the user for the provider password. Fix: redirect to the authorization server instead.
- A resource server builds identity from a self-asserted client header. Fix: validate a token from the authorization server.
- A public client ships a client secret in browser code. Fix: use PKCE with no secret.
- A resource server accepts a token issued for another API. Fix: check the audience claim.
- The authorization server accepts any redirect URI. Fix: enforce the registered allowlist.

A local lab can validate role separation with these steps. Confirm the client never sees the user password. Confirm a confidential client cannot obtain a token without authentication. Confirm a public client uses a PKCE verifier and no secret. Confirm the resource server rejects a token with the wrong audience and the wrong scope. Confirm every log record names the client that made the request. Record only observed results and mark any step that is not run as untested.

## 8. Final Notes

Keep a simple rule in mind when reviewing a design: ask which role holds each secret and which role makes each decision. If the answer is unclear, the architecture probably violates the role model. A resource owner should hold only a password or passkey. A client should hold tokens. An authorization server should hold signing keys and client registrations. A resource server should hold no long-term user credential at all.

When a system grows, these roles may be implemented by many services. The logical roles still matter even when the physical deployment is complex. Document them in a diagram and revisit it when services are split or merged.

## Summary

The four OAuth roles split power so that no participant holds more than it needs. The resource owner approves, the client requests and uses tokens, the authorization server authenticates and issues tokens, and the resource server validates and serves data. Security depends on keeping these duties separate, authenticating confidential clients, treating public clients as unable to keep secrets, and validating token audience at the resource server.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591) — IETF, July 2015. Accessed 2026-11-26.
- [RFC 7523: JWT Profile for OAuth 2.0 Client Authentication and Authorization Grants](https://www.rfc-editor.org/rfc/rfc7523) — IETF, February 2015. Accessed 2026-11-26.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF, February 2020. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation, November 2014. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
