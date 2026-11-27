---
title: JWT Structure and JOSE
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - jwt
  - jose
  - tokens
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7519
  - https://www.rfc-editor.org/rfc/rfc7515
  - https://openid.net/specs/openid-connect-core-1_0.html
---

# JWT Structure and JOSE

> [!info]+ Key idea
>
> A JSON Web Token (JWT) is a compact, URL-safe way to carry a set of claims between two parties. JOSE is the family of standards that defines how those tokens are encoded, signed, encrypted, and described, and an OpenID Connect ID token is one specific use of that family.

## Introduction

OpenID Connect needs a way to carry a small set of facts about an authentication event from the identity provider (the server that signs a user in) to the relying party (the application that receives the sign-in). Those facts travel in a string that fits inside an HTTP header, a cookie, or a URL parameter. The string must be compact, portable across programming languages, and capable of carrying a cryptographic signature so the receiver can tell who issued it and whether it changed in transit.

The JSON Web Token (JWT) is that string format. JWT itself only defines how the data is packaged. The actual rules for encoding, signing, encrypting, and describing keys live in a related set of specifications called JOSE, which stands for JSON Object Signing and Encryption. JOSE is maintained by the Internet Engineering Task Force (IETF). The OpenID Foundation reuses JOSE for ID tokens, which is why a clear understanding of JWT and JOSE is a prerequisite for everything in this category.

This note explains the structure of a JWT, the standards that make up JOSE, and the exact meaning of each part of a token. It also shows how to inspect a token safely. A later note, [[27-ID-Token-Validation-Steps]], explains the full validation sequence. The central rule introduced here and repeated throughout the vault is that reading or decoding a token is not the same as validating it.

## Why JOSE Exists

Before JOSE, systems that needed to exchange signed statements had to choose between formats that were hard to use on the web. XML-based formats were verbose and awkward inside HTTP headers. Custom formats were difficult to implement correctly in more than one language. Developers often invented their own signing schemes, and those schemes frequently contained flaws such as accepting unsigned data or trusting a key name supplied by an attacker.

JOSE solves this problem with three design choices.

First, it uses JSON (JavaScript Object Notation, a lightweight text format for structured data) as the data model. JSON maps cleanly to objects in most programming languages, so a token can be turned into a native object with a single library call.

Second, it defines a compact serialization (a way of writing the data as a short string) that is safe to place in URLs, headers, and cookies. The compact form uses base64url encoding, which avoids characters that have special meaning in those contexts.

Third, it separates concerns into small standards. One standard defines signing. Another defines encryption. Another defines keys. Another defines the algorithms. This separation lets a developer choose signing without encryption, or encryption without signing, while still using the same key format and the same encoding rules.

> [!note]+ Terminology
>
> The word token in this note means a JWT. An access token in OAuth 2.0 may be a JWT or an opaque string. An ID token in OpenID Connect is normally a JWT. Do not assume that every token you encounter is a JWT.

## The JOSE Standards Family

The following table lists the core JOSE specifications and the job each one performs. These are stable IETF standards, and their numbers are worth learning because code libraries and security advisories refer to them directly.

| Specification | Name | What it defines |
|---|---|---|
| RFC 7519 | JSON Web Token (JWT) | The token format and the registered claim names |
| RFC 7515 | JSON Web Signature (JWS) | How a token is signed and how a signature is verified |
| RFC 7516 | JSON Web Encryption (JWE) | How a token is encrypted and decrypted |
| RFC 7517 | JSON Web Key (JWK) | The JSON representation of cryptographic keys |
| RFC 7518 | JSON Web Algorithms (JWA) | The algorithm identifiers used by JWS and JWE |
| RFC 7638 | JWK Thumbprint | A stable fingerprint of a key, useful for identity checks |
| RFC 7797 | Unencoded Payload Option | A variant that leaves the payload readable; rarely used in OIDC |

OpenID Connect adds its own layer on top. OpenID Connect Core 1.0 defines the ID token and the claims that it must carry. OpenID Connect Discovery 1.0 defines where the provider publishes its configuration and its public keys. Those two documents are the primary sources for ID token rules, while the RFCs above define the mechanics of the token itself.

A key point for beginners is that JOSE does not decide whether a token is trustworthy. JOSE supplies the tools for signing and verification. The application must decide which algorithms to allow, which keys to trust, and which claim values to require. That application decision is called validation, and it is covered in detail in [[27-ID-Token-Validation-Steps]].

