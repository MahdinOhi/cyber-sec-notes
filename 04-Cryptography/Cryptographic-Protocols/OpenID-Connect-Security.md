---
title: OpenID Connect Security
aliases:
  - OIDC Security
  - OpenID Connect Cryptography
tags:
  - cryptography
  - protocol
  - identity
  - web-security
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# OpenID Connect Security

> [!info]+ Key idea
>
> OpenID Connect adds an identity layer to OAuth 2.0 by returning a signed ID Token. Security depends on validating that token as a cryptographic object: verify the signature with the right published key, then check issuer, audience, expiry, nonce, and authentication context before trusting any claim.

## Purpose and scope

OpenID Connect, usually abbreviated OIDC, is specified by the OpenID Foundation rather than the IETF. Core 1.0 defines an ID Token and a UserInfo endpoint; Discovery 1.0 defines a metadata document at a well-known path. The specifications build directly on OAuth 2.0, which is documented in [[OAuth2-Security]].

The purpose is to let a relying party learn who the user is without handling the user's password. OAuth answers "is this token allowed to access this API"; OIDC answers "which authenticated user does this session represent". Web-session and browser details belong in `07-Web-Security/`. This note explains the cryptographic structure of the ID Token, key discovery, claim validation, and the attack surface created by multiple identity providers.

## Architecture, participants, and message sequence

The participants are the end user, the relying party, and the OpenID Provider. The provider performs user authentication and issues tokens. The relying party consumes the ID Token and may call the UserInfo endpoint with an access token to fetch additional claims.

The recommended flow is the authorization code flow with PKCE. The relying party sends an authorization request with `scope=openid`, a `nonce`, a `state` value, and a PKCE challenge. The provider authenticates the user and returns a code. The relying party redeems the code at the token endpoint, authenticating itself if it is confidential. The token response contains an access token and an ID Token. The relying party validates the ID Token before creating a local session.

```mermaid
flowchart TD
    A["Relying party generates nonce, state and PKCE verifier"] --> B["Authorization request with scope openid"]
    B --> C["Provider authenticates user"]
    C --> D["Redirect with code and state"]
    D --> E["Token request with code and PKCE verifier"]
    E --> F["Token response with access token and signed ID Token"]
    F --> G["Relying party verifies signature and claims"]
    G --> H["Optional UserInfo call with access token"]
```

The nonce is the OIDC-specific binding between the authentication request and the ID Token. The provider copies the request nonce into the token, and the relying party checks that it matches the value stored in the user's browser session. This prevents an attacker from replaying an old ID Token into a new session. The state value protects the redirect itself against cross-site request forgery.

## The ID Token and its claims

An ID Token is a JWT. Its header typically names the algorithm and the key identifier. Its payload contains registered claims. The required claims are `iss`, the issuer identifier; `sub`, a subject identifier unique to that issuer; `aud`, the audience, which must include the relying party's client ID; `exp`, the expiry time; and `iat`, the issuance time. Additional claims include `auth_time`, the time of the user's authentication; `acr`, the authentication context class reference; `amr`, a list of authentication methods; `nonce`; and `at_hash`, a hash of the access token used to bind the two together.

Because these claims are inside the signed payload, they are authenticated. A relying party that reads `sub` without verifying the signature is trusting attacker-controlled data. This mistake is the root of many OIDC vulnerabilities.

The `sub` claim may be public, meaning the same value for every relying party, or pairwise, meaning a different value derived per client. Pairwise subject identifiers reduce cross-site correlation but complicate account linking. Choosing between them is a privacy and operational decision, not a cryptographic one.

A provider may also encrypt the ID Token using JWE, so only the relying party can read the claims. This requires the relying party to publish a public encryption key during registration. Encryption does not replace signature validation; a signed and encrypted token is the strongest combination.

## Cryptographic primitives and algorithms

OIDC inherits JWT algorithms from the JOSE standards. RS256, RSASSA-PKCS1-v1_5 with SHA-256, is the historical default and remains widely used. ES256 uses ECDSA on the P-256 curve and produces shorter signatures. PS256 uses RSA-PSS and is preferred for new systems because it has a cleaner security proof than PKCS#1 v1.5. EdDSA with Ed25519 is supported by some providers. The mathematical background is in [[RSA-PSS]], [[ECDSA]], and [[Ed25519]].

Symmetric algorithms such as HS256 are technically possible but are a poor fit for most OIDC deployments: they require the relying party and provider to share a secret, and validation then also permits an attacker to forge tokens if the secret leaks. Asymmetric algorithms let the provider publish only its public key.

The signature covers the encoded header and payload as an ASCII string. Verification requires selecting the correct public key. Providers publish a JSON Web Key Set at a `jwks_uri` advertised in the discovery document. Each key has a `kid` value that corresponds to the `kid` in the token header. Rotation is handled by overlapping keys, as described in [[OAuth2-Security]].

## Key establishment and discovery

