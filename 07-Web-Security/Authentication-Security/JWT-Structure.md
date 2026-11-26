---
title: JWT Structure
aliases:
  - JSON Web Token Structure
  - JWT Header Payload Signature
tags:
  - web-security
  - authentication
  - tokens
  - jwt
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JWT Structure

> [!info]+ Key idea
>
> A JSON Web Token has three base64url-encoded parts separated by dots: a header, a payload, and a signature. The header describes the algorithm, the payload carries claims, and the signature protects integrity.

## 1. Fundamentals

A JSON Web Token (JWT) is a compact way to carry a set of claims between parties. The compact form is defined by RFC 7519 and is often called a JWS Compact Serialization. It consists of three parts joined by dots:

```text
<header>.<payload>.<signature>
```

Each part is base64url-encoded. The header is a JSON object that describes the token type and the signing algorithm. The payload is a JSON object containing claims. The signature is produced over the encoded header and payload with a key.

Base64url encoding converts binary data into text that is safe in URLs and headers. It differs from standard base64 by using `-` and `_` instead of `+` and `/`, and by omitting padding. A JWT can therefore be placed in an HTTP header without escaping.

The header and payload are encoded, not encrypted. Anyone who holds the token can decode and read them. This surprises many beginners. A JWT protects integrity, not confidentiality. Do not put secrets such as passwords or API keys in a payload. [[JWT-Claims]] covers which claims are appropriate.

The signature proves that the token was issued by a party holding the key and that its contents were not changed. If an attacker modifies a claim, the signature no longer matches. The verifier recomputes the signature and compares. [[JWT-Signing-Algorithms]] explains the algorithm choices, and [[JWT-Verification]] lists the checks.

Compact serialization is designed for transport in headers and cookies. A typical token is a few hundred bytes. The compact form cannot carry multiple signatures or additional objects. Other serializations exist for more complex cases, but web applications overwhelmingly use the compact form.

JWTs are used as access tokens, identifier tokens, and assertion objects. A signed JWT is called a JWS. An encrypted JWT is called a JWE. The term JWT covers both, but most web authentication tokens are signed JWS values.

A helpful analogy is a signed travel document. The header says which authority issued it and how the seal works. The payload lists the holder and permissions. The signature is the seal. Anyone can read the text, but only the authority can make a valid seal.

## 2. Architecture and Technical Internals

The three parts have specific contents. The following diagram shows how they are assembled.

```mermaid
flowchart TD
  H["JSON header with alg and typ"] --> HB["Base64url encode"]
  P["JSON payload with claims"] --> PB["Base64url encode"]
  HB --> S["Signing input header.payload"]
  PB --> S
  K["Key from issuer"] --> S
  S --> SG["Base64url signature"]
  HB --> O["Compact token"]
  PB --> O
  SG --> O
```

The header and payload are encoded separately. The signing input is the encoded header, a dot, and the encoded payload. A key produces the signature, which is also encoded. The three encoded strings are joined with dots.

A header for an HMAC-based token might look like this:

```json
{
  "alg": "HS256",
  "typ": "JWT",
  "kid": "lab-key-1"
}
```

`alg` names the signing algorithm. `typ` names the token type. `kid` is a key identifier that helps the verifier select the right key during rotation. An optional `cty` field describes content type for nested tokens. A verifier must treat all header fields as untrusted input until the signature is verified.

A payload holds claims, which are statements about the token. Claims appear as JSON key-value pairs. A minimal example:

```json
{
  "sub": "demo-user-1",
  "iss": "lab-issuer",
  "aud": "lab-api",
  "iat": 1764000000,
  "exp": 1764000900
}
```

`sub` identifies the subject. `iss` names the issuer. `aud` names the intended audience. `iat` and `exp` are timestamps. These are registered claims with defined meanings. Applications may add private claims, such as a role or a tenant identifier. [[JWT-Claims]] explains each in depth.

The signature is computed over the exact encoded strings, not over the decoded JSON. Whitespace or key order in the JSON changes the encoding and therefore the signature. Libraries handle this automatically. Application code should not reassemble the signing input by hand.