## The JWT Compact Serialization

A JWT in compact serialization consists of three parts separated by dot characters. The general shape is shown below.

```text
<header>.<payload>.<signature>
```

Each part is a base64url-encoded string. The header and the payload are JSON objects before encoding. The signature is the raw output of a signing algorithm, also encoded with base64url.

A concrete example with synthetic data looks like this. The values are illustrative and are not a real token.

```text
eyJhbGciOiJSUzI1NiIsImtpZCI6InN5bnRoZXQtMjAyNi0wMSJ9
.
eyJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjgwODAvcmVhbG1zL3N5bnRoZXRpYyIsInN1YiI6ImFsaWNlLXRlc3QiLCJhdWQiOiJzeW50aGV0aWMtY2xpZW50IiwiZXhwIjoxNzY0MjI3MjAwLCJpYXQiOjE3NjQyMjM2MDB9
.
MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQC7...
```

Do not try to read meaning from the encoded strings. Their purpose is transport, not secrecy. When decoded, the header and payload of that example are the following JSON objects.

```json
{
  "alg": "RS256",
  "kid": "synthetic-2026-01"
}
```

```json
{
  "iss": "http://localhost:8080/realms/synthetic",
  "sub": "alice-test",
  "aud": "synthetic-client",
  "exp": 1764227200,
  "iat": 1764223600
}
```

The header says the token was signed with RS256 (RSA signature with SHA-256) and that the key has the identifier `synthetic-2026-01`. The payload says who issued the token, who it is about, who it is intended for, and when it expires. Nothing in the token proves that those statements are true. The signature is what makes them trustworthy, and even the signature is only useful after the receiver checks it against a key that was obtained from a trusted source.

### Why base64url Is Used

Base64url encoding converts binary data into ASCII text using the characters A to Z, a to z, 0 to 9, hyphen, and underscore. It omits the padding equals sign. This alphabet is safe inside a URL, a cookie value, and an HTTP header field. Standard base64 uses plus and slash characters, which can be rewritten or rejected by intermediaries such as proxies. Base64url avoids that problem.

> [!warning]+ Encoding is not encryption
>
> Base64url is a reversible encoding. Anyone who obtains a JWT can read the header and payload with a few lines of code. Never place a password, a private key, a recovery code, or real personal data inside a JWT. If confidentiality is required, use JWE encryption as described in [[22-JWS-and-JWE]], or keep the data on the server instead.

### The Three Parts in Detail

The header describes how the token was produced. At a minimum it contains the `alg` parameter. The payload carries the claims (statements about an entity, expressed as name and value pairs). The signature is computed over the exact bytes of the encoded header, a dot, and the encoded payload. Because the signature covers those bytes, changing even one character in the header or payload invalidates it.

This structure explains a common mistake. A developer may decode the payload, see an `exp` value in the future, and conclude that the token is valid. That conclusion is wrong. An attacker can craft any payload they like and compute a signature over it with a key the developer does not trust. The only way to establish trust is to verify the signature with a key from a trusted source, then check the claims against the expected values. Signing is covered in [[22-JWS-and-JWE]] and the full sequence is covered in [[27-ID-Token-Validation-Steps]].

## JOSE Header Parameters

The header is a JSON object whose members are called header parameters. The following table describes the parameters that appear most often in OpenID Connect and explains which ones deserve suspicion.

| Parameter | Meaning | Guidance |
|---|---|---|
| `alg` | The algorithm used to sign or encrypt the token | Never take this value from the token as a trust decision. Restrict it to an allow-list. |
| `kid` | A hint identifying which key signed the token | Use it to select a candidate key, then verify the signature. Never trust a key purely because its identifier matches. |
| `typ` | The media type of the token, often `JWT` | Informational. Do not rely on it to decide how to process the token. |
| `cty` | The content type of a nested token | Relevant to nested JWE and JWS combinations. |
| `jwk` | A key embedded in the header | Treating this as trusted is a known attack vector. Reject it. |
| `jku` | A URL where keys can be found | Fetching arbitrary URLs from a token enables server-side request forgery. Reject it. |
| `x5u` | A URL where an X.509 certificate can be found | Same risk as `jku`. Reject unless explicitly pinned. |
| `crit` | A list of extensions that must be understood | If your library reports an unhandled critical parameter, reject the token. |