There is no interactive key exchange in OIDC. The relying party obtains the provider's public keys through the discovery document and the JWKS endpoint. Discovery is retrieved from `/.well-known/openid-configuration` under the issuer identifier. The document lists the issuer, authorization and token endpoints, the JWKS URI, supported response types, subject types, and supported signing algorithms.

Discovery must be fetched over TLS and the issuer string in the metadata must match the issuer string in the ID Token exactly. A mismatch may indicate that an attacker substituted a metadata document. In high-assurance deployments the provider's configuration is pinned rather than discovered dynamically, because dynamic discovery expands the trust boundary.

OpenID providers may sign requests and responses in additional ways. JWT-Secured Authorization Requests, defined in RFC 9126 and often abbreviated PAR, let the client push a signed request object to the provider. JWT-Secured Authorization Responses, defined in RFC 9101 and abbreviated JARM, let the provider return a signed response. Both reduce the scope for tampering in the browser.

## Authentication, integrity, and replay protection

The relying party treats the ID Token as a credential and must validate it in full. The validation order matters: first parse the header and choose an algorithm from an allow-list, then select the key by `kid`, then verify the signature, and only then examine the claims. Checking claims before the signature invites confusion attacks.

Required claim checks are listed below.

- The `iss` value must exactly equal the expected issuer identifier.
- The `aud` value must contain the relying party's client ID. If it contains several audiences, the client should reject the token unless it is prepared to handle the ambiguity.
- The current time must be between `iat` and `exp`, with a small clock-skew allowance.
- The `nonce` must equal the value stored for the current authorization request.
- If `auth_time` is present and the application requires recent authentication, it must be recent enough.
- The `acr` and `amr` values must satisfy the application's authentication policy.
- If the flow used the code flow and `at_hash` is present, the hash of the access token must match.

Replay protection comes from the nonce, the short expiry, and the single-use authorization code. A captured ID Token cannot be reused in a fresh session because the nonce differs. A captured token used within its own session window is still a problem, which is why TLS and secure cookie handling matter as much as the token itself.

## Trust model and security assumptions

The relying party trusts the OpenID Provider to authenticate users correctly and to sign tokens with a protected key. It does not need to trust the browser or the network beyond TLS. When several providers are supported, the relying party must keep issuer state per request to avoid mix-up attacks, exactly as in OAuth.

OIDC assumes the provider's signing keys are not compromised, the discovery document is authentic, the relying party validates all claims, and the browser session cannot be forged. It does not protect against a compromised user device or a malicious relying party that ignores the meaning of the claims.

## Common attacks and failure modes

Signature validation failures dominate. Accepting the `none` algorithm, using the provider's public key as an HMAC secret, or ignoring the `kid` and trying any key allow an attacker to forge tokens. Audience confusion is another frequent issue: a token issued to a different client may be accepted if `aud` is not checked.

ID Token substitution across providers is the OIDC form of the mix-up attack. If a client does not store which issuer a request began with, an attacker can redirect the flow and have a token from one provider accepted as if it came from another. The `iss` claim check is the primary defence.

Nonce reuse or omission enables replay. Leaked tokens in browser history or Referer headers enable session takeover. Weak client authentication at the token endpoint enables code theft. In high-value deployments, providers use FAPI profiles, which add stricter requirements around signed requests, sender-constrained tokens, and algorithm selection.

## Defensive configuration and practical implementation

A hardened relying party uses the code flow with PKCE, a unique nonce per request, exact issuer and audience matching, an algorithm allow-list, sender-constrained access tokens, and a bounded JWKS cache. The following JSON illustrates a typical decoded ID Token payload. It is an example, not a real token:

```json
{
  "iss": "https://id.example.com",
  "sub": "248289761001",
  "aud": "client-123",
  "exp": 1820000000,
  "iat": 1819996400,
  "auth_time": 1819996300,
  "nonce": "random-value-from-the-session",
  "acr": "urn:example:loa:2",
  "amr": ["pwd", "otp"]
}
```

Each claim has a validation purpose. The `amr` array shows that a password and a one-time password were both used, which may satisfy a policy requiring multi-factor authentication. The `acr` value gives a comparable assurance level. These values are only as trustworthy as the signature that covers them.

The following Python snippet shows the shape of a careful validation step using a maintained library. It is illustrative and assumes the key and expected values are already available:

```python
from jwt import decode

claims = decode(
    id_token,
    key=provider_public_key,
    algorithms=["PS256", "ES256"],
    audience="client-123",
    issuer="https://id.example.com",
)
assert claims["nonce"] == session["expected_nonce"]
```

The explicit algorithm list is the critical argument. Without it, a library might honour a header-supplied algorithm chosen by an attacker.

## Authentication context and step-up authentication

Two OIDC claims let a relying party express assurance requirements. The `acr` claim names an authentication context class, for example a level indicating that a second factor was used. The `amr` claim lists the methods actually used, such as a password and a one-time password. A relying party can request a minimum level through the `acr_values` parameter in the authorization request, and the provider returns the achieved level in the ID Token.