Decoding a token is trivial and unsafe as a security step. Splitting on dots and decoding base64url reveals the header and payload without any verification. An attacker can craft arbitrary values this way. Only a verified token should influence decisions. [[JWT-Mistakes]] covers this pitfall.

Token size grows with the number of claims. A token with many roles or a long nested object can approach cookie size limits. Keep claims minimal and load details from a database using the subject claim. A compact token is faster to transmit and easier to log safely as a hash.

Encryption is a separate specification, JSON Web Encryption (JWE). A JWE hides the payload but is more complex and less common in web authentication. If confidentiality is required, prefer a JWE or an opaque token rather than trying to hide data in a signed JWT.

> [!important]+ Decoding is not verifying
>
> Reading the payload of a JWT proves nothing. It is like reading the text on a forged document. Only signature verification and claim validation establish trust.

## 3. Security Analysis

Algorithm confusion is a classic flaw. The header tells the verifier which algorithm was used. If the verifier accepts whatever the attacker says, an attacker can choose `none` or switch from asymmetric to symmetric verification. The verifier must fix the allowed algorithms and select keys from trusted configuration. [[JWT-Signing-Algorithms]] explains the attack.

Payload exposure is inherent. A signed JWT reveals its claims to anyone who holds it. Do not include secrets or sensitive personal data. Use opaque tokens when claims must stay hidden, and introspect them at the server. [[Opaque-Tokens-and-Introspection]] covers that design.

Signature stripping is an attack where the attacker removes the signature and sends a two-part token. A verifier that accepts this effectively trusts unsigned data. Libraries that follow the specification reject it, but custom parsers may not. Never write a custom JWT parser.

Claim validation is separate from signature verification. A token can be correctly signed but expired, issued by the wrong party, or intended for a different audience. Every required claim must be checked. [[JWT-Verification]] lists the full process.

Key identifier handling can be abused. If the verifier accepts a `kid` that points to an attacker-supplied key or a file path, the attacker may control verification. Treat `kid` as a selector into a trusted local map, not as a value used to fetch arbitrary data.

Size limits prevent resource abuse. A token with a huge payload consumes parsing time and memory. Set a maximum header or token length before decoding. Reject larger values. Rate-limit endpoints that accept tokens.

The table below summarizes the parts and their risks.

| Part | Contains | Risk | Control |
|---|---|---|---|
| Header | Algorithm and key id | Algorithm confusion | Fix allowed algorithms |
| Payload | Claims | Exposure and forgery | Verify and validate claims |
| Signature | Integrity value | Stripping or mismatch | Use a trusted library |

Detection includes logging claim metadata such as issuer and subject after verification. Alert on tokens with unexpected algorithms or key identifiers, since those suggest probing. Never log the raw token.

Impact analysis is clear. A forged or unverified token can grant any identity the attacker chooses. A token with sensitive claims leaks those claims to anyone who obtains it. Both flaws are common in hand-rolled implementations.

Limitations matter. JWT structure alone provides no security. It is a format. Security comes from correct signing, key management, verification, and claim validation. Treat the format as a transport container.

## 4. Practical Implementation

Examples use local dummy values and trusted libraries.

### Django

PyJWT creates and parses tokens.

```python
# jwt_demo.py — local lab example
import jwt
import time

SECRET = "local-lab-secret-only"
now = int(time.time())
token = jwt.encode(
    {"sub": "demo-user-1", "iss": "lab-issuer", "aud": "lab-api",
     "iat": now, "exp": now + 600},
    SECRET,
    algorithm="HS256",
    headers={"kid": "lab-key-1"}
)
print(token.count("."))
```

This creates a signed token with standard claims and a key identifier. Dependencies are installed with `pip install pyjwt`. Expected output is the number 2, because there are two dots. A common error is placing the secret in a committed file. Verify locally by printing the three segments' lengths, not their content.

Decoding without verification shows the structure:

```python
# local lab example
parts = token.split(".")
print(len(parts[0]), len(parts[1]), len(parts[2]))
```

This confirms three parts. Dependencies are none. Expected output is three positive integers. A common error is treating this decoded data as trusted. Verify locally alongside the verified decode below.

Verification uses the library:

```python
# local lab example
claims = jwt.decode(
    token,
    SECRET,
    algorithms=["HS256"],
    issuer="lab-issuer",
    audience="lab-api"
)
print(claims["sub"])
```

`decode` verifies the signature and the named claims. Dependencies are PyJWT. Expected output is the subject string. A common error is omitting the algorithm list. Verify locally with a modified token and confirm an error is raised.

### Express.js

The `jsonwebtoken` package provides the same operations.

```javascript
// jwt-demo.js — local lab example
const jwt = require("jsonwebtoken");

const SECRET = process.env.TOKEN_SECRET;
const token = jwt.sign(
  { sub: "demo-user-1", iss: "lab-issuer", aud: "lab-api" },
  SECRET,
  { algorithm: "HS256", expiresIn: "10m", keyid: "lab-key-1" }
);
console.log(token.split(".").length);
```

This creates a signed token with a key identifier. Dependencies are installed with `npm install jsonwebtoken`. Expected output is 3. A common error is using a weak secret. Verify locally with a dummy secret.

Verification fixes the algorithm and checks claims:

```javascript
// verify.js — local lab example
const claims = jwt.verify(token, SECRET, {
  algorithms: ["HS256"],
  issuer: "lab-issuer",
  audience: "lab-api"
});
```

`verify` checks the signature, expiry, issuer, and audience. Dependencies are `jsonwebtoken`. Expected output is the claims object. A common error is accepting any algorithm from the header. Verify locally by altering a character in the token and confirming an error.

The vulnerable pattern decodes without verification:

```javascript
// VULNERABLE — do not use
const payload = JSON.parse(Buffer.from(token.split(".")[1], "base64url").toString());
```

Anyone can craft such a payload. The secure verification above replaces it.

## 5. Advanced Topics

Nested tokens combine signing and encryption. A JWS can be embedded inside a JWE to provide both integrity and confidentiality. This is used in some OpenID Connect flows. It adds complexity and is unnecessary for most web sessions.

Key identifiers support rotation. During a transition, the verifier accepts two keys and selects by `kid`. A new token uses the new key. Old tokens remain valid until expiry. Once no old tokens exist, retire the old key. [[JWT-Signing-Algorithms]] covers the details.

Canonicalization matters. Because the signature covers the encoded strings, the exact bytes matter. Libraries handle encoding consistently. A custom implementation that re-serializes JSON before verification will break signatures or create bypasses. Never normalize JSON before verifying.

Token size and privacy can conflict. Adding many claims improves self-containment but exposes data and increases size. A good pattern keeps identity and authorization hints in the token and loads full details from a database. Use the subject claim as the lookup key.

Debugging tokens needs care. A developer may paste a production token into an online decoder, which sends it to a third party. Use local tools only. Treat a token as a credential even though its payload is readable.

Compliance frameworks may require that claims be auditable. Document the claim set and the meaning of each claim. Avoid private claims with unclear semantics. [[JWT-Claims]] lists the registered claims.

Research on JWT structure is mature. RFC 7519 and the related JOSE specifications are stable. RFC 8725 records best practices and warns about common mistakes. Prefer these sources over blog posts when resolving a question.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify token structure locally with a script. Secrets shown are placeholders for a lab only.

## Design Decisions and Trade-offs

The first decision is token type. A signed JWT is readable but tamper-evident. An encrypted token hides its payload but is harder to verify at multiple services. An opaque token hides everything and needs introspection. Choose based on confidentiality needs and service architecture.

The second decision is claim set. Include only what verifiers need. A subject, issuer, audience, and timestamps cover most cases. Add a key identifier for rotation. Avoid roles that become stale; load authorization data from the authoritative source when decisions matter.

