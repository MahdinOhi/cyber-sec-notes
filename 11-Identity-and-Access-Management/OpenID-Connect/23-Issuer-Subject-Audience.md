---
title: Issuer Subject Audience
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - id-token
  - claims
  - validation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc7519
  - https://www.rfc-editor.org/rfc/rfc9207
---

# Issuer Subject Audience

> [!info]+ Key idea
>
> The issuer claim names who created an ID token, the subject claim names the authenticated user, and the audience claim names the application that should accept it. A relying party must check all three against values it chose in advance, not against values supplied by the token.

## Introduction

An ID token is a statement made by one system about a person, intended for one application. Three claims carry the core of that statement. The issuer claim, written `iss`, answers who made the statement. The subject claim, written `sub`, answers who the statement is about. The audience claim, written `aud`, answers who was supposed to receive it.

These claims are small pieces of text, but they carry the entire security meaning of the token. A valid signature proves that some key signed the token. It does not prove that the signer is the provider you expected, that the person is the user you think, or that the token was meant for your application. Only careful checking of issuer, subject, and audience establishes those facts.

This note explains each claim in depth, shows how they connect to discovery metadata and to client registration, and gives practical validation code. It also explains the mistakes that lead to cross-tenant access and account-linking failures. Time related claims are covered in [[24-Expiration-and-Issued-At]], and the complete validation order is in [[27-ID-Token-Validation-Steps]].

## The Three Questions

The following table presents the three claims side by side. Keep this table in mind when reading a token during debugging.

| Claim | Question it answers | Example value | What the relying party compares it with |
|---|---|---|---|
| `iss` | Who issued the token | `http://localhost:8080/realms/synthetic` | The issuer value loaded from its own configuration |
| `sub` | Which user was authenticated | `alice-test` | The stored identifier for the user, usually paired with `iss` |
| `aud` | Which client should accept it | `synthetic-client` | Its own registered client identifier |

All three values are strings, although `aud` may also be an array of strings. OpenID Connect requires the issuer and subject values to be compared as exact strings. There is no normalisation, no case folding, and no partial matching. A trailing slash matters. A different port matters. An HTTP scheme matters.

## The Issuer Claim

### What the Issuer Identifier Means

The issuer identifier is a URL that uniquely names the identity provider. It is not simply the address where you reach a login page. It is the exact string that the provider publishes in its discovery document as the `issuer` member, and the same string that appears in every ID token it issues. OpenID Connect Core 1.0 requires an exact match between the two.

The requirement exists because the issuer value is the anchor of trust. Discovery tells a relying party where to find the authorization endpoint, the token endpoint, and the JWK Set. If an attacker can substitute a different issuer string, they can point the application at their own endpoints and keys. Checking `iss` against a locally configured value breaks that attack.

A beginner may ask why the discovery document cannot simply be trusted. Discovery is fetched from a URL that was configured in advance, so the document itself is trustworthy. The problem is that a token arrives through the browser, and an attacker can supply a token from a different provider. The `iss` check detects that substitution. RFC 9207 adds a related protection by requiring the issuer to be returned in the authorization response, so a client can detect a mix-up before it exchanges the code.

### Exact Matching in Practice

The safest design stores the expected issuer as a configuration value in the application, loaded from a secret manager or a trusted deployment file. The application fetches discovery from a URL derived from that value and then checks that the `issuer` member in the metadata matches the configured value. When an ID token arrives, the application checks the token's `iss` claim against the same configured value.

Consider a synthetic local provider with issuer `http://localhost:8080/realms/synthetic`. A token whose `iss` is `http://localhost:8080/realms/synthetic/` with a trailing slash is a different issuer and must be rejected. A token whose `iss` uses `https` instead of `http` is also different. These differences look cosmetic, but treating them as equivalent could allow a token from an unexpected deployment to be accepted.

### Multi-Tenant Issuers

Some providers host many tenants under one base address. Each tenant has its own issuer string, such as `http://localhost:8080/realms/tenant-a` and `http://localhost:8080/realms/tenant-b`. Each tenant also has its own discovery document and its own signing keys. A relying party that supports several tenants must keep a separate configuration entry for each one and select the right entry before validating a token.

A frequent error is to accept any issuer whose prefix matches the base address. That design lets a token from tenant B be used in a session for tenant A, which is a cross-tenant authorization failure. The correct design uses an exact lookup in a map of allowed issuers.

## The Subject Claim

### What the Subject Identifier Means

