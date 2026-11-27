---
title: Issuer and Audience Validation
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - validation
  - issuer
  - audience
  - security
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc9207
  - https://www.rfc-editor.org/rfc/rfc9700
---

# Issuer and Audience Validation

> [!info]+ Key idea
>
> Issuer and audience validation answers two questions before any user is accepted: did this token come from the provider we configured, and was it meant for this application. Both answers must come from exact string comparisons against locally held values, never from the token itself.

## Introduction

A digital signature proves that a token was signed by a particular key. It does not prove that the signer is the provider you intended to use. A provider can host several tenants, an attacker can register a malicious provider, and a token minted for one application can be presented to another. Issuer and audience checks close those gaps.

These two checks are small pieces of code and are often the first things developers omit. Omitting them turns a strong cryptographic protocol into a weak one. A token from any provider that the attacker controls, or from any client in the same organisation, can be used to sign in.

This note explains the exact rules, the attacks they prevent, and the way maintained libraries implement them. It assumes the signature has already been verified as described in [[27-ID-Token-Validation-Steps]].

## Threat Model

Consider four attacks that issuer and audience checks prevent.

A cross-tenant attack uses a token from another tenant of the same provider. If the application accepts any token signed by a key in a shared JWK Set, a user from tenant B can enter tenant A.

A malicious provider attack uses a token from an identity provider the attacker registered. If the application accepts a token from any issuer that happens to have a valid signature, the attacker can choose any subject value and sign in as that user.

A cross-client attack uses an ID token issued to a different client of the same provider. The user may have legitimately signed in to that other client, but the token was not meant for your application.

A mix-up attack manipulates the browser so that the client talks to a provider other than the one it intended. The `iss` parameter in the authorization response, defined in RFC 9207, helps detect this early. The issuer claim in the ID token is the definitive check.

## Exact Matching Rules

### Issuer Matching

OpenID Connect Core 1.0 requires the issuer claim to match the Issuer Identifier exactly. There is no normalisation. A trailing slash is a difference. A change from HTTP to HTTPS is a difference. A change in port or realm name is a difference.

The expected issuer is stored in the relying party's configuration. It is the same string that appears as the `issuer` member in the discovery document. A good implementation verifies at start-up that the two are equal, so that a misconfigured URL is caught before any user logs in.

The same string is used to build the discovery URL. The client appends `/.well-known/openid-configuration` to the issuer value. If the issuer has a path component such as a realm name, the path must be preserved. [[07-Provider-Metadata-and-Discovery]] describes the layout.

### Audience Matching

The audience claim must contain the client identifier registered with the provider. If the value is a string, it must equal the client identifier. If it is an array, the client identifier must be one of its members. Libraries usually accept both forms when you pass a single expected audience.

When an ID token has more than one audience, OpenID Connect Core 1.0 requires an `azp` claim. Its value must equal the client identifier of the party that requested the token. A relying party must check `azp` whenever it is present. This stops a token issued for a group of clients from being used by a client that was not the requester.

The client identifier is a string chosen during registration. It is not the application name, not a host name, and not a database number. Case and punctuation matter.

## Attack and Defence Diagram

The diagram below shows a cross-client token and the gates that reject it.

```mermaid
flowchart TD
  A["Attacker obtains token for client B"] --> B["Token has valid signature"]
  B --> C["Issuer matches configured issuer"]
  C --> D["Audience check compares client B with client A"]
  D --> E["Mismatch so token rejected"]
  F["Legitimate token for client A"] --> G["Audience matches client A"]
  G --> H["Continue to nonce and time checks"]
```

The attacker's token passes the first two gates, which is why signature verification alone is not enough. The audience gate is the decisive one. A legitimate token continues to the remaining checks.

## Practical Code

### Python: Issuer and Audience Enforcement

Purpose: enforce issuer and audience checks with PyJWT. Prerequisites: Python 3.9 or later and a synthetic token from a local provider. Dependencies: `PyJWT`, `requests`. Installation: `python -m pip install PyJWT requests`. The issuer and client identifier are environment variables.