The parameters `jwk`, `jku`, and `x5u` are legitimate parts of JOSE, but they are dangerous in the context of OpenID Connect. A relying party already knows where to find the provider keys from discovery. Letting a token supply its own key source would allow an attacker to point the application at a key they control. [[30-Key-Substitution]] explains this attack in detail.

## JWT Claims Sets

The payload of a JWT is called a claims set. A claim is a statement about an entity, represented as a JSON member. JOSE groups claims into three categories.

Registered claims are names defined by RFC 7519 for common purposes. Examples include `iss` (issuer), `sub` (subject), `aud` (audience), `exp` (expiration time), `nbf` (not before), `iat` (issued at), and `jti` (JWT identifier). These names have agreed meanings, which makes them interoperable between systems.

Public claims are names registered in the IANA JSON Web Token Claims registry. They avoid collisions because their meaning is centrally recorded. Private claims are names chosen by the parties to a particular exchange. A private claim such as `tenant_id` is useful inside one organisation but has no standard meaning elsewhere.

OpenID Connect defines its own set of claims for ID tokens. The required ones are `iss`, `sub`, `aud`, `exp`, and `iat`. The `nonce` claim is required when the authentication request included a nonce. The `auth_time` claim is required when the request asked for it or when the `max_age` parameter was used. These claims are explained in [[23-Issuer-Subject-Audience]], [[24-Expiration-and-Issued-At]], and [[25-Nonce-and-Auth-Time]].

> [!important]+ ID tokens are authentication statements
>
> An ID token proves that an authentication event happened at the provider. It is not an access token and must not be used to call APIs. Access tokens and their validation are covered in the OAuth 2.0 notes at `OAuth2/39-Access-Token-Validation.md`.

## A Structural Diagram

The diagram below shows how the three parts of a JWT relate to each other and to the operations that produce and consume them.

```mermaid
flowchart TD
  H["Header JSON with alg and kid"] --> HB["Base64url encode header"]
  P["Claims set JSON with iss sub aud exp"] --> PB["Base64url encode claims"]
  HB --> S["Concatenate with dot separators"]
  PB --> S
  S --> SIG["Sign encoded header and encoded payload"]
  K["Private signing key"] --> SIG
  SIG --> T["Compact JWT with three parts"]
  T --> V["Receiver verifies signature with public key"]
  V --> C["Receiver checks claims against expected values"]
```

The left side of the diagram is the production path. The issuer builds a header and a claims set, encodes both, signs the combined string, and appends the signature. The right side is the consumption path. The relying party verifies the signature with a public key obtained from a trusted source, then checks the claim values. Skipping either step means the token has not been validated.

## Inspecting a JWT Safely

During development you may need to see the header and payload of a token. The following examples do that and nothing more. They are debugging tools, not validation code.

### Python Inspection Example

Purpose: decode the header and payload of a JWT for debugging. Prerequisites: Python 3.9 or later. Dependencies: none for the decoding step; `PyJWT` is used later for validation. Installation: `python -m pip install PyJWT`. The token value is read from an environment variable so that no token is stored in the source file.

```python
import base64
import json
import os

token = os.environ["OIDC_DEBUG_TOKEN"]
parts = token.split(".")

def decode_part(text):
    padded = text + "=" * (-len(text) % 4)
    return json.loads(base64.urlsafe_b64decode(padded).decode("utf-8"))

header = decode_part(parts[0])
payload = decode_part(parts[1])
print(json.dumps({"header": header, "payload": payload}, indent=2))
```

The function `decode_part` restores the padding that base64url omits, decodes the bytes, and parses the JSON. The expected output format is a JSON object with a `header` member and a `payload` member, printed with indentation. A `ValueError` or a `json.JSONDecodeError` means the string is not a compact JWT or the segment is not JSON. A token with fewer than three parts will raise an index error. In production code, handle those cases and stop processing.

Security considerations: this example deliberately ignores the signature. It must never be used to make an authentication decision. Limitations: it does not verify the signing algorithm, the key, or any claim. Testing: run it with a synthetic token from your local provider and confirm that the printed values match the claims you expected.

> [!warning]+ Decoding is not validation
>
> Never accept a user as authenticated because a decoded `sub` claim looks correct. An attacker can produce a token with any payload. Validation means verifying the signature with a trusted key and checking issuer, audience, expiration, nonce, and any other required claims. That sequence appears in [[27-ID-Token-Validation-Steps]].

