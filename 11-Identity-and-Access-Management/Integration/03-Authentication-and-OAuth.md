---
title: Authentication and OAuth 2.0
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - oauth2
  - authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 7636
---

# Authentication and OAuth 2.0

> [!info]+ Key idea
>
> OAuth 2.0 is an authorization framework, not an authentication protocol. It obtains a token that lets one application act for a user at another service. Authentication still happens inside the flow, but it is the identity provider authenticating the user, not OAuth authenticating the client user to the application.

> [!warning]+ Authorized practice
>
> Use a local authorization server and synthetic clients only. Never request tokens from a live provider, never place a client secret in a note, and never test redirect handling against production systems.

## 1. Introduction

This is one of the most misunderstood relationships in identity engineering. Many developers say "we use OAuth to log users in". That statement is imprecise. OAuth 2.0, defined in RFC 6749, is a framework for delegated authorization. It answers the question: how can an application obtain limited access to a resource without being given the user's credentials? The answer is a token issued by an authorization server after the resource owner grants consent.

Authentication is a different question: who is the user, and did they prove it? OAuth does not define how the authorization server authenticates the resource owner. It deliberately leaves that out of scope. The authorization server may use a password, a passkey, a certificate, or a federated login. Whatever it uses is an authentication event that happens adjacent to the OAuth exchange. This is why the OAuth specification never claims to be an authentication protocol, and why the style rule in this vault is explicit.

The confusion matters because it produces real vulnerabilities. A developer who believes the access token proves who the user is may decode it, read a subject claim, and trust it. That is wrong. An access token authorizes API access; it is not proof of authentication to the client. The OpenID Connect layer adds an ID token for that purpose. [[04-OAuth-and-OIDC]] explains that addition.

This note connects the authentication material in [[01-Authentication-Fundamentals]] with the OAuth material in [[01-OAuth-2.0-Fundamentals]]. It focuses on the boundary: where authentication happens in an OAuth flow, what OAuth consumes from it, and what it does not provide.

## 2. Definitions and Boundaries

The OAuth roles are the resource owner, the client, the authorization server, and the resource server. [[02-Resource-Owner-Client-AS-RS]] defines them. The client asks for access. The authorization server issues tokens. The resource server accepts tokens. The resource owner grants consent.

The artifacts are the authorization code, the access token, and the refresh token. [[03-Access-Token-and-Refresh-Token]] explains them. An authorization code is a short-lived credential exchanged once at the token endpoint. An access token is a credential presented to an API. A refresh token is a longer-lived credential used to obtain a new access token.

Authentication adds three concepts to this picture. The resource owner session is the authenticated state of the user at the authorization server. The consent decision is a separate act in which the user approves a scope. The assurance level is a property of the authentication event that may or may not be carried in a token.

> [!note]+ A reliable test
>
> If a piece of data tells an API what the bearer may do, it is authorization data. If it tells a client who logged in, it is authentication data. OAuth supplies the first. OpenID Connect supplies the second.

### 2.1 What OAuth Consumes from Authentication

OAuth needs one thing from authentication: a decision by the authorization server that the resource owner is present and has consented to the requested scope. The framework does not care how that decision was reached. This is a deliberate design choice that lets OAuth work with any authentication mechanism. It is also the source of the confusion, because the authorization endpoint looks like a login page to a user.

The output of the authentication part is a session at the authorization server and a grant recorded against the client. The output of the authorization part is an access token. These are separate objects with separate lifetimes. A session may last hours; an access token may last minutes. [[11-Token-Lifecycle]] covers the token side, and [[18-IdP-Session]] covers the session side.

### 2.2 What OAuth Does Not Provide

OAuth does not provide user identity to the client in a standardized way. It does not define a standard set of user attributes. It does not define logout. It does not define session management for the client application. It does not require the authorization server to authenticate the user at any specific assurance level. All of those gaps are filled by OpenID Connect, by application code, or by IAM policy.

A related misconception is that a signed JWT access token proves authentication because it contains a subject claim. It does not. The subject identifies the resource owner in the context of the authorization server. The token was issued to authorize an API call. A client that treats it as a login assertion has confused the two purposes, and this confusion can lead to account-linking errors. [[32-Account-Linking-Vulnerabilities]] explains a concrete failure.

## 3. Background and Evolution

OAuth 1.0 used signatures on every request and was difficult to implement correctly. OAuth 2.0 simplified the client by moving security to the transport layer and by introducing bearer tokens. The tradeoff is that anyone who holds a bearer token can use it, so token protection becomes critical. RFC 6750 defines the bearer token usage. Later specifications added sender-constrained tokens: RFC 9449 defines DPoP, and RFC 8705 defines mutual-TLS-bound tokens. These bind a token to a client key so that a stolen token is not usable elsewhere. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] covers the mechanisms.

