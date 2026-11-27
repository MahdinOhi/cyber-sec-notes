---
title: OAuth 2.0 and OpenID Connect
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - oauth2
  - openid-connect
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - RFC 6749
  - RFC 9700
---

# OAuth 2.0 and OpenID Connect

> [!info]+ Key idea
>
> OpenID Connect is an identity layer built on top of OAuth 2.0. OAuth provides delegated authorization through an access token. OpenID Connect adds an ID token that proves authentication to the client. An ID token is evidence of a login; an access token is permission to call an API.

> [!warning]+ Authorized practice
>
> Use a local provider and synthetic relying parties. Never decode a production token and treat the result as validated. Never copy real tokens, keys, or personal claims into notes.

## 1. Introduction

OpenID Connect (OIDC) is often described as "OAuth for login". That phrase is memorable but imprecise. OIDC is a thin identity layer specified by the OpenID Foundation on top of the OAuth 2.0 framework defined in RFC 6749. It reuses the authorization code flow, the endpoints, and the token model, and it adds the pieces that OAuth deliberately omitted: a standard ID token, a standard set of user claims, discovery of provider metadata, a JSON Web Key Set for signature verification, and session and logout primitives.

The reason the layer exists is that OAuth's access token was never meant to tell the client who the user is. An access token is issued for a resource server and carries scope. A client that reads a subject claim from an access token is making an assumption that the OAuth specification does not support. OIDC supplies a separate artifact with a precise meaning: the ID token is a signed statement by the OpenID Provider that a specific user was authenticated at a specific time under specific conditions. [[03-ID-Token-vs-Access-Token]] gives the full comparison.

This note connects [[01-OAuth-2.0-Fundamentals]] with [[01-OpenID-Connect-Fundamentals]]. It focuses on the boundary between the two: what OIDC inherits, what it adds, and what a relying party must validate before trusting anything.

## 2. Definitions and Boundaries

An OpenID Provider (OP) is an authorization server that implements OIDC. A Relying Party (RP) is a client that uses OIDC to obtain identity information. [[02-OpenID-Provider-and-Relying-Party]] explains the roles. These are the same parties as the OAuth authorization server and client, with extra obligations.

The ID token is a JSON Web Token (JWT) whose claims include the issuer, the subject, the audience, an expiry, an issued-at time, and, for the authorization code flow, a nonce. [[21-JWT-Structure-and-JOSE]] describes the JWT structure. The access token remains an OAuth access token and is used at the UserInfo endpoint and at APIs. The UserInfo endpoint returns claims about the user. [[04-Claims-and-UserInfo]] covers the claim set.

Discovery is a mechanism defined by OpenID Connect Discovery 1.0 that lets an RP fetch provider metadata from a well-known URL. The JSON Web Key Set (JWKS) endpoint publishes the public keys used to verify signatures. [[07-Provider-Metadata-and-Discovery]] and [[08-JWKS-Endpoint]] explain both.

> [!note]+ The single most important rule
>
> Decoding a JWT is not validation. Decoding only reads the payload. Validation means verifying the signature with a trusted key and checking issuer, audience, expiry, and nonce against expected values.

### 2.1 What OIDC Adds to OAuth

| Capability | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Delegated access to an API | Yes | Inherited |
| Access token with scope | Yes | Inherited |
| Standard user identity token | No | ID token |
| Standard user claims | No | Standard claim set |
| Provider metadata discovery | RFC 8414 variant | Discovery 1.0 |
| Signature key publication | Not standardized | JWKS endpoint |
| Authentication event details | No | `auth_time`, `acr`, `amr` |
| Logout | No | End Session and front/back channel |

The table shows why the two are inseparable in modern login systems but still distinct in purpose. OAuth moves authorization data. OIDC moves authentication data. An application typically needs both: the ID token to create a local session, and the access token to call an API on the user's behalf.

### 2.2 What OIDC Does Not Solve