### Node.js Inspection Example

Purpose: read the protected header and payload of a JWT in a Node.js application. Prerequisites: Node.js 18 or later and npm. Dependencies: the maintained `jose` library. Installation: `npm install jose`. The token comes from an environment variable.

```javascript
import { decodeProtectedHeader, decodeJwt } from "jose";

const token = process.env.OIDC_DEBUG_TOKEN;
const header = decodeProtectedHeader(token);
const payload = decodeJwt(token);
console.log(JSON.stringify({ header, payload }, null, 2));
```

`decodeProtectedHeader` reads the first segment and `decodeJwt` reads the payload. Neither function verifies a signature. The expected output is an indented JSON object. A thrown error indicates a malformed token. Security considerations and limitations are the same as for the Python example. Testing: use a synthetic token from a local provider, never a production credential.

## Common Misconceptions

Several misunderstandings appear repeatedly in code reviews. The first is the belief that base64url encoding hides data. It does not. The second is the belief that the `alg` header can be trusted because it came from the issuer. In fact the header is part of the attacker-controlled input until the signature is verified. [[29-Signature-and-Algorithm-Confusion]] shows how an attacker exploits that assumption.

The third misconception is that a `kid` value identifies a key that can be trusted. A `kid` is a hint, not proof. The key must come from the provider's published key set, which is fetched from a fixed HTTPS address. The fourth misconception is that a valid signature alone is sufficient. A token signed by a different issuer, or intended for a different audience, can have a perfect signature and still be useless to your application. [[28-Issuer-and-Audience-Validation]] covers that check.

## The Three JWS Serializations

RFC 7515 defines three ways to write a signed token. Understanding the differences prevents confusion when reading library documentation.

The compact serialization is the three-part string described earlier. It carries exactly one signature and no extra metadata. OpenID Connect ID tokens use this form because they must fit in authorization responses and cookies. An access token that is a JWT also normally uses this form.

The general JSON serialization is a JSON object with a `payload` member and a `signatures` array. Each entry in the array contains a `protected` header, an optional `header` member for unprotected values, and a `signature` member. This form supports multiple signatures over the same payload, which is useful when two different parties must each sign a document.

The flattened JSON serialization is a single-signature version of the general form. It has one `protected` member, one `header` member, one `signature` member, and one `payload` member at the top level. It is more compact than the general form but still readable as JSON.

Most OpenID Connect code never encounters the JSON serializations because the specification requires the compact form for ID tokens. Confusing the forms leads to errors such as trying to split a JSON serialization on dots. A useful rule is that if the value starts with an opening brace, it is a JSON serialization; if it consists of three dot-separated segments, it is compact.

## JWK Fundamentals

Signatures are verified with keys, and JOSE defines a JSON representation for those keys called a JSON Web Key (JWK). A JWK is a JSON object whose members describe one key. The following table describes the common members.

| Member | Meaning |
|---|---|
| `kty` | The key type, such as `RSA`, `EC` for elliptic curve, or `oct` for a symmetric key |
| `use` | The intended use, usually `sig` for signing or `enc` for encryption |
| `key_ops` | The permitted operations, such as `verify` or `encrypt` |
| `alg` | The algorithm the key is intended for, such as `RS256` |
| `kid` | A key identifier chosen by the issuer |
| `n` and `e` | The modulus and exponent of an RSA public key |
| `crv`, `x`, and `y` | The curve and coordinates of an elliptic curve public key |
| `k` | The secret value of a symmetric key, which must never be published |

A JWK Set is a JSON object with a `keys` array that holds several JWKs. OpenID Connect providers publish their public signing keys as a JWK Set at the address named by `jwks_uri` in discovery. A relying party fetches this document over HTTPS, caches it, and uses it to verify signatures. [[08-JWKS-Endpoint]] explains that endpoint, and [[26-Key-Rotation]] explains how multiple keys allow an issuer to change keys without interrupting service.

The distinction between public and private members matters. A public RSA JWK contains `n` and `e`. A private RSA JWK additionally contains values such as `d`, `p`, and `q`. Only the public form may appear in a published JWK Set. If you ever see a private JWK in documentation, treat it as a synthetic example that must never be reused.