The original specification included the implicit grant and the resource owner password credentials grant. Both are now discouraged or prohibited. RFC 9700, the OAuth 2.0 Security Best Current Practice published in January 2025, states that the implicit grant SHOULD NOT be used and that the resource owner password credentials grant MUST NOT be used. It requires public clients to use PKCE, recommends PKCE for confidential clients, requires exact redirect URI string matching, and requires authorization servers to support PKCE and to mitigate PKCE downgrade. [[30-RFC-9700-OAuth-Security-BCP]] explains the full set. [[19-Legacy-Grant-Types-and-Status]] records the status of each grant.

PKCE, defined in RFC 7636, was originally designed for mobile applications but is now recommended for all clients using the authorization code grant. It binds the authorization code to a secret generated by the client, so a stolen code cannot be redeemed by an attacker. RFC 9700 states that S256 is the only PKCE method that does not expose the verifier. [[15-PKCE]] gives the detail.

Recent specifications close smaller gaps. RFC 8707 defines resource indicators so a token is issued for a specific resource server. RFC 9207 adds the issuer parameter to authorization responses so a client can detect mix-up attacks. RFC 8414 defines authorization server metadata so clients can discover endpoints. Together these turn OAuth from a loose framework into a more precise security system.

The security best current practice represents a turning point. Earlier OAuth guidance treated the implicit grant as acceptable for browser-only applications because those applications could not keep a client secret. Experience showed that tokens delivered through the browser fragment were frequently leaked through referrers, browser history, and cross-site scripting. The answer was not to accept the risk but to change the architecture: browser applications are now public clients that use the authorization code grant with PKCE. They do not hold a secret, and the code is bound to the verifier. This is why RFC 9700 requires PKCE for public clients and recommends it for confidential clients.

The password grant followed a similar path. It existed to let legacy clients exchange a username and password directly for a token. That design trains users to enter their credentials into the client rather than the identity provider, which defeats the whole point of delegation and breaks MFA. RFC 9700 states that the resource owner password credentials grant MUST NOT be used. A team that still depends on it should treat migration as a priority, not as a backlog item.

A final historical note concerns scope. Early OAuth deployments often used a single broad scope, which made every token effectively full access. Modern practice is to define narrow scopes that map to specific operations and to enforce them at the resource server. This turns a token into a limited capability rather than a master key. [[12-Scope-Enforcement]] explains the enforcement side.

## 4. Architecture: Where Authentication Sits in an OAuth Flow

The authorization code grant with PKCE is the current recommended flow. The following diagram shows the roles and the point at which authentication happens.

```mermaid
flowchart LR
  U["Resource owner with a browser"] -->|"requests access"| C["Client application"]
  C -->|"authorization request with PKCE challenge"| AS["Authorization server"]
  AS -->|"presents login and consent"| U
  U -->|"authenticates with IdP"| AS
  AS -->|"issues authorization code"| C
  C -->|"redeems code with PKCE verifier"| AS
  AS -->|"issues access token"| C
  C -->|"presents bearer token"| RS["Resource server"]
  RS -->|"validates token"| AS
```

The diagram marks the key boundary. Authentication occurs between the resource owner and the authorization server. The client never sees the user's password or passkey. This is the central security gain of delegated authorization: credentials stay with the identity provider, and the client receives only a scoped token.

### 4.1 The Authorization Endpoint as an Authentication Front Door

The authorization endpoint is the URL where the user is sent to log in and consent. [[07-Authorization-Endpoint]] describes its parameters. From the user's perspective this endpoint is a login page. From the protocol's perspective it is a grant issuance endpoint. Both views are correct, and conflating them is the source of many design errors.

Because the endpoint triggers authentication, it inherits all the authentication controls discussed in [[01-IAM-and-Authentication]]: session management, rate limiting, factor requirements, and assurance levels. An authorization server that applies weak authentication at this endpoint weakens every client that depends on it. This is why IdP compromise is such a serious incident. [[25-IdP-Compromise]] covers the scenario.

The consent step is distinct from authentication. A user can be strongly authenticated and still refuse consent. A user can consent while authenticated at a low level. IAM policy may require step-up before a high-value scope is granted. [[05-Consent-and-Client-Registration]] explains the registration and consent model.