OIDC does not implement authentication itself. It transports the result of an authentication performed by the OP. The OP may use any method, and the strength of that method is described by the `acr` and `amr` claims. An RP that needs multi-factor assurance must check those claims, not assume them. [[17-Authentication-Context]] explains the context values.

OIDC also does not make the access token safe to treat as an identity token. The two artifacts remain separate, with different audiences. A token intended for a resource server will usually have that server as its audience, not the RP. An RP that validates an access token as an ID token will fail audience validation if it does the check correctly, which is a useful signal that the wrong artifact was used.

### 2.3 A Worked Scenario

Consider a synthetic application that lets a user view and update records in a separate API. The user signs in at the OP with a password and a one-time code. The OP issues an ID token to the application and an access token scoped to `records.read` and `records.write`. The application validates the ID token, creates a local session, and stores the access token in a server-side store bound to that session. When the user requests a record, the application calls the API with the access token. When the user requests the login page, the application uses the ID token subject to find the local account. The two artifacts never cross roles.

Now consider the failure if the application skips the signature check on the ID token. An attacker can craft a token with their own subject and the application will create a session for that subject. The access token still limits what the API will allow, but the local application may grant privileges based on its own session data. This is why validation is not a formality; it is the boundary between a real identity and an asserted one.

### 2.4 The Role of Standard Claims

Standard claims make identity portable. Because every OP uses the same claim names for subject, issuer, audience, and time values, an RP can be written once and work with many providers. Custom claims are allowed, but an RP should not depend on them for security decisions unless it controls the provider. [[04-Claims-and-UserInfo]] explains the standard set. A claim that is not validated is just a string in a payload; standardization helps interoperability, not trust.

## 3. Background and Evolution

OIDC 1.0 was published after OAuth 2.0 had gained wide adoption and after developers had begun inventing incompatible ways to obtain user identity from OAuth flows. Some providers returned user information in non-standard fields; others expected the client to call a proprietary endpoint. The result was fragmentation and repeated security mistakes. OIDC standardized the answers.

The Core specification defines the ID token, the standard claims, the authentication request and response, and the flows. Discovery 1.0 defines how an RP finds endpoints without hard-coding them. The JWKS endpoint defines how keys are published. Together these reduce configuration errors, although discovery must still be validated. A discovery document fetched over an untrusted channel is not trustworthy. [[34-OIDC-Discovery-Client]] covers client implementation.

The original OIDC specification included an implicit flow and a hybrid flow. Experience with token leakage in browsers changed the recommendation. Current practice is the authorization code flow with PKCE, which is also the current OAuth baseline under RFC 9700. The implicit flow is retained only for compatibility. [[17-Implicit-Flow-Legacy-Status]] and [[16-Hybrid-Flow]] record the status of those flows.

Logout was added because a single login at an OP creates sessions at multiple RPs. Without a logout mechanism, ending the OP session does not end the RP sessions, and vice versa. OpenID Connect defines RP-initiated logout, front-channel logout, and back-channel logout. [[19-RP-Initiated-Logout]] and [[20-Front-Channel-and-Back-Channel-Logout]] explain the options. Logout remains one of the hardest parts of federated identity because browser state is distributed.

A later trend is the use of OIDC for machine identities through the client credentials grant, but that grant produces no ID token because there is no user. [[16-Client-Credentials-Grant]] explains it. This is another reminder that OIDC is specifically about a user authentication event.

The specification family also evolved in how it treats logout. Early deployments relied on the RP simply deleting its own session, which left the OP session alive. A user who logged out of one application could open another and be signed in again without any credential prompt. That behavior surprised users and complicated compliance. The End Session endpoint and the front-channel and back-channel logout mechanisms were added to give RPs and OPs a way to propagate logout. None of them is perfect, because the browser is a distributed and untrusted participant. [[20-Front-Channel-and-Back-Channel-Logout]] explains the tradeoffs.

Another evolution concerns discovery. Hard-coded endpoints were a source of configuration drift when a provider changed its URLs. Discovery solved that but introduced a new trust question: who vouches for the discovery document? The answer is that the RP must fetch it from a URL derived from the trusted issuer and must compare the issuer value inside the document. A discovery document fetched from a URL supplied by a user or by an unverified configuration file is not trustworthy. [[07-Provider-Metadata-and-Discovery]] covers this in detail.