```python
import os
import jwt
import requests

ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
TOKEN = os.environ["OIDC_ID_TOKEN"]

meta = requests.get(
    ISSUER.rstrip("/") + "/.well-known/openid-configuration", timeout=10
).json()
if meta["issuer"] != ISSUER:
    raise ValueError("Configured issuer differs from discovery")

keys = requests.get(meta["jwks_uri"], timeout=10).json()["keys"]
kid = jwt.get_unverified_header(TOKEN).get("kid")
key_data = next(k for k in keys if k.get("kid") == kid and k.get("use") == "sig")
key = jwt.algorithms.RSAAlgorithm.from_jwk(key_data)

claims = jwt.decode(
    TOKEN,
    key,
    algorithms=["RS256"],
    issuer=ISSUER,
    audience=CLIENT_ID,
    options={
        "require": ["iss", "sub", "aud", "exp", "iat"],
        "verify_iss": True,
        "verify_aud": True,
    },
)
azp = claims.get("azp")
if azp is not None and azp != CLIENT_ID:
    raise ValueError("azp mismatch")
print(claims["iss"], claims["aud"])
```

The `issuer` and `audience` arguments cause PyJWT to reject mismatches. The `require` option prevents missing claims from slipping through. The explicit `azp` check covers the multi-audience case. Expected output format is the issuer and audience values on one line.

Error handling: `InvalidIssuerError` and `InvalidAudienceError` identify the two failures directly. A `KeyError` on `kid` means no published key matched; handle it with a single cache refresh as shown in [[26-Key-Rotation]]. Security considerations: do not disable `verify_iss` or `verify_aud` to make a test pass. Limitations: the snippet does not check nonce or time leeway. Testing: create two synthetic clients and confirm that a token for one is rejected by a configuration naming the other.

### Node.js: Issuer and Audience Enforcement

Purpose: enforce the same checks with the `jose` library. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = process.env.OIDC_ISSUER;
const clientId = process.env.OIDC_CLIENT_ID;
const JWKS = createRemoteJWKSet(new URL(process.env.OIDC_JWKS_URI));

const { payload } = await jwtVerify(process.env.OIDC_ID_TOKEN, JWKS, {
  issuer,
  audience: clientId,
  algorithms: ["RS256"],
  requiredClaims: ["iss", "sub", "aud", "exp", "iat"],
});
if (payload.azp !== undefined && payload.azp !== clientId) {
  throw new Error("azp mismatch");
}
console.log(payload.iss, payload.aud);
```

`jwtVerify` checks issuer and audience when those options are supplied. Expected output matches the Python example. A thrown `JWTClaimValidationFailed` indicates a mismatch. Security considerations: the JWK address must be read from discovery and stored in configuration. Limitations: the audience option accepts a string or an array; pass only your own client identifier. Testing mirrors the Python case.

## Library Behaviour to Verify

Different libraries handle arrays and optional claims in slightly different ways. Before relying on a library, confirm three behaviours with small tests.

First, does it reject a token whose audience is an array that does not contain your client identifier? Second, does it reject a token with no audience at all, or does it skip the check when the claim is absent? Third, does it check `azp` automatically, or must you do it? A test suite that removes each claim in turn answers these questions.

A related detail is the verification of `iss` during discovery. Some helpers fetch metadata and return it without checking the issuer member. That is acceptable only if your code performs the comparison. A mismatch at this stage means the discovery endpoint did not belong to the configured issuer, and no token from it should be trusted.

## Multi-Tenant Design

A multi-tenant application stores one configuration record per tenant. Each record contains the issuer, client identifier, and JWK Set address for that tenant. The request path or host name selects the record before any token is examined.

The most serious design error is selecting the record from the token's `iss` claim. That lets an attacker choose which configuration applies and effectively disables the issuer check. The second error is using a prefix match, such as accepting any issuer that begins with the provider's base URL. A token from a different realm then passes.

RFC 9207 can help a client detect a mix-up during the authorization response. The returned `iss` value is compared with the allow-list, and a mismatch stops the flow before a code exchange. This is an early warning, not a replacement for the ID token check. `OAuth2/27-Mix-Up-Attacks.md` explains the full attack.

## The Role of Exact String Comparison

Exact comparison means every character must match, including case, punctuation, path segments, and port numbers. It is deliberately strict because the issuer string is the name of a trust domain. Two strings that look similar to a person can name different security boundaries to a machine.

Consider a local lab provider with issuer `http://localhost:8080/realms/synthetic`. The string `http://localhost:8080/realms/Synthetic` differs only by one letter. A case-insensitive comparison would treat them as the same, yet they can be two separate realms with different users and different keys. The same reasoning applies to a trailing slash and to an explicit port.

