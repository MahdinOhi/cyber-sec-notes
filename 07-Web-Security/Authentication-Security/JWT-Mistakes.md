---
title: JWT Mistakes
aliases:
  - Common JWT Errors
  - JWT Pitfalls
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

# JWT Mistakes

> [!info]+ Key idea
>
> Most JWT failures are implementation mistakes rather than flaws in the format. Accepting the wrong algorithm, skipping claim checks, using weak secrets, and leaking tokens account for the common incidents.

## 1. Fundamentals

A JWT is a format, not a security control. Security comes from correct signing, key management, verification, and claim validation. When a developer treats the format as the control, mistakes follow. This note collects the recurring errors and shows the correction beside each one.

The mistakes appear at three stages. Issuance mistakes include weak secrets, long lifetimes, and sensitive claims. Verification mistakes include trusting the header, skipping expiry, and ignoring audience. Handling mistakes include logging tokens, placing them in URLs, and storing them where script can read them. [[JWT-Verification]] describes the correct process; this note focuses on what goes wrong.

Several mistakes are dangerous because they look correct. A token can be properly signed yet expired. A token can have valid claims yet be forged. A parser can decode a token yet never verify it. Each of these passes a casual test and fails under attack.

The consequences are usually impersonation. An attacker who exploits a verification mistake can act as another user. An attacker who obtains a leaked token has the same access. For an administrative identity, the impact is full application compromise.

A useful habit is to ask, for every JWT decision, "what does the verifier actually check?" If the answer is only "it decodes", the implementation is unsafe. If the answer lists signature, algorithm, expiry, issuer, audience, and application claims, the implementation is closer to correct.

The related vulnerability note in `07-Web-Security/Common-Vulnerabilities/` covers testing for these issues from an attacker's perspective. This note stays focused on design and implementation.

## 2. Architecture and Technical Internals

The following diagram shows where common mistakes occur in the token lifecycle.

```mermaid
flowchart TD
  A["Issue token"] --> B["Weak secret or long lifetime"]
  A --> C["Sensitive claim in payload"]
  D["Transmit token"] --> E["Token in URL or log"]
  F["Verify token"] --> G["Trust alg from header"]
  F --> H["Decode without verify"]
  F --> I["Skip claim checks"]
  B --> J["Impersonation"]
  C --> J
  E --> J
  G --> J
  H --> J
  I --> J
```

Each mistake leads to the same outcome. The controls therefore need to cover the whole lifecycle, not just one stage.

Accepting `alg` from the header is the classic verification error. An attacker changes the algorithm to `none` and removes the signature, or switches from an asymmetric algorithm to HS256 and signs with the public key. The verifier must use a fixed allowlist. [[JWT-Signing-Algorithms]] explains the attack in detail.

Decoding without verifying is another frequent error. Libraries often provide a `decode` function that parses without checking a signature and a `verify` function that checks. A developer who uses the wrong one trusts attacker-controlled data. The fix is to call the verifying function and handle its errors.

Skipping expiry, issuer, or audience checks leaves a correctly signed token usable in the wrong context. A token for another service may be accepted. An expired token may still work. Use the library options that check these claims rather than manual checks after verification.

Weak symmetric secrets allow offline guessing. An attacker with a token can try candidate secrets locally. Use at least 32 random bytes from a secure source. Store the secret in a manager, not in source.

Long lifetimes increase the value of theft. A token valid for weeks gives an attacker a long window. Use short access token lifetimes and refresh for renewal. [[Access-and-Refresh-Tokens]] covers the pattern.

Sensitive claims leak because the payload is readable. Do not place passwords, secrets, or personal data in a token. Use an opaque subject and load details from the server. [[Opaque-Tokens-and-Introspection]] covers that approach.

Custom parsing is a source of many errors. Splitting on dots, decoding base64url by hand, and comparing signature strings create edge cases. Use a maintained library and its verification function. [[JWT-Structure]] explains why the encoded bytes matter.

> [!important]+ Library rule
>
> Use a maintained JWT library for both signing and verification. Configure it explicitly. Do not implement parsing, encoding, or signature checks yourself.