Finally, the industry learned that the ID token should not be a general-purpose carrier of authorization data. It describes an authentication event. Roles and permissions change more often than authentication events, so placing them in an ID token creates stale authorization. Current practice is to keep roles in a directory or policy engine and to fetch them through UserInfo or a separate API. [[18-Attribute-Sources]] discusses attribute sources.

## 4. Architecture: The OIDC Layer Over OAuth

The following diagram shows the components and the artifacts that flow between them.

```mermaid
flowchart LR
  U["User"] -->|"authenticates"| OP["OpenID Provider"]
  RP["Relying Party"] -->|"authentication request"| OP
  OP -->|"authorization code"| RP
  RP -->|"code plus verifier"| OP
  OP -->|"ID token and access token"| RP
  RP -->|"access token"| UI["UserInfo endpoint"]
  UI -->|"standard claims"| RP
  RP -->|"validated identity"| APP["Application session"]
  OP -->|"signed keys"| JWKS["JWKS endpoint"]
  JWKS -->|"public keys"| RP
  DISC["Discovery document"] -->|"endpoint metadata"| RP
```

The diagram shows two validation inputs to the RP: the keys from JWKS and the metadata from discovery. Both must be fetched from trusted URLs and validated. An attacker who controls discovery output can redirect the RP to a fake token endpoint. This is why the issuer in the ID token must be compared with the issuer used to build the discovery URL.

### 4.1 The Authentication Request

The RP sends an authentication request to the OP with parameters including the client identifier, the redirect URI, the response type, the scope, the state, and the nonce. The scope must include `openid` to invoke OIDC rather than plain OAuth. [[05-Authentication-Request-and-Response]] lists the parameters.

The state parameter protects the RP session against cross-site request forgery. The nonce binds the ID token to a specific authentication request and prevents replay of a token from an earlier request. [[20-State-Parameter]] and [[25-Nonce-and-Auth-Time]] explain both. These are separate controls with separate failure modes. A client that uses the same value for both is weaker than one that uses two independent random values.

PKCE is used with the authorization code flow just as in OAuth. RFC 9700 requires it for public clients and recommends it for confidential clients. The verifier stays at the RP and is submitted only to the token endpoint.

Discovery deserves a closer look because it is often implemented incorrectly. The RP builds the discovery URL from the issuer, fetches the document, and then checks that the issuer value in the document matches the issuer it started with. It also checks that the endpoint URLs use the same origin where appropriate. A mismatch means the document is for a different provider and must be rejected. The RP then caches the document and refreshes it on a schedule. A client that re-fetches on every login creates unnecessary load and a new failure mode; a client that never refreshes misses endpoint changes. [[34-OIDC-Discovery-Client]] shows an implementation.

The JWKS endpoint has a similar caching problem. Keys are published as a set of JSON Web Keys, each with a key identifier. The RP caches the set and selects the key whose identifier matches the token header. If no key matches, it refreshes once and retries. This supports rotation without a fetch on every request. A client that ignores the key identifier and tries every key is slower and more fragile. [[08-JWKS-Endpoint]] explains the endpoint.

### 4.3 Session Creation at the RP

After validation, the RP creates a local session. The session should be a fresh identifier generated after authentication, not one that existed before login. Reusing a pre-login identifier creates a session fixation weakness. The session stores the validated subject, the assurance context, and the access token reference. It does not store the raw ID token, which is not needed after validation. [[38-OIDC-Session-Creation]] covers the implementation, and [[24-Session-Fixation-and-Hijacking]] explains the attack.

### 4.2 The ID Token and Its Validation

The ID token is a signed JWT. A typical payload contains the issuer, subject, audience, expiry, issued-at time, and nonce. The following JSON shows an illustrative synthetic payload. It contains no real personal data.