The subject claim identifies the authenticated principal at the provider. OpenID Connect requires the issuer to assign a subject value that is locally unique and never reassigned to another principal. This property is called stability. It lets a relying party use the pair of issuer and subject as a durable identifier for an account.

Stability matters when a user changes their email address. If an application used the email address as the account key, a change would break the link to the local account. If it uses the subject value, the link survives because the provider keeps the same subject for the same person.

> [!important]+ Never derive identity from email alone
>
> Do not treat an email claim as an account identifier. Email addresses can change, can be reassigned, and may be unverified. Use the pair of issuer and subject as the primary key, then link the email as an attribute that can be updated.

### Public and Pairwise Subjects

OpenID Connect Discovery publishes a member named `subject_types_supported`. It may contain `public` or `pairwise`. A public subject is the same value for every relying party that interacts with the user at that provider. A pairwise subject is different for each relying party, so two applications cannot correlate the same person by comparing subject values.

A pairwise subject protects privacy. It also changes the account-linking strategy. With public subjects, the tuple of issuer and subject identifies the same person across applications. With pairwise subjects, the value only makes sense inside one client, and the provider must return a different value to each client. The relying party still stores the value it receives; it simply cannot compare it with values from other clients.

### Subjects Are Opaque

Treat the subject value as opaque. It may be a UUID, a number, or a string with internal structure, but the relying party must not parse it. Parsing invites assumptions such as reading a tenant name from a prefix, and those assumptions break when the provider changes its format. Store the exact string, compare it with the exact string, and never display it as a human-friendly name.

A related rule concerns reassignment. If a provider reuses a subject value for a different person, every relying party that trusts it will link the new person to the old account. A provider that follows the specification will not do this, but a relying party should still watch for unexpected changes in other attributes and require a step-up check before granting access to sensitive data.

## The Audience Claim

### Who Should Accept the Token

The audience claim identifies the intended recipient. For an ID token, the audience must contain the client identifier of the relying party. Most providers use a single string. RFC 7519 allows an array when several parties are intended to consume the token.

The reliance party must check that its own client identifier appears in the audience. A token intended for another client has a valid signature and a valid issuer but is not yours. Accepting it would let a different application's user into your application, which is a confused-deputy problem.

The comparison uses the exact client identifier string registered with the provider. Case matters. A trailing slash matters. A renamed client in a deployment must update the configuration everywhere.

### Multiple Audiences and the `azp` Claim

When an ID token has several audiences, OpenID Connect Core 1.0 requires an additional claim named `azp`, short for authorized party. Its value must be the client identifier of the party that requested the token. A relying party that sees an `azp` claim must check that it equals its own client identifier. The rule prevents a token minted for a group of clients from being replayed against a client that was not the requester.

Some libraries perform this check automatically when the expected client identifier is supplied. Others require an explicit option. Read the documentation of your library and confirm the behaviour with a test token from your local provider.

### Audience of ID Tokens and Access Tokens

ID tokens and access tokens have different audiences. The audience of an ID token is the client application, because the token is a statement for that application about an authentication event. The audience of an access token is the resource server, because the token authorizes an API call. A relying party must not send an ID token to an API, and an API must not accept one as authorization.

RFC 8707 defines a resource indicator parameter that lets a client tell the authorization server which resource it wants to access. When a provider supports it, the access token audience reflects that resource. This topic is covered in the OAuth 2.0 notes at `OAuth2/34-Token-Expiration-and-Audience.md`.

## How the Claims Fit Together

The diagram below shows the relationship between the three claims and the relying party's checks.

```mermaid
flowchart TD
  OP["Synthetic identity provider"] -->|"issues"| T["ID token"]
  T --> C1["iss equals configured issuer"]
  T --> C2["aud contains client identifier"]
  T --> C3["sub stored as user key"]
  C1 --> A["Accept only if all checks pass"]
  C2 --> A
  C3 --> A
  C1 --> X["Reject otherwise"]
  C2 --> X
  C3 --> X
```

The three checks are independent. A token can fail the issuer check and pass the audience check, or the reverse. Every check must succeed. The subject check differs from the others because it does not compare against a single expected value; it determines which local account the token refers to.

## Practical Validation of Issuer and Audience

### Python with PyJWT

Purpose: verify issuer and audience claims with a maintained library. Prerequisites: Python 3.9 or later and a synthetic ID token from a local provider. Dependencies: `PyJWT` and `requests`. Installation: `python -m pip install PyJWT requests`. All endpoints and identifiers are read from environment variables.