Client registration is also part of this boundary. A client that registers a redirect URI under the attacker's control can capture an authorization code. Exact string matching, required by RFC 9700, prevents a registered URI from being extended with extra paths or query parameters at runtime. Wildcards and loopback exceptions need careful handling; [[21-Redirect-URI-Validation]] discusses the practical rules. The client identifier itself is not a secret, but it must be validated so that one client cannot impersonate another.

Another detail that matters in practice is the user session at the authorization server. If a user is already logged in, the authorization endpoint may skip the login screen and show only consent. That behavior is expected. It also means that an attacker with an existing session can grant a new client access without re-authenticating. Sensitive scopes should therefore require recent authentication or step-up. This is another place where IAM policy decides what authentication must provide.

### 4.2 The Token Endpoint Carries No Authentication of the User

The token endpoint is a back-channel exchange between the client and the authorization server. [[08-Token-Endpoint]] describes it. The client authenticates itself, not the user. The authorization code proves that a grant was issued, and the PKCE verifier proves that the redeeming client is the one that started the flow. There is no user credential at this endpoint.

This distinction is useful when debugging. If a login fails, look at the authorization endpoint and the IdP session. If a code redemption fails, look at client authentication, redirect URI matching, and the PKCE verifier. They are different failure domains. [[22-Client-Authentication]] covers client authentication methods.

```mermaid
sequenceDiagram
  participant U as User "lab user carol"
  participant C as Client
  participant AS as Authorization server
  participant RS as Resource server

  U->>C: "Request protected action"
  C->>AS: "Authorization request with state and PKCE challenge"
  AS->>U: "Authenticate at IdP"
  U->>AS: "Credentials and factor"
  AS-->>U: "Consent screen"
  U->>AS: "Approve scope"
  AS-->>C: "Code plus state plus issuer"
  C->>AS: "Redeem code with verifier"
  AS-->>C: "Access token"
  C->>RS: "Bearer token"
  RS->>AS: "Validate token"
  AS-->>RS: "Token metadata"
  RS-->>C: "Resource response"
  Note over C,AS: "Code and verifier bind the client to the grant"
```

The sequence shows that the user authentication is a sub-flow inside the larger authorization exchange. The issuer value in the response comes from RFC 9207 and helps the client detect a mix-up attack. The exact redirect URI match required by RFC 9700 prevents an attacker from redirecting the code to a different endpoint. [[21-Redirect-URI-Validation]] explains the matching rule.

## 5. Security Analysis

### 5.1 Assets

The assets are the authorization code, the access token, the refresh token, the client credentials, the PKCE verifier, and the user session at the authorization server. A stolen authorization code is dangerous only if the attacker also has the verifier. A stolen bearer token is immediately usable. A stolen refresh token gives long-term access. A stolen client secret allows an attacker to impersonate the client.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Authorization code interception | Authorization code | PKCE with S256 |
| CSRF on authorization response | Client session | State parameter bound to session |
| Mix-up attack | Client trust in server | Issuer parameter from RFC 9207 |
| Token theft at resource | Access token | Short lifetime, TLS, sender constraining |
| Refresh token theft | Refresh token | Rotation and sender constraining |
| Redirect manipulation | Authorization code | Exact string matching |
| Client impersonation | Token endpoint | Strong client authentication |

[[26-Authorization-Code-Injection]], [[27-Mix-Up-Attacks]], and [[28-CSRF-and-Open-Redirectors]] cover these attacks in depth. RFC 9700 requires refresh tokens issued to public clients to be sender-constrained or rotated.

### 5.3 STRIDE View

Spoofing appears when a client impersonates another client or when an attacker injects a code. Tampering appears when a redirect URI is altered; exact matching addresses it. Repudiation is limited because OAuth logs record token issuance but not the user's intent; consent records fill part of the gap. Information disclosure is the central risk because bearer tokens are secrets. Denial of service can target the token endpoint. Elevation of privilege appears when a token with broad scope is accepted for a sensitive operation, which is a scope enforcement problem. [[12-Scope-Enforcement]] covers it.

### 5.4 Residual Risk and Trust Boundaries

OAuth reduces credential exposure but does not authenticate the user to the client. That gap must be filled by OpenID Connect or by the application. Residual risks include a compromised authorization server, a client that stores tokens insecurely, and a resource server that skips validation. Every token presented by a client must be validated for signature or introspection, issuer, audience, expiry, and scope. [[39-Access-Token-Validation]] gives the validation steps.

```mermaid
flowchart LR
  C["Client is untrusted"] -->|"requests token"| AS["Authorization server boundary"]
  AS -->|"issues token"| C
  C -->|"presents token"| RS["Resource server boundary"]
  RS -->|"introspects or verifies"| AS
  U["User agent is untrusted"] -->|"carries code"| C
```