```json
{
  "iss": "https://idp.lab.example",
  "sub": "synthetic-subject-0042",
  "aud": "synthetic-rp-client",
  "exp": 1800000000,
  "iat": 1799996400,
  "auth_time": 1799996380,
  "nonce": "synthetic-nonce-value",
  "acr": "urn:example:aal2",
  "amr": ["pwd", "otp"]
}
```

Validation is a sequence of checks, and every check is mandatory. The RP must verify the signature using a key from the trusted JWKS, confirm that the key identifier matches, compare the issuer to the expected issuer, compare the audience to its own client identifier, check that the token has not expired, and confirm that the nonce matches the one stored for this request. [[27-ID-Token-Validation-Steps]] gives the ordered steps. A failure at any step means the token is rejected.

```mermaid
sequenceDiagram
  participant U as User
  participant RP as Relying Party
  participant OP as OpenID Provider
  U->>RP: "Request a protected page"
  RP->>OP: "Auth request with nonce and PKCE"
  OP->>U: "Login and consent"
  U->>OP: "Credentials and factor"
  OP-->>RP: "Authorization code"
  RP->>OP: "Redeem code with verifier"
  OP-->>RP: "ID token and access token"
  RP->>OP: "Fetch JWKS keys"
  OP-->>RP: "Public keys"
  RP->>RP: "Validate signature, issuer, audience, expiry, nonce"
  RP-->>U: "Local session"
  Note over RP,OP: "No token value is trusted before validation"
```

The sequence places validation inside the RP, after token receipt and before session creation. An RP that creates the session first and validates later has a window in which an attacker can act. This is a design error, not a performance optimization.

## 5. Security Analysis

### 5.1 Assets

The assets are the signing keys at the OP, the ID token, the access token, the nonce and state values, the discovery document, and the JWKS cache. A stolen signing key allows an attacker to forge identity for every RP. A stolen ID token may allow replay if the nonce is not checked. A poisoned discovery document redirects clients to attacker endpoints.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Algorithm confusion | Signature validation | Restrict algorithms to expected values |
| Key substitution | JWKS validation | Match key identifier and trust only published keys |
| Token replay | ID token | Nonce bound to request |
| Issuer or audience mismatch | ID token | Explicit claim comparison |
| Mix-up attack | Authorization response | Issuer parameter and state binding |
| Discovery poisoning | Client configuration | Fetch from trusted URL, validate issuer |
| Session fixation | RP session | New session identifier after login |

[[29-Signature-and-Algorithm-Confusion]], [[30-Key-Substitution]], and [[31-Token-Replay]] explain these attacks. [[32-Account-Linking-Vulnerabilities]] shows how a failure to bind the subject to the correct identity can let an attacker take over an account.

### 5.3 STRIDE View

Spoofing is the central concern: a forged ID token claims a false identity. Signature validation addresses it. Tampering targets the token and the discovery document; signatures and trusted URLs address it. Repudiation is limited because the ID token proves that an authentication event was asserted, not who performed it. Information disclosure targets claims, which may include personal data; scopes should minimize claims. Denial of service targets the token and JWKS endpoints; caching helps. Elevation of privilege appears when an RP accepts an assertion with an assurance level lower than its policy requires.

### 5.4 Residual Risk and Trust Boundaries

Even a perfectly validated ID token does not prove that the right human typed the credentials. It proves that the OP asserted an authentication event. If the OP was compromised, the assertion is false. [[25-IdP-Compromise]] covers this. Residual risk also includes RP session theft after login, which bypasses OIDC entirely. Short session lifetimes and re-authentication for sensitive actions are the response.

```mermaid
flowchart LR
  OP["OP is a trusted authority"] -->|"signed ID token"| RP["RP validation boundary"]
  DISC["Discovery is untrusted until validated"] -->|"metadata"| RP
  JWKS["Published keys are trusted by issuer"] -->|"keys"| RP
  RP -->|"validated identity"| SESS["Local session store"]
  U["User agent is untrusted"] -->|"carries code and state"| RP
```