```python
import os
import jwt
import requests

expected_issuer = os.environ["OIDC_ISSUER"]
client_id = os.environ["OIDC_CLIENT_ID"]
token = os.environ["OIDC_ID_TOKEN"]

metadata_url = expected_issuer.rstrip("/") + "/.well-known/openid-configuration"
metadata = requests.get(metadata_url, timeout=10).json()
if metadata["issuer"] != expected_issuer:
    raise ValueError("Discovery issuer differs from configured issuer")

jwks = requests.get(metadata["jwks_uri"], timeout=10).json()
used_key = next(k for k in jwks["keys"] if k.get("kid") == "synthetic-2026-01")
public_key = jwt.algorithms.RSAAlgorithm.from_jwk(used_key)

claims = jwt.decode(
    token,
    public_key,
    algorithms=["RS256"],
    issuer=expected_issuer,
    audience=client_id,
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
print(claims["iss"], claims["sub"], claims["aud"])
```

The code first verifies that the discovery document describes the issuer you configured. This step prevents a configuration error from silently accepting a different provider. It then selects a key and verifies the token, asking the library to check issuer and audience. The expected output format is three values on one line: the issuer, the subject, and the audience.

Error handling: `InvalidIssuerError` means the token came from a different issuer. `InvalidAudienceError` means it was intended for another client. `MissingRequiredClaimError` means a required claim was absent. Security considerations: never derive `expected_issuer` from the token itself. Limitations: the snippet uses a fixed key identifier for clarity and does not check the nonce. [[36-ID-Token-Validation-Code]] shows a complete version. Testing: create two synthetic clients in the local provider and confirm that a token for client A is rejected when `OIDC_CLIENT_ID` names client B.

### Node.js with jose

Purpose: perform the same checks in a Node.js relying party. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = process.env.OIDC_ISSUER;
const clientId = process.env.OIDC_CLIENT_ID;
const token = process.env.OIDC_ID_TOKEN;

const JWKS = createRemoteJWKSet(
  new URL(issuer.replace(/\/$/, "") + "/.well-known/jwks.json")
);
const { payload } = await jwtVerify(token, JWKS, {
  issuer,
  audience: clientId,
  algorithms: ["RS256"],
  requiredClaims: ["iss", "sub", "aud", "exp", "iat"],
});
console.log(payload.iss, payload.sub, payload.aud);
```

`createRemoteJWKSet` builds a caching key source from the provider address. `jwtVerify` verifies the signature and checks issuer, audience, and required claims in one call. The explicit `algorithms` array pins the signing algorithm. Expected output format matches the Python example.

Error handling: a thrown `JWTClaimValidationFailed` indicates a claim mismatch, while `JWKSNoMatchingKey` indicates that no published key could verify the signature. Security considerations: the URL passed to `createRemoteJWKSet` must be derived from configuration, never from the token. Limitations: the example resolves the JWK path from a local-provider convention; read `jwks_uri` from discovery in production. Testing: modify the audience in a synthetic token configuration and confirm rejection.

## Multi-Tenant Pitfalls

A multi-tenant relying party has to choose the correct issuer configuration before it can validate anything. The authentication response can help through the `iss` parameter defined in RFC 9207, but that parameter is still data from the browser and should be treated as a hint that is compared with an allowed entry, not as proof.

The common failure is a lookup by prefix or by a value taken from the token. Both approaches let an attacker choose which tenant configuration the application uses. The safe approach uses a value the application already knows, such as the tenant selected in the URL path or a subdomain, and then verifies that the token's issuer matches the configuration for that tenant exactly.

Account linking adds another dimension. If a user can link an external identity to a local account, the link must be keyed by issuer and subject together. Two different providers may use the same subject value for different people. Keying only on subject can merge unrelated accounts. [[32-Account-Linking-Vulnerabilities]] explains the attack and the safe procedure.

## Subject Types in Depth

The choice between public and pairwise subjects affects more than privacy. A public subject makes it easy for a single organisation to use one account database across several applications, because the same subject value appears at each relying party. That convenience comes with a cost: two applications can compare subject values and build a profile of the person across services.

A pairwise subject prevents that correlation. The provider derives a different subject for each client, often by hashing the pair of user identifier and client identifier with a provider secret. The derivation must be stable for the same user and client, and different for different clients. The relying party never sees the input to that derivation and does not need to.

When a provider supports both types, the client registration decides which one applies. A relying party should read `subject_types_supported` from discovery and understand which type it requested. If the type changes during a provider migration, existing account links may break. Plan a migration that maps old subject values to new ones inside the provider, rather than trying to guess the mapping in the application.

Another detail concerns subject reassignment. The specification forbids assigning the same subject to two different principals at the same issuer. This rule is what makes the issuer and subject pair safe as an account key. If a provider cannot honour it, the relying party should add a second factor such as a verified email or a user handle that is checked at every new login, and should treat any change as a potential account-takeover signal.

## How Libraries Enforce These Checks

Maintained libraries make issuer and audience checking part of the verification call rather than an optional extra step. In PyJWT, passing the `issuer` and `audience` arguments to `jwt.decode` causes it to reject mismatches. In the Node.js `jose` library, passing `issuer` and `audience` to `jwtVerify` does the same. This design is deliberate: it makes the safe path the short path.

A remaining responsibility is to supply the correct expected values. A library cannot know which issuer your application trusts, so it checks against what you pass. Passing a value read from the token would make the check meaningless. This is why the configuration must come from a trusted local source.

Some older libraries silently skip a check when the expected value is absent. If your library does this, add an explicit check after verification and write a test that removes each claim in turn. The test suite should confirm that an ID token without `iss`, without `aud`, or with a different `sub` is always rejected.

## Lab Exercise: Forcing Each Failure

Purpose: confirm that your relying party rejects tokens with the wrong issuer or audience. Prerequisites: a local test provider, two synthetic client registrations, and the validation code from [[36-ID-Token-Validation-Code]]. Dependencies follow that note. No secret is stored in the source.

The procedure is short. First, sign in to the local provider as the synthetic user `alice-test` and capture the ID token in a variable named `OIDC_ID_TOKEN`. Validate it with the correct issuer and client identifier and record the success. Next, change only the expected issuer value to a second synthetic realm, such as `http://localhost:8080/realms/other`, and repeat. The validation must fail with an issuer error. Finally, restore the issuer and change the expected client identifier to the second registered client. The validation must fail with an audience error.