The third decision is size. A large token consumes bandwidth and may exceed cookie limits. Keep it small. If a browser client needs the token in a cookie, check the limit. A few hundred bytes is safe.

The fourth decision is key management. A symmetric secret is simple but every verifier can also sign. Asymmetric keys let verifiers check without holding a signing key, which is safer in distributed systems. [[JWT-Signing-Algorithms]] compares them.

The fifth decision is error behavior. A failed verification should produce a generic 401. Do not tell the client whether the signature or a claim failed. Log the reason internally for responders.

The final decision is logging. Log claim metadata, not the token. Use a hash if correlation is needed. A log full of raw tokens is a credential store.

## Practical Rules

- Treat the header and payload as untrusted until verified.
- Never place secrets in a token payload.
- Use a maintained library to create and verify tokens.
- Fix the allowed algorithms in the verifier.
- Use a key identifier to support rotation.
- Keep the token small and the claim set minimal.
- Decode locally only; never paste tokens into online tools.
- Log hashed tokens and claim metadata, never raw values.

A final rule is to add a test that alters one character in each of the three parts and confirms verification fails. This proves that the signature covers the whole token and that the parser is strict. It is a quick check with high value.

## Working with the Parts Safely

The header is the first thing a verifier reads, and it is untrusted until the signature is checked. A safe verifier uses the header only to select an algorithm from a fixed list and a key from a trusted map. It never uses a header value to fetch a key from a URL chosen by the token. A `jku` header that points to an attacker-controlled key set is a known attack pattern. Ignore such fields unless a strict, documented policy requires them.

The payload should be treated as a set of assertions that require validation. A token with a valid signature is only as trustworthy as the issuer's process for creating it. If an issuer allows a user to choose an arbitrary `sub` claim, the token is meaningless. The issuer must derive claims from authenticated state.

Nested objects inside claims need the same care. A `scope` claim may be a string or a list. A verifier that accepts either form may be tricked by a type confusion. Validate the type of every claim you use. Reject unexpected types rather than coercing them.

Base64url decoding has edge cases. A token may contain padding characters or non-canonical encodings that decode to the same bytes. A strict library rejects these; a loose decoder may accept two different strings as the same token. Use the library's parser instead of splitting and decoding manually.

Token comparison should be avoided where possible. If a system must compare tokens, use a constant-time routine. A normal string comparison leaks prefix length through timing. In most designs the verifier checks a signature rather than comparing tokens, so this issue does not arise.

Re-encoding a token is a common mistake. A developer may decode the payload, modify a value, and re-encode it while keeping the original signature. The result fails verification, which is correct. If it succeeds, the verifier is broken. A test that performs this mutation and expects failure is useful.

Token size can be measured locally. Create a token with the intended claim set and print its length. Confirm it fits within the cookie or header limits of the deployment. A token near a limit is fragile: adding one claim later may break clients. Leave headroom.

Finally, remember that a JWT is data, not a process. It does not perform actions. The verifier decides what the claims mean. A clear separation between the format and the authorization logic makes reviews easier and reduces the chance that a claim is trusted without checking. Document which claims the application relies on and which verifier validates each one. A claim with no owner is a claim that nobody checks. Review this list whenever a new service starts accepting the tokens, because a new verifier may have different needs. A claim that was optional for one service may be mandatory for another. Keep the issuer and audience values stable and meaningful, because verifiers use them to decide whether a token is intended for them. A generic audience value that matches every service weakens that boundary and lets a token from one context be used in another. Choose values that name a specific service or group of services, and document the mapping in the token design record so new verifiers use the same values as the issuer.

## Summary

A JWT has an encoded header, an encoded payload, and a signature. The header describes the algorithm, the payload carries claims, and the signature provides integrity. Encoding is not encryption, and decoding is not verification. The next note covers [[JWT-Signing-Algorithms]].

## References

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-26.
- [RFC 7515: JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — IETF, 2015. Accessed 2026-11-26.
- [RFC 7516: JSON Web Encryption (JWE)](https://www.rfc-editor.org/rfc/rfc7516) — IETF, 2015. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