The diagram makes the trust model explicit. The OP is trusted for identity assertions. Discovery and the user agent are not trusted until checked. The RP is the only component that decides whether to create a session.

Three trust decisions are easy to get wrong. First, an RP must not trust a discovery document simply because it was fetched over HTTPS; HTTPS proves the server identity, not that the document belongs to the intended issuer. Second, an RP must not trust a JWKS key simply because it appears in a set; the set must come from the issuer's endpoint. Third, an RP must not trust a token because it looks well-formed; every claim has an expected value that must be checked. These three rules cover most OIDC validation failures seen in practice.

A related point concerns the UserInfo endpoint. The access token presented there is a bearer token, so it must be sent only over TLS and only to the expected endpoint. The response contains claims about the user, but the RP should bind those claims to the subject in the validated ID token. An attacker who controls a token for a different subject must not be able to change the RP's identity binding through UserInfo data. [[37-UserInfo-Retrieval]] explains the binding.

## 6. Practical Implementation

### 6.1 Purpose

The example validates an ID token with a maintained JWT library. It demonstrates the required checks without implementing cryptography.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with `pip install pyjwt cryptography requests`. The expected issuer, audience, and JWKS URL come from environment variables. Values are synthetic.

### 6.3 Code

```python
import os
import jwt
from jwt import PyJWKClient

ISSUER = os.environ["LAB_EXPECTED_ISSUER"]
AUDIENCE = os.environ["LAB_EXPECTED_AUDIENCE"]
JWKS_URL = os.environ["LAB_JWKS_URL"]
EXPECTED_NONCE = os.environ["LAB_EXPECTED_NONCE"]

def validate_id_token(token: str) -> dict:
    jwks_client = PyJWKClient(JWKS_URL)
    signing_key = jwks_client.get_signing_key_from_jwt(token)
    claims = jwt.decode(
        token,
        signing_key.key,
        algorithms=["RS256"],
        audience=AUDIENCE,
        issuer=ISSUER,
        options={"require": ["iss", "sub", "aud", "exp", "iat"]},
    )
    if claims.get("nonce") != EXPECTED_NONCE:
        raise ValueError("nonce mismatch")
    return claims

if __name__ == "__main__":
    result = validate_id_token(os.environ["LAB_SYNTHETIC_ID_TOKEN"])
    print({"subject": result["sub"], "acr": result.get("acr")})
```

### 6.4 Explanation

`PyJWKClient` fetches keys from the trusted JWKS URL and selects the key matching the token's key identifier. `jwt.decode` verifies the signature with the restricted algorithm list, then checks audience and issuer. The `require` option enforces the presence of mandatory claims, and expiry is checked by default. The nonce check is explicit because the library cannot know the expected request value. Algorithms are restricted to prevent confusion attacks. [[29-Signature-and-Algorithm-Confusion]] explains why an unrestricted algorithm list is dangerous.

### 6.5 Execution and Expected Output

Set the environment variables to values from a local lab provider. A valid synthetic token produces a small object with its subject and assurance context. An invalid signature or wrong audience raises an exception. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The function raises on any failed check, which is the correct fail-closed behavior. Security depends on a trusted JWKS URL and a restricted algorithm list. Limitations are that key caching, clock skew tolerance, and encryption are not shown. A small test should assert that a token with the wrong audience is rejected, that a token with a wrong nonce is rejected, and that a valid token passes.

### 6.7 Fetching UserInfo

The access token from the same flow can be used at the UserInfo endpoint. The RP must still treat the response as data from a trusted endpoint and should bind the subject to the validated ID token subject. [[37-UserInfo-Retrieval]] covers the implementation.

## 7. Advanced Topics

### 7.1 Assurance in the ID Token

The `acr` and `amr` claims describe the authentication context. An RP with a policy that requires multi-factor authentication must check them. A client that ignores these claims accepts any login, including a single-factor one. [[23-Issuer-Subject-Audience]] and [[17-Authentication-Context]] explain the claims. This is where IAM policy meets OIDC transport.

### 7.2 Session Boundaries