The boundaries are drawn so that no value from the client or user agent is trusted without validation. The resource server never assumes that a token is valid because the client says so.

Three trust decisions deserve emphasis. First, the browser is an untrusted courier: it carries the authorization code but must not be trusted to protect it. Second, the client is untrusted even when it is a first-party application, because it runs on a device the organization may not control. Third, the authorization server is a trusted authority but a high-value target, so its own authentication and administrative access deserve the strongest controls in the system. [[25-IdP-Compromise]] explains what happens when that trust is broken.

A useful exercise is to draw the same diagram for a public single-page application. In that case the client holds no secret, PKCE is mandatory, and tokens live in the browser. The residual risk from cross-site scripting becomes dominant. The mitigation is not to hide a secret in the JavaScript but to keep token lifetime short, use sender-constrained tokens where possible, and isolate token handling from application data. This is a design decision that spans authentication, OAuth, and web security.

## 6. Practical Implementation

### 6.1 Purpose

The example builds an authorization request with PKCE and state. It shows how the client binds the request to its own session, and it uses only platform libraries. It does not perform cryptography by hand.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with `pip install requests`. Values such as the client identifier, redirect URI, and issuer come from environment variables. All values are synthetic and local.

### 6.3 Code

```python
import base64
import hashlib
import os
import secrets
from urllib.parse import urlencode

AUTH_ENDPOINT = os.environ["LAB_AUTH_ENDPOINT"]
CLIENT_ID = os.environ["LAB_CLIENT_ID"]
REDIRECT_URI = os.environ["LAB_REDIRECT_URI"]

def make_authorization_request(session_state: str) -> str:
    verifier = secrets.token_urlsafe(64)
    challenge = base64.urlsafe_b64encode(
        hashlib.sha256(verifier.encode("ascii")).digest()
    ).rstrip(b"=").decode("ascii")
    params = {
        "response_type": "code",
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,
        "scope": "files.read",
        "state": session_state,
        "code_challenge": challenge,
        "code_challenge_method": "S256",
    }
    # Store verifier and state in the server-side session before redirecting.
    return f"{AUTH_ENDPOINT}?{urlencode(params)}"

if __name__ == "__main__":
    state = secrets.token_urlsafe(32)
    print(make_authorization_request(state))
```

### 6.4 Explanation

The verifier is generated with the platform's secure random source. The challenge is the SHA-256 hash of the verifier, base64url encoded without padding. S256 is the only PKCE method that does not expose the verifier, as stated in RFC 9700. The state value must be bound to the user's session and compared on return; a state that is merely generated but not checked does not stop CSRF. [[20-State-Parameter]] explains the check. The verifier must be stored server-side and never sent in the redirect.

### 6.5 Execution and Expected Output

Set the three environment variables to synthetic local values and run the script. The output is a URL containing `response_type=code`, a `code_challenge`, and `code_challenge_method=S256`. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The script fails fast if an environment variable is missing. Security depends on TLS, exact redirect matching, and server-side state storage. Limitations are that no token exchange is shown, no client authentication is performed, and no state comparison is implemented. A small test should assert that the challenge differs for two calls and that the state value appears unchanged in the URL. A second test should assert that the verifier is never present in the printed URL.

### 6.7 Validating the Response

On return, the client must check the state against the stored session value, check the issuer parameter from RFC 9207 against the expected issuer, and confirm that the redirect URI matched exactly. Only then should it redeem the code. [[42-Secure-Redirect-URI-Validation]] gives the validation detail.

### 6.8 A Local Verification Script

The following script shows the shape of the checks without contacting a live provider. It uses only synthetic values and the standard library.

```python
import os

EXPECTED_ISSUER = os.environ["LAB_EXPECTED_ISSUER"]
EXPECTED_STATE = os.environ["LAB_EXPECTED_STATE"]

def check_authorization_response(state: str, issuer: str) -> tuple[bool, str]:
    if state != EXPECTED_STATE:
        return False, "state_mismatch"
    if issuer != EXPECTED_ISSUER:
        return False, "issuer_mismatch"
    return True, "ok"

if __name__ == "__main__":
    ok, reason = check_authorization_response(
        os.environ.get("LAB_RETURNED_STATE", ""),
        os.environ.get("LAB_RETURNED_ISSUER", ""),
    )
    print({"accepted": ok, "reason": reason})
```

The function compares strings exactly and returns a generic reason. A production client also binds state to the session, not just to a process-level variable. Expected output for a matching pair is `{"accepted": true, "reason": "ok"}`. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

## 7. Advanced Topics

### 7.1 Authentication at the Authorization Server