## 3. Security Analysis

Each mistake has a root cause and a control. The table below is a compact reference.

| Mistake | Root cause | Control |
|---|---|---|
| Algorithm confusion | Trusting header `alg` | Fixed algorithm allowlist |
| Accepting `none` | No signature requirement | Reject unsigned tokens |
| Decode without verify | Wrong library function | Call verify and handle errors |
| No expiry check | Missing claim validation | Require and check `exp` |
| No audience check | Cross-service confusion | Require matching `aud` |
| Weak secret | Short or predictable key | 32 random bytes |
| Long lifetime | Convenience choice | Short access tokens |
| Sensitive claims | Misunderstanding encoding | Opaque subject |
| Token in URL | Convenience | Authorization header |
| Token in log | Default logging | Scrubbing and hashing |

Algorithm confusion deserves a concrete description. An attacker takes a valid RS256 token and changes the header to HS256. The verifier reads the header, selects the RSA public key as an HMAC secret, and verifies the forged HMAC. The attacker knows the public key, so they can create the signature. Fixing the algorithm per issuer prevents this. RFC 8725 records the attack.

Type confusion in claims is subtler. An `aud` claim may be a string or an array. A verifier that compares the whole value to a string rejects valid tokens. A verifier that accepts any value may accept a token for another service. Use the library's audience option and validate types.

Key identifier abuse occurs when the verifier uses `kid` to fetch a key from an attacker-chosen location. Treat `kid` as a selector into a local trusted map. Never use it as a URL or file path.

Detection includes logging claim metadata after verification. Alert on unexpected algorithms or key identifiers. Alert on a high rate of rejected tokens. A rejection spike often means probing.

Impact analysis is severe. A single verification mistake can allow full impersonation. Token leakage through logs or URLs can expose many users at once. These are high-priority review items.

Limitations matter. Fixing these mistakes does not fix authorization bugs or session flaws. JWT security is one component. Layer it with transport security, secure storage, and monitoring.

## 4. Practical Implementation

Each pair shows a vulnerable pattern and its secure alternative.

### Django

Vulnerable verification trusts the header:

```python
# VULNERABLE — do not use
import jwt
header = jwt.get_unverified_header(token)
claims = jwt.decode(token, key, algorithms=[header["alg"]])
```

The attacker controls `alg`. The secure version fixes it:

```python
# SECURE — local lab example
import jwt
claims = jwt.decode(
    token,
    SECRET,
    algorithms=["HS256"],
    issuer="lab-issuer",
    audience="lab-api"
)
```

The algorithm list is fixed and claims are checked. Dependencies are PyJWT. Expected output is a claims object or an error. A common error is omitting the audience option. Verify locally with a modified token.

Vulnerable token issuance uses a weak secret:

```python
# VULNERABLE — do not use
token = jwt.encode({"sub": "demo"}, "secret", algorithm="HS256")
```

The word `secret` is guessable. The secure version uses random bytes:

```python
# SECURE — local lab example
import secrets
SECRET = secrets.token_bytes(32)
token = jwt.encode({"sub": "demo", "exp": 1764000900}, SECRET, algorithm="HS256")
```

The secret has 256 bits of entropy and the token has an expiry. Dependencies are PyJWT. Expected output is a signed token. A common error is generating a new secret on every process start, which makes verification fail elsewhere. Verify locally with a fixed environment value.

### Express.js

Vulnerable decoding without verification:

```javascript
// VULNERABLE — do not use
const payload = JSON.parse(Buffer.from(token.split(".")[1], "base64url").toString());
req.user = payload;
```

Anyone can craft this payload. The secure version verifies:

```javascript
// SECURE — local lab example
const jwt = require("jsonwebtoken");
req.user = jwt.verify(token, process.env.TOKEN_SECRET, {
  algorithms: ["HS256"],
  issuer: "lab-issuer",
  audience: "lab-api"
});
```

`verify` checks the signature and claims. Dependencies are `jsonwebtoken`. Expected output is the claims object. A common error is using `decode` instead. Verify locally with an altered token.

Vulnerable token handling places the token in a URL:

```javascript
// VULNERABLE — do not use
res.redirect("/dashboard?token=" + token);
```

The token now appears in history and logs. The secure version uses a header or cookie:

```javascript
// SECURE — local lab example
res.cookie("lab.refresh", token, {
  httpOnly: true, secure: false, sameSite: "lax", path: "/token/refresh"
});
return res.redirect("/dashboard");
```

The token is hidden from script and out of the URL. Dependencies are Express. `secure` is false only for the local HTTP lab. A common error is omitting `httpOnly`. Verify locally with `curl -i`.

Vulnerable logging writes the raw token:

```javascript
// VULNERABLE — do not use
console.log("Authorization:", req.headers.authorization);
```

The secure version logs a hash:

```javascript
// SECURE — local lab example
const crypto = require("crypto");
const digest = crypto.createHash("sha256").update(token).digest("hex").slice(0, 16);
console.log("token_hash=" + digest);
```

The hash supports correlation without exposing the credential. Dependencies are built in. Verify locally by checking that the log contains no bearer value.

## 5. Advanced Topics

Nested token attacks involve multiple layers. An attacker may place an unsigned token inside an encrypted one. A verifier must validate every layer it trusts. [[ID-Tokens]] covers nested structures in OpenID Connect.

Key confusion across environments is a common operational mistake. A key from a test system may verify in production if the verifier accepts a broad set. Separate keys by environment and check the issuer value, which should also differ.

Claim pollution occurs when an application merges claims from several sources. A private claim from one issuer may override a registered claim from another. Keep claim sources separate and validate each explicitly.

Denial of service through token size is possible. A very large token consumes parsing time. Set a maximum length before parsing and rate-limit the endpoint.

Compliance frameworks may require specific claim checks. Map each requirement to a test in the rejection suite. [[JWT-Verification]] describes the suite. A requirement without a test is likely unimplemented.

Code review should include a JWT checklist. Ask whether the algorithm is fixed, the signature verified, claims checked, secrets strong, tokens kept out of URLs and logs, and lifetimes short. This catches most mistakes before deployment.

Research on JWT pitfalls is documented in RFC 8725. Read it when resolving a disputed point. It reflects the accumulated experience of the standards community and is more reliable than a tutorial.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify each secure alternative locally with a dummy token. Secrets shown are placeholders for a lab only.

## Design Decisions and Trade-offs

The first decision is which checks are mandatory. Require signature, algorithm, expiry, issuer, and audience at minimum. Add subject and application claims as needed. A check that is optional in one service should be documented as such.

The second decision is secret type. Use symmetric keys only when all verifiers are trusted. Prefer asymmetric keys when several services verify tokens. [[JWT-Signing-Algorithms]] compares them.

The third decision is lifetime. Short tokens reduce theft value and stale claims. They increase refresh traffic. Ten minutes is a common balance.

The fourth decision is claim content. Keep claims minimal and non-sensitive. Use an opaque subject and load details from the server. A large payload increases exposure and size.

The fifth decision is storage. Keep access tokens in memory and refresh tokens in protected storage. [[Token-Theft-and-Storage]] covers the options.

The final decision is library use. A maintained library removes a large class of mistakes. Configure it explicitly rather than relying on defaults that may change.

## Practical Rules

- Fix the algorithm allowlist in the verifier.
- Reject `none` and unsigned tokens.
- Use verify, never decode alone, for trust decisions.
- Check expiry, issuer, and audience.
- Use secrets with at least 32 random bytes.
- Keep access tokens short-lived.
- Do not place secrets in claims.
- Keep tokens out of URLs and logs.

A final rule is to keep a written checklist and run through it on every authentication change. Most JWT mistakes are omissions, and a checklist is the simplest defense against omissions.

## Extended Mistake Catalog

The following additional mistakes appear often enough to deserve separate discussion. Each is explained with its mechanism and its fix.

Trusting the `jku` or `jwk` header is a key-substitution mistake. Some libraries can fetch a key set from a URL named in the token. An attacker hosts their own key set and points the verifier at it. The verifier then trusts the attacker's key. The fix is to fetch keys only from a configured trusted endpoint and ignore token-supplied URLs. [[JWKS]] describes the correct distribution model.