```bash
export OIDC_ISSUER="http://localhost:8080/realms/synthetic"
export OIDC_CLIENT_ID="synthetic-client"
python id_token_check.py

export OIDC_ISSUER="http://localhost:8080/realms/other"
python id_token_check.py
```

The expected output format for the first run is the issuer, subject, and audience values. The second run must produce an issuer mismatch error and no subject value. If it succeeds, the application accepts tokens from an untrusted realm and must be fixed before any further work.

Error handling in the lab: a connection error means the provider is not running. A missing key error means the token was signed by a key not published in that realm. Document which error you saw rather than assuming. Security considerations: use only synthetic realms and users. Limitations: this exercise tests claim checks, not the nonce or the signature algorithm allow-list; include those in [[ID-Token-Validation-Lab]].

## Relationship to Mix-Up Attacks

A mix-up attack occurs when an attacker causes a client to send its authorization code or token to the wrong provider. RFC 9207 addresses part of this problem by requiring the issuer to be included in the authorization response. A client that supports that parameter compares the returned issuer with the provider it intended to use before exchanging the code.

The ID token issuer check is the second line of defence. Even if the authorization response was manipulated, a token from an unexpected issuer will fail when compared with the configured value. Together with exact redirect URI matching and PKCE, these checks form a layered defence. The OAuth 2.0 note at `OAuth2/27-Mix-Up-Attacks.md` covers the authorization-side mechanics in detail, and [[28-Issuer-and-Audience-Validation]] collects the defensive rules in one place.

## Common Mistakes

The first mistake is comparing issuer strings with a prefix match or a case-insensitive match. The second is omitting the audience check because the application only has one client. A token from another client still matters even in that case. The third is ignoring the `azp` claim when it appears.

The fourth mistake is using the subject value as a display name or parsing it for meaning. The fifth is relying on the email claim as a stable identifier. The sixth is accepting an ID token at an API as an access token. Each mistake turns a cryptographically sound token into an authorization failure.

## Summary

The issuer claim identifies the provider and must match a locally configured value exactly. The subject claim identifies the authenticated user and should be stored as an opaque key paired with the issuer. The audience claim identifies the intended client and must contain your client identifier, with the `azp` claim checked when several audiences are present. These checks are independent of signature verification and of each other. All of them must pass before an authentication event is accepted.

## References

- [OpenID Connect Core 1.0, Section 2 and Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