The authorization server is itself an IAM system. It must choose how to authenticate the resource owner, at what assurance level, and with what session lifetime. A wise design lets policy express this rather than hard-coding a password check. Step-up can be required before a high-value scope is granted. [[03-Step-Up-and-Adaptive-Authentication]] connects this to MFA policy.

### 7.2 Sender-Constrained Tokens

A bearer token is usable by anyone who holds it. DPoP and mTLS binding change this by requiring the client to demonstrate possession of a key. RFC 9449 defines DPoP and RFC 8705 defines mTLS-bound tokens. This limits token theft, which is the most damaging residual risk in a bearer-token system. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] explains both.

### 7.3 Resource Indicators and Audience

Without a resource indicator, a token may be accepted by any resource server that shares the authorization server. RFC 8707 lets a client request a token for a specific resource. Audience checking at the resource server then becomes precise. [[23-Token-Audience-and-Issuer]] covers the validation.

### 7.4 Failure Modes and Audit

OAuth failures cluster around redirect mismatches, expired codes, PKCE verifier loss, and clock skew. Each should be logged with a correlation identifier. Audit records should include the client identifier, the scopes requested and granted, the authorization result, and the token identifier. They should never include tokens or codes. [[31-Authorization-Audit-Logging]] explains the logging model. Correlating these records with authentication events at the IdP is the only way to reconstruct a full user journey.

### 7.5 Scale Considerations

At high request volume, the token endpoint and the JWKS endpoint become hot paths. Clients should cache discovery metadata and keys, and refresh them on key rotation rather than on every request. [[26-Key-Rotation]] explains rotation. Authorization servers should issue short access tokens and rely on refresh token rotation so that revocation takes effect quickly. [[24-Refresh-Token-Rotation]] covers the mechanism.

### 7.6 Choosing Between OAuth and a Local Session

A common design question is whether to use OAuth for a first-party application where the same organization owns the client, the authorization server, and the API. The answer depends on the goal. If the goal is to let a third party access an API, OAuth is the right tool. If the goal is simply to keep a user logged in to one application, a local session is simpler. OAuth adds value when there are multiple resource servers, multiple clients, or a need for consent and delegation.

Even in a first-party system, OAuth can help by centralizing authentication and token issuance at the identity provider. The client then never handles passwords. If the application also needs to know who logged in, OpenID Connect supplies the ID token. [[06-OIDC-and-SSO]] compares the two purposes. The decision should be explicit rather than accidental, because an unnecessary OAuth deployment adds token handling risk without adding benefit.

### 7.7 Governance View

From the IAM perspective, OAuth clients are identities too. They are registered, given a set of allowed redirect URIs and scopes, reviewed periodically, and retired when no longer used. An orphaned client registration with a broad scope is as dangerous as an orphaned user account. [[27-Entitlement-Management]] explains the governance of entitlements. Client owners should be recorded, and high-privilege scopes should require approval. This is the same joiner-mover-leaver discipline applied to a non-human identity.

## 8. How Authentication and OAuth Depend on Each Other

Authentication gives OAuth a trustworthy grant decision. OAuth gives authentication a way to carry that decision to a resource without exposing credentials. Neither replaces the other.

The dependency is asymmetric. OAuth can function with any authentication method, including a weak one, which is why IAM must set the requirement externally. Authentication does not need OAuth at all for basic login. When the two are combined, the authorization server becomes the point where identity strength and delegated scope meet. That is why it is a high-value target and why its logs are essential.

The clean contract is this: the authentication layer produces a session with an assurance level; the OAuth layer produces a token with a scope and audience; the application consumes both for different purposes. [[09-Authorization-and-OAuth-Scopes]] explains how scope relates to authorization model decisions.

> [!important]+ Design rule
>
> Never treat an access token as proof of authentication. Use OpenID Connect for login, and use OAuth tokens only for API authorization.

## 9. Common Mistakes and Misconceptions

- Saying OAuth is an authentication protocol. It is an authorization framework.
- Decoding a JWT to identify the user and trusting the claims without validation.
- Using the implicit grant or the password grant in a new system. RFC 9700 discourages or prohibits both.
- Generating a state value but not comparing it on return.
- Sending the PKCE verifier in the redirect instead of keeping it server-side.
- Accepting a token without checking issuer, audience, and expiry.

## 10. Summary

OAuth 2.0 delegates authorization without revealing user credentials. Authentication happens at the authorization server as a separate sub-flow, and OAuth does not define its strength. The access token authorizes API calls; it does not prove login. PKCE, state, exact redirect matching, sender-constrained tokens, and RFC 9700 form the current security baseline.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9207: Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