Using a symmetric secret for every service is a design mistake. HS256 requires each verifier to hold the signing key. If any verifier is compromised, the attacker can mint tokens. Asymmetric keys let verifiers check without signing. Move to RS256 or ES256 when more than one service verifies tokens.

Ignoring the `sub` claim's current state is a stale-identity mistake. A token may identify a user who was disabled or deleted. If the verifier trusts the claim without a lookup, access continues. Load the account on sensitive actions and check its status. This adds latency but prevents a real class of incidents.

Treating a token as authorization is a scope mistake. A verified token proves identity, not permission. An endpoint that grants access based only on a valid token has skipped authorization. Check scopes, roles, or object ownership separately. The API security notes in Chapter 5 cover this in depth.

Allowing tokens in query strings is a transport mistake. A developer may add the token to a redirect so a client can pick it up. The URL is then stored in history and logs. Use a fragment or a POST body with a short-lived value instead, or set a cookie. Never put a long-lived credential in a URL.

Reusing a key across environments is an operational mistake. A token from a test system signed with the production key may be accepted in production. Separate keys by environment and include an environment-specific issuer value. A verifier should reject a token whose issuer does not match its own environment.

Skipping clock tolerance is a reliability mistake. Servers with slightly different clocks may reject a freshly issued token. Use a small tolerance and synchronized time. A large tolerance is a security mistake because it extends the effective lifetime. One minute is a common value.

Logging the whole token during debugging is an operational mistake that often survives into production. A debug flag may be left enabled in a deployment. Add a test that submits a dummy token and confirms the log does not contain it. Treat the test as a release gate.

Storing tokens in a frontend framework's global state without clearing them on logout is a lifecycle mistake. The user sees a logged-out interface, but the token remains in memory and can still be used by script. Clear all token references on logout and reload the page state.

Accepting a token from multiple locations is a parsing mistake. A server that reads the header, then the cookie, then a query parameter will eventually accept one from an unexpected place. Choose one location and reject the others. Ambiguity is an attacker's advantage.

Finally, copying code from a tutorial without reading the library documentation is a meta-mistake that produces many of the others. Tutorials often omit audience checks, use short secrets, or disable verification for convenience. Read the library's options and set them explicitly. A short review of the configuration catches most of these problems.

## Reviewing a JWT Implementation

A practical review starts with the issuance path. Find every place that creates a token. Confirm each uses a maintained library, a strong key, a short lifetime, and a minimal claim set. Check that the issuer and audience values are stable and specific. Look for secrets in source code and for claims that contain sensitive data.

Next, examine the verification path. Find the function that processes incoming tokens. Confirm it calls the verifying operation, fixes the algorithm list, and checks expiry, issuer, and audience. Confirm the key comes from trusted configuration. Look for any use of a token-supplied URL or key identifier as a direct input to key lookup.

Then, check handling. Search for the token variable in logging calls, redirect URLs, and client storage. Confirm that URLs never carry tokens. Confirm that logs show a hash rather than a value. Confirm that browser clients do not write long-lived tokens to local storage.

After that, review lifecycle. Check logout, password change, and account disable. Confirm that tokens stop working after these events, either through short lifetimes or a revocation mechanism. [[Token-Revocation-and-Rotation]] describes the options. A token that survives logout is a common finding.

Finally, inspect tests. A good suite includes valid tokens and a rejection case for each mistake in this note. If a check has no test, assume it is not enforced. Run the suite against the deployed configuration, not only a local mock.

Document the review with a short list of findings and their status. A review without a record is hard to repeat and easy to forget. Schedule the next review for a fixed date. JWT code is small, but the consequences of a mistake are large enough to justify periodic attention.

## Summary

JWT mistakes are usually implementation errors: trusting the header, skipping checks, weak secrets, long lifetimes, and poor handling. Each has a simple correction shown beside it. Use a maintained library, fix algorithms, validate claims, and scrub logs. The next note covers [[Opaque-Tokens-and-Introspection]].

## References

- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-26.
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