Use the comparison function supplied by your validation library, and do not preprocess the values. Do not strip whitespace, lowercase the string, remove a trailing slash, or add a default port before comparing. If a provider changes its issuer string, update the configuration deliberately and review every client that depends on it.

Constant-time comparison is not required for issuer and audience because these values are not secrets. It is required for the nonce, which is a secret until the response arrives. Use `secrets.compare_digest` for the nonce and ordinary equality for issuer and audience.

## Audience Arrays and Resource Indicators

RFC 7519 allows the audience claim to be a single string or an array of strings. An array is used when a token is intended for several recipients. For an ID token the application must find its own client identifier in that array. It does not need the array to have exactly one member.

When several audiences are present, the `azp` claim identifies the party that caused the token to be issued. If your client identifier appears in the audience array but `azp` names another client, reject the token. That situation means the token was requested by a different party and merely lists your client as one of several audiences.

Resource indicators, defined in RFC 8707 for OAuth 2.0, affect access tokens rather than ID tokens. A client that wants to call an API sends a resource parameter, and the provider uses it to set the access token audience. An API must check that its own resource identifier is in the access token audience. A relying party must not reuse that logic for ID tokens, because the two kinds of token have different audiences by design.

A useful mental model is that an ID token is addressed to the client, while an access token is addressed to the resource server. Confusing the two leads to an application accepting an ID token as an API credential, or an API accepting a token that was never meant for it.

## Discovery Consistency Checks

Discovery is fetched from a URL derived from the configured issuer. A robust client checks three properties of the returned document before using it.

First, the `issuer` member must equal the configured value exactly. Second, the document must contain the endpoints the client needs, such as `authorization_endpoint`, `token_endpoint`, `jwks_uri`, and `userinfo_endpoint` when UserInfo is used. Third, the addresses should use HTTPS in any deployment beyond an isolated lab. A discovery document that points to a plain HTTP token endpoint would expose codes and tokens to interception.

The client should treat discovery as cached configuration with a bounded lifetime. If the document changes unexpectedly, for example the JWK Set address points to a different host, the client should alert rather than silently follow the change. A change of endpoint is a significant event that may indicate provider migration or an attack.

These checks do not replace token validation. They reduce the chance that the client builds its expected values from the wrong document.

## Case Study: Cross-Tenant Acceptance

A multi-tenant application hosted two synthetic tenants in a local provider. Each tenant had its own realm, its own client registration, and its own signing keys. A developer implemented tenant selection by reading the `iss` claim after decoding the token. The application then loaded the JWK Set for the selected tenant and verified the signature.

The test produced a serious flaw. A token from tenant B had a valid signature under tenant B's key, so verification succeeded. The application then used the tenant B configuration, found a matching local account, and granted access inside tenant A because the request path named tenant A. Every cryptographic check passed, but the trust settings came from the attacker's chosen token.

The fix had three parts. The tenant configuration is now selected from the request host before the token is read. The issuer claim is compared with that configuration's issuer using exact string equality. The audience claim is compared with that configuration's client identifier. A regression test issues a token for tenant B and sends it to the tenant A host, expecting rejection.

The lesson applies beyond tenants. Any design that uses the token to decide which validation rules to apply has the same weakness. Expected values must come from the application's own state.

## Verification Checklist

Use the following checklist when reviewing an implementation. Confirm that the issuer value is loaded from trusted configuration and compared exactly. Confirm that the audience check includes the registered client identifier and handles array form. Confirm that `azp` is checked when present. Confirm that no preprocessing normalises either string. Confirm that discovery is fetched from an address derived from the configured issuer and that the metadata issuer is compared.

Then run the negative tests. Remove the issuer claim and confirm rejection. Replace the audience with another client and confirm rejection. Add an `azp` value for another client and confirm rejection. Finally, use a token from a second realm and confirm rejection even though its signature is valid under that realm's key.

## Discovery as a Trust Anchor

Discovery gives a client the addresses it needs, but it also creates a dependency. If an attacker can change the discovery document or the address from which it is fetched, they can redirect the client to an authorization server they control. Transport security and a fixed configured address are the defences.

The configured issuer is the starting point. The client appends the well-known path to it and fetches over HTTPS with normal certificate validation. It then compares the metadata issuer with the configured value. Only after that comparison succeeds does it use the endpoint addresses. A client that skips the comparison trusts whatever document was returned, which defeats the purpose of configuration.