RFC 7638 defines a JWK thumbprint, which is a hash of the essential key parameters. A thumbprint gives a stable identifier for a key even when different issuers assign different `kid` values. That property is useful in key pinning and in some account-linking designs.

## A Worked Example with a Maintained Library

The purpose of this example is to show how a library performs signing and verification so that the structure of a JWT becomes concrete. Prerequisites are Python 3.9 or later. The dependency is `PyJWT`, installed with `python -m pip install PyJWT`. No cryptographic primitive is implemented by hand.

This example uses HS256 with a randomly generated secret only to demonstrate the mechanics. In a real OpenID Connect deployment the provider normally signs with an asymmetric algorithm such as RS256, and the relying party verifies with a public key from the provider's JWK Set. The example never hardcodes a secret; it reads one from an environment variable.

```python
import os
import time
import jwt

secret = os.environ["OIDC_LAB_SECRET"]
now = int(time.time())
claims = {
    "iss": "http://localhost:8080/realms/synthetic",
    "sub": "alice-test",
    "aud": "synthetic-client",
    "iat": now,
    "exp": now + 300,
}
token = jwt.encode(claims, secret, algorithm="HS256")
print(token)

verified = jwt.decode(
    token,
    secret,
    algorithms=["HS256"],
    issuer="http://localhost:8080/realms/synthetic",
    audience="synthetic-client",
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
print(verified["sub"])
```

The encode call builds the header, encodes the claims, and computes the signature. The decode call performs verification. The `algorithms` argument restricts the accepted algorithm, which is the defence against the confusion attack described in [[29-Signature-and-Algorithm-Confusion]]. The `issuer` and `audience` arguments cause the library to check those claims. The `require` option makes missing claims an error instead of a silent success.

Expected output format: the first line is a compact JWT with three dot-separated segments; the second line is the string `alice-test`. An expired token raises an `ExpiredSignatureError`. A wrong audience raises an `InvalidAudienceError`. A wrong issuer raises an `InvalidIssuerError`. A changed signature raises an `InvalidSignatureError`.

Security considerations: the secret must be generated with a cryptographically secure random source and stored in a secret manager or environment variable, never in source code. For a lab you can generate one with `python -c "import secrets; print(secrets.token_urlsafe(32))"` and export it as `OIDC_LAB_SECRET`. Limitations: the example does not perform discovery, does not fetch keys, and does not check a nonce. It teaches token mechanics only. Do not copy it as a production login flow; use the complete sequence in [[36-ID-Token-Validation-Code]]. Testing: generate a fresh secret, run the script twice, and confirm that a token signed with a different secret is rejected.

## Diagnostics: Common Structure Errors

The following table maps symptoms to likely causes. It helps a beginner distinguish a broken token from a broken validation step.

| Symptom | Likely cause |
|---|---|
| Token has two segments | A JWE compact serialization has five segments; a malformed JWS has fewer than three |
| `JSONDecodeError` while inspecting the header | The segment was not base64url encoded, or padding was not restored |
| Signature verification always fails | The wrong key was selected, or the payload was modified after signing |
| Library reports an unknown algorithm | The token uses an algorithm your allow-list does not include; reject it |
| Expiration error immediately after issuance | Clock difference between issuer and relying party; use a small leeway, not a large one |

A reliable debugging order is to check the number of segments, decode the header to see the `alg` and `kid`, confirm that the key with that identifier exists in the provider's JWK Set, and only then examine claim values. Throughout this process, remember that the goal is diagnosis, not acceptance. A token is accepted only after the complete validation sequence succeeds.

## Summary

JWT is a compact claims format. JOSE is the set of standards that makes it work. A JWT has three base64url-encoded parts, of which the first two are JSON and the third is a signature. JWS also defines JSON serializations, but OpenID Connect uses the compact form. Keys are published as JWK Sets at a fixed address. The header describes the algorithm and key. The payload carries claims. The signature binds the two together. Encoding provides no confidentiality, and decoding provides no trust. Real trust comes from signature verification with a pinned key source followed by validation of issuer, audience, time, and the context of the authentication request.

## References

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 7515: JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — IETF. Accessed 2026-11-27.
- [RFC 7516: JSON Web Encryption (JWE)](https://www.rfc-editor.org/rfc/rfc7516) — IETF. Accessed 2026-11-27.
- [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — IETF. Accessed 2026-11-27.
- [RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [IANA JSON Web Token Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml) — IANA. Accessed 2026-11-27.