An OIDC login creates an OP session and an RP session. These have different lifetimes and different logout behavior. Ending one does not automatically end the other. [[18-IdP-Session]] and [[19-Application-Session]] explain the distinction. [[23-Logout-Propagation]] covers the propagation problem. A design that treats them as one session will leak access after logout.

### 7.3 Key Rotation and Caching

The OP rotates signing keys periodically. The JWKS endpoint may contain multiple keys during a rotation window. The RP should cache keys but refresh when it encounters an unknown key identifier. [[26-Key-Rotation]] explains the process. A client that never refreshes will reject valid tokens after rotation. A client that fetches on every request is slow and gives the OP a denial-of-service surface.

### 7.4 Failure Modes and Audit

OIDC failures include audience mismatch, stale keys, clock skew, and nonce loss. Each should be logged with the expected and received values, but never with the token itself. [[36-SSO-Audit-Logging]] discusses correlation. Audit records should allow an investigator to answer which OP issued an assertion, which RP accepted it, and at what assurance level.

### 7.5 OIDC in Federation and SSO

OIDC is one of the main protocols for web single sign-on. An OP can serve many RPs, and a single login can grant access to all of them. [[13-OIDC-for-SSO]] and [[33-OIDC-SSO-Integration]] cover the integration. The RP must still validate every token; federation does not remove validation obligations. [[06-OIDC-and-SSO]] explains the broader relationship.

### 7.6 Machine Clients

A machine client using client credentials obtains an access token but no ID token, because there is no user. It authenticates itself with a secret, a certificate, or a signed assertion. OIDC Core does not define an ID token for this case. [[16-Client-Credentials-Grant]] covers the grant. This distinction prevents a common mistake: trying to derive user identity from a machine token.

### 7.7 Operational Checks

A team operating OIDC should run a short set of checks on a regular schedule. Confirm that the discovery issuer matches the configured issuer. Confirm that the JWKS endpoint returns keys whose identifiers match tokens currently in use. Confirm that RPs reject a token with a wrong audience, a wrong nonce, and an expired time. Confirm that logout propagates to every RP in the test set. Confirm that assurance claims survive the journey from the OP to the RP session. Each check is small, and together they catch the configuration drift that causes most federated login incidents.

These checks belong in a lab that uses synthetic identities. [[33-OIDC-SSO-Integration]] describes an integration pattern that can be adapted for such a lab. Results should be recorded as evidence, not as informal observations, because a future reviewer needs to know what was tested and when.

## 8. How OAuth and OIDC Depend on Each Other

OIDC depends on OAuth for the transport of authorization codes and access tokens. It does not replace OAuth; it adds a standardized identity payload and validation rules on top. OAuth can be used alone for API delegation, but it cannot safely answer the question "who logged in".

The dependency runs in one direction. OAuth does not require OIDC. A system that only needs API access can use OAuth alone. A system that needs a user login should use OIDC. Combining the two correctly means using the ID token for login and the access token for API calls, never swapping their roles. [[14-OAuth-and-SSO-Distinction]] explains a related distinction in the SSO context.

> [!important]+ Design rule
>
> Create the local session only after the ID token passes full validation. Use the access token only for authorized API calls. Keep the two artifacts separate in storage and in code.

## 9. Common Mistakes and Misconceptions

- Treating a decoded JWT payload as validated data.
- Using the access token as proof of login.
- Checking the signature but skipping issuer or audience.
- Reusing the state value as the nonce.
- Ignoring the `acr` and `amr` claims when policy requires MFA.
- Failing to refresh JWKS keys after rotation.

## 10. Summary

OpenID Connect adds an identity layer to OAuth. The ID token proves that the OP asserted an authentication event; the access token authorizes API access. Validation is mandatory and includes signature, issuer, audience, expiry, and nonce. The OP is a trusted authority, but every artifact it emits must still be checked at the relying party.

## References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OpenID Foundation specifications](https://openid.net/developers/specs/) — OpenID Foundation. Accessed 2026-11-27.