This is a policy mechanism carried inside a signed object. Its security depends entirely on the provider's authentication policy and on the relying party refusing to accept a lower level than required. A client that requests multi-factor authentication but accepts any `acr` value gains no assurance. Similarly, a provider that returns a high `acr` for a password-only login undermines every downstream decision based on the claim.

The OpenID Connect spec also supports requesting a maximum authentication age with `max_age`. If the user authenticated longer ago than requested, the provider must re-authenticate them. The result appears in `auth_time`. This is useful for sensitive operations such as changing a password or approving a payment, where a recent authentication is required even though an existing session exists.

Claims can be returned in the ID Token or fetched from the UserInfo endpoint using the access token. The UserInfo response is protected by TLS but is not signed by default, so an attacker who can tamper with the response between the provider and client could alter profile claims. Applications that need strong guarantees about profile data should use the signed claims in the ID Token or a signed UserInfo response.

## Multi-provider mix-up defence in practice

Consider a relying party that supports two providers, one for employees and one for partners. It begins each flow by generating a fresh state and nonce, storing them in a server-side session together with the issuer it selected. The authorization request is sent to that issuer. When the response returns, the client first checks that the `state` matches the stored value, which ties the response to the browser session. It then checks the `iss` parameter from RFC 9207, or the `iss` claim in the ID Token, against the stored issuer. Only after those two checks does it fetch the provider metadata and JWKS for that issuer and verify the signature.

Without the issuer check, an attacker controlling one provider can start a flow with that provider, redirect the browser to the honest provider, obtain a code or token from the honest provider, and deliver it to the client through the attacker's redirect path. The client, believing the response came from the attacker's provider, would send the code to the attacker's token endpoint and disclose it. The exact issuer binding breaks this because the client would notice that the issuer in the response differs from the one it stored.

A second defence is to use a distinct redirect URI for each provider. Then the URI on which the response arrives tells the client which provider should have issued it. RFC 9700 treats this as a fallback, because it is harder to automate and can be undermined if an attacker registers a new client at the honest provider using the same redirect URI.

Finally, discovery metadata must be fetched from a trusted issuer URL over TLS, and the issuer string in the metadata must be compared with the requested issuer. A client that accepts metadata from a URL embedded in the authorization response is trusting attacker-supplied configuration and can be redirected to attacker-controlled token and JWKS endpoints.

## A practical validation checklist

A relying party can turn the validation requirements into an ordered procedure. The value of the ordering is that each step limits what an attacker can influence in later steps.

1. Confirm that the response contains an ID Token and that the token has three base64url-encoded segments.
2. Decode the header and select an algorithm from a locally configured allow-list. Reject `none`, unknown algorithms, and any algorithm not expected from this provider.
3. Obtain the provider's JWKS from metadata fetched over TLS for the expected issuer, and select the key whose `kid` matches the token header. If no key matches, perform at most one bounded refresh, then fail.
4. Verify the signature. Discard the token on failure without examining any claim.
5. Compare `iss` with the expected issuer using exact string equality, including the scheme and any trailing slash.
6. Confirm that `aud` contains this client's ID. If the client appears in multiple audiences, reject unless the application is designed for it.
7. Check the times. `exp` must be in the future and `iat` must not be implausibly far in the future; a small skew allowance of a few minutes is normal.
8. Compare `nonce` with the value stored for the current browser session, then invalidate the stored value.
9. Check `auth_time` and `acr` against the requirements of the operation being performed.
10. Only after all checks pass, create the local session from the verified claims.

Testing should include negative cases. A token signed with the wrong key, a token with the `aud` of another client, an expired token, a token with a changed `iss`, an `alg` of `none`, and a token whose algorithm was switched from RS256 to HS256 must all be rejected. A test suite that only checks the happy path will not catch the most common OIDC vulnerabilities.

## Relationship to the rest of the vault

OIDC sits on OAuth, documented in [[OAuth2-Security]]. Web-session and browser security belong in `07-Web-Security/`. The JWT primitives are in [[Digital-Signatures]], [[RSA-PSS]], [[ECDSA]], and [[Key-Formats]]. Identity federation and assurance levels belong in `11-Identity-and-Access-Management/`.

## References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation, 2014. Accessed 2026-11-24.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation, 2014. Accessed 2026-11-24.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-24.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-24.
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF, 2022. Accessed 2026-11-24.
- [RFC 9126: OAuth 2.0 Pushed Authorization Requests](https://www.rfc-editor.org/rfc/rfc9126) — IETF, 2022. Accessed 2026-11-24.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF, 2025. Accessed 2026-11-24.
- [FAPI Part 2: Advanced Security Profile](https://openid.net/specs/openid-financial-api-part-2-1_0.html) — OpenID Foundation, 2021. Accessed 2026-11-24.