In an isolated lab, plain HTTP is acceptable because there is no real user and no real credential. Outside the lab, every metadata and token endpoint must use HTTPS. A deployment that terminates TLS at a proxy must ensure that the application verifies the certificate chain to the proxy rather than accepting any certificate.

## Operational Logging and Monitoring

Issuer and audience failures are useful signals. A single failure usually means a stale session or a mistyped configuration. A sudden increase across many users usually means a provider changed its issuer string, a client identifier was renamed, or an attacker is probing the application with tokens from another issuer.

Log the expected issuer, the received issuer, the expected client identifier, and the audience values from the token. These are not secrets. Do not log the token itself. Add a counter for each rejection reason and alert on changes in the rate. A graph of rejection reasons often reveals a configuration change before users report it.

During a provider migration, both issuers may be valid for a period. Add the new issuer to the allow-list deliberately, with a documented removal date. Do not solve the migration by relaxing the comparison. After the migration, remove the old entry and confirm that tokens from it are rejected.

## Defence in Depth with the Authorization Response

RFC 9207 requires the authorization server to include an `iss` parameter in successful authorization responses. A client that supports this parameter can compare the returned value with the issuer it expected before it exchanges the authorization code. That early check can stop a mix-up attack at a point where no token has been issued yet.

The parameter is still data that travelled through the browser. Treat it as a hint to be compared with the allow-list, not as proof. The definitive check remains the issuer claim inside the verified ID token. If the two values differ, reject the flow and investigate.

To use the defence, record the expected issuer in the per-request state stored in the browser session. When the authorization response returns with `state` and `iss`, look up the session record, compare both values, and only then exchange the code. A client that validates state but ignores the returned issuer loses this early warning.

## Testing with the Local Provider

Purpose: prove that issuer and audience checks reject the wrong values. Prerequisites: a local provider with two synthetic realms and two registered clients, plus the code in this note. Use only synthetic users such as `alice-test` and `bob-test`.

Procedure. Issue an ID token for client `synthetic-client` in realm `synthetic`. Validate it with the matching configuration and record the success. Repeat with `OIDC_CLIENT_ID` set to `second-client` and confirm an audience error. Repeat with `OIDC_ISSUER` set to the second realm and confirm an issuer error. Finally, issue a token in the second realm for `second-client` and validate it with the first realm's configuration; the signature check should fail because the keys differ, which shows why a valid signature is not enough by itself.

Expected output format is the issuer and audience on success, and a descriptive error on each failure. Error handling: a network error means the provider is not running; a missing key error means the realm was misconfigured. Security considerations: keep all values synthetic and delete temporary token files after the exercise. Limitations: this test does not cover nonce, time, or rotation; add those in [[ID-Token-Validation-Lab]].

## Common Mistakes

The first mistake is comparing issuer values loosely. The second is skipping the audience check because the application has only one client. The third is ignoring `azp` when several audiences are present. The fourth is accepting the issuer from the token as the source of truth for discovery.

The fifth mistake is treating an ID token as an access token. An access token intended for an API may have a different audience and is not proof of a user login. [[03-ID-Token-vs-Access-Token]] explains the distinction. The sixth is using the email claim as the account key instead of the issuer and subject pair.

A seventh mistake is following a discovery document whose issuer differs from the configured value. The endpoint addresses in such a document may belong to a different provider entirely. An eighth is logging the full token when debugging an audience failure; the log then becomes a store of reusable credentials. Keep logs to claim values and identifiers, and protect them accordingly.

### Evidence and Limitations

The examples in this note use synthetic realms and clients. No live provider was contacted while writing it, and the code is `NOT_TESTED`. Record the observed rejection reasons and provider version in the lab report. Do not paste token values into the report.

A passing audience test proves that the check exists. It does not prove that link lookup, nonce, or signature verification works. Run those gates from [[27-ID-Token-Validation-Steps]] separately.

### Residual Risk

A provider that deliberately issues tokens with a shared issuer value across tenants defeats this check. Use distinct issuer strings per tenant and reject any configuration that cannot express that distinction. A provider that reassigns issuer strings during migration requires a planned, reviewed update of every client.

## Summary

Issuer and audience validation is an exact comparison against values held in local configuration. It prevents cross-tenant, malicious provider, cross-client, and mix-up attacks. Check the issuer string character for character, check that the audience contains your client identifier, and check `azp` whenever it appears. Use the verification options in PyJWT or jose rather than manual comparisons, and verify with tests that each check rejects the wrong value.

## References

- [OpenID Connect Core 1.0, Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
