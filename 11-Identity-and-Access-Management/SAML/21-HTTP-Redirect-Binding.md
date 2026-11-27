---
title: HTTP Redirect Binding
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - bindings
  - http-redirect
  - signatures
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Bindings
  - OASIS SAML 2.0 Security and Privacy Considerations
---

# HTTP Redirect Binding

> [!info]+ Key idea
>
> The HTTP Redirect binding carries a compressed, base64-encoded SAML message in a URL query string. Its signature covers the encoded query values, not the decoded XML, which makes verification easy to get wrong.

The HTTP Redirect binding is common for short messages such as `AuthnRequest` and `LogoutRequest`. It uses a normal browser redirect, so it works with almost every browser. This note explains the encoding pipeline, the signature rule, and the limits. See [[06-Binding-Protocol-Profile]] for the role of bindings.

## 1. When to use it

Use the HTTP Redirect binding when the message is small and the sender wants a simple redirect. Typical uses include the following.

- An SP sending an `AuthnRequest` to an IdP.
- Either party sending a `LogoutRequest` or `LogoutResponse`.
- A discovery service returning a selected IdP.

Do not use it for large responses with assertions. URLs have practical length limits, and some browsers or intermediaries truncate long URLs. Use HTTP POST for those messages. See [[22-HTTP-POST-Binding]].

## 2. Encoding pipeline

The sender processes the message in this order.

1. Serialize the SAML XML.
2. Compress it with the DEFLATE algorithm using raw deflate, not zlib or gzip wrapping.
3. Base64-encode the compressed bytes.
4. URL-encode the base64 string.
5. Place it in a query parameter named `SAMLRequest` or `SAMLResponse`.

The receiver reverses the steps. It URL-decodes, base64-decodes, decompresses, and parses the XML.

> [!note]+ Raw DEFLATE
>
> SAMLRedirect uses raw DEFLATE. Python's `zlib.compress` adds a header and checksum. Use `zlib.compressobj` with `wbits=-15` to produce raw deflate data. An incorrect wrapper is a common cause of parsing failures.

## 3. RelayState

`RelayState` is an optional query parameter. The sender places a value in it, and the receiver returns the same value with the response. Its length must not exceed 80 bytes.

The SP uses `RelayState` to remember where the user was going. The value must be treated as opaque on return. Validate it before using it as a redirect target. An open redirect can result if an attacker supplies an arbitrary URL. See [[08-Assertion-Consumer-Service]].

## 4. Signing the redirect

The HTTP Redirect binding defines a signature that is different from XML Signature. The signer builds a string from the URL-encoded parameter values.

The string has this form.

```text
SAMLRequest=<encoded value>&RelayState=<encoded value>&SigAlg=<encoded value>
```

Rules for building it follow.

1. Use the encoded values exactly as they appear in the query string.
2. Keep the order `SAMLRequest`, then `RelayState`, then `SigAlg`.
3. Omit `RelayState` from the string if it is absent.
4. URL-encode the algorithm URI in `SigAlg`.
5. Sign the resulting octets with the private key using the algorithm named by `SigAlg`.
6. Base64-encode the signature and place it in the `Signature` parameter.

The receiver rebuilds the same string from the values it received, verifies the signature with the public key from metadata, and only then decodes the message.

> [!warning]+ Sign the encoded string, not the XML
>
> Verifying an XML Signature inside a redirect message does not validate the binding-level signature. Conversely, verifying the query-string signature does not validate a signed assertion inside the XML. Both mechanisms may be present, and each protects something different.

## 5. Example URL

The following URL is illustrative and uses synthetic data.

```text
https://idp.example.test/sso?SAMLRequest=fZJNb8MwDIb%2FSuXzQdK2...&RelayState=return-dashboard&SigAlg=http%3A%2F%2Fwww.w3.org%2F2001%2F04%2Fxmldsig-more%23rsa-sha256&Signature=S0lHTkFUVVJFX0JMT0I%3D
```

The ellipsis in `SAMLRequest` shows that the value is truncated for readability. The `Signature` value is a placeholder. Do not treat this example as a real signed request.

## 6. Encoding in Python

The following snippet builds the encoded query value with raw DEFLATE. It is illustrative and `NOT_TESTED`.

```python
import base64
import urllib.parse
import zlib

xml = "<samlp:AuthnRequest ID='_r-1' Version='2.0' IssueInstant='2026-11-27T19:00:00Z'/>"

compressor = zlib.compressobj(level=9, wbits=-15)
raw_deflate = compressor.compress(xml.encode("utf-8")) + compressor.flush()
encoded = base64.b64encode(raw_deflate).decode("ascii")

query = urllib.parse.urlencode({
    "SAMLRequest": encoded,
    "RelayState": "return-dashboard",
    "SigAlg": "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
})
print("https://idp.example.test/sso?" + query)
```

Purpose: to show the exact DEFLATE, base64, and URL encoding steps.

Prerequisites: Python 3.9 or later.

Installation: none.

Execution: `python redirect_encode.py`.

Expected output format: one URL with three query parameters.

Error handling: a malformed XML string is not detected here. Add schema validation in production.

Security considerations: the snippet does not create a signature. A real deployment must add `Signature` and verify it at the receiver. Never put sensitive data in `RelayState`.

Limitations: the example XML is minimal and is not a complete `AuthnRequest`.

Testing: `NOT_TESTED`.

## 7. Verification steps at the receiver

The IdP follows these steps when a redirect request arrives.

1. Parse the query string and extract `SAMLRequest`, `RelayState`, `SigAlg`, and `Signature`.
2. If a signature is expected, rebuild the signed string in the required order.
3. Verify the signature with the SP's public key from metadata.
4. Confirm that `SigAlg` names an accepted algorithm.
5. URL-decode and base64-decode `SAMLRequest`.
6. Decompress with raw DEFLATE and parse the XML.
7. Continue with request-level validation such as issuer and destination.

If any step fails, stop. Do not decode and process a message whose binding signature failed.

## 8. Size limits and reliability

A URL is typically limited to about 2 KB in older browsers and proxies, though many modern systems allow more. A base64-encoded, compressed assertion can exceed that quickly.

Practical guidance follows.

- Use Redirect for requests, not full responses with assertions.
- Keep `RelayState` short and opaque.
- Avoid adding custom query parameters; they may not be covered by the signature.
- Test the longest realistic message against every browser and proxy in use.

## 9. Security considerations

| Risk | Mitigation |
|---|---|
| Tampering with the query string | Verify the binding signature with metadata key |
| Algorithm substitution | Allowlist SigAlg values |
| Replay of a request | Track request identifiers |
| Open redirect via RelayState | Validate the returned value |
| Log leakage of identifiers | Avoid logging full URLs |
| Decompression abuse | Limit decoded size |

## 10. Common mistakes

1. Using zlib-wrapped DEFLATE instead of raw DEFLATE.
2. Signing the decoded XML instead of the encoded string.
3. Changing parameter order when verifying.
4. Including `Signature` in the signed string.
5. Omitting `RelayState` from the signed string when it is present.
6. Using this binding for a large encrypted assertion.

## 11. Relationship to other notes

[[22-HTTP-POST-Binding]] contrasts the encoding. [[19-XML-Signature]] explains the other signature style. [[25-Web-Browser-SSO-Profile]] shows this binding in a full flow. [[06-Binding-Protocol-Profile]] places it in the architecture.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `SAMLRequest` | Encoded request query parameter |
| `SAMLResponse` | Encoded response query parameter |
| `RelayState` | Opaque state parameter |
| `SigAlg` | Signature algorithm parameter |
| `Signature` | Binding-level signature |
| `Raw DEFLATE` | Compression without wrapper |
| `Base64` | Binary to text encoding |
| `URL encoding` | Percent encoding |
| `Size limit` | URL length constraint |
| `Query string` | Signed value source |

| Common mistake | Correct approach |
|---|---|
| Using zlib-wrapped DEFLATE | Use raw deflate |
| Signing decoded XML | Sign encoded values in order |
| Changing parameter order | Keep the specified order |
| Including Signature in the signed string | Exclude it |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does the Redirect binding carry?

   Answer: A compressed, base64-encoded message in the URL.

2. Which messages commonly use it?

   Answer: Requests and logout messages.

3. What encoding order is used?

   Answer: Serialize, deflate, base64, URL encode.

4. How is the string to sign built?

   Answer: SAMLRequest, RelayState, then SigAlg, using encoded values.

5. Why not use it for assertions?

   Answer: URL length limits.

6. Is RelayState signed?

   Answer: Yes, when present and a signature is used.

7. What is raw DEFLATE?

   Answer: DEFLATE without zlib header or checksum.

8. Does the binding signature replace XML Signature?

   Answer: No.

9. What risk does RelayState create?

   Answer: Open redirect if used unvalidated.

10. Why allowlist SigAlg?

   Answer: To prevent algorithm substitution.

11. What does a receiver do before decoding?

   Answer: Verify the binding signature.

12. Why avoid custom query parameters?

   Answer: They may not be covered by the signature.

## Deep review of the HTTP Redirect binding

The HTTP Redirect binding carries a SAML message in a URL. It is simple and works everywhere, but its encoding and signature rules are unusual.

The sender serializes the XML, compresses it with raw DEFLATE, base64-encodes the result, URL-encodes it, and puts it in `SAMLRequest` or `SAMLResponse`. The receiver reverses those steps. Raw DEFLATE means no zlib header and no checksum. Using `zlib.compress` directly produces the wrong bytes.

The binding defines its own signature. The signer builds a string from the encoded query values in a fixed order: the message parameter, then `RelayState` if present, then `SigAlg`. The signature is computed over that string and placed in the `Signature` parameter. `Signature` itself is not included in the signed string.

This signature protects the URL parameters. It is not an XML Signature. An XML Signature inside the message protects the XML. Both may be needed. Confusing them is a common source of vulnerabilities.

`RelayState` carries opaque application state and is limited to 80 bytes. On return it must be validated. Using it directly as a redirect target creates an open redirect.

URL length is the main limitation. This binding suits requests and logout messages, not responses with assertions. For those, use HTTP POST.

The receiver verifies the binding signature before decoding. It also allowlists the signature algorithm named in `SigAlg`. Custom query parameters should be avoided because they may not be covered by the signature.

Study questions:

1. Where does the message travel? Answer: in the URL query string.
2. What encoding order is used? Answer: deflate, base64, URL encode.
3. What is raw DEFLATE? Answer: deflate without a wrapper.
4. How is the string to sign ordered? Answer: message, RelayState, SigAlg.
5. Is Signature included in the signed string? Answer: no.
6. Is RelayState signed? Answer: yes, when present.
7. Does the binding signature replace XML Signature? Answer: no.
8. What is the size limit? Answer: practical URL length.
9. Why validate RelayState? Answer: to avoid open redirects.
10. Why allowlist SigAlg? Answer: to prevent algorithm substitution.


## Advanced design considerations

The HTTP Redirect binding is defined precisely because small errors break interoperability. The encoding pipeline has four steps, and each must be applied in order. Serialize the XML, compress with raw DEFLATE, base64-encode, then URL-encode. A developer who uses a generic compression helper often gets a zlib header, which the receiver cannot decompress as raw DEFLATE.

The signature rule is even more subtle. The string to sign is built from the encoded parameter values in a fixed order: the message parameter, then `RelayState` if present, then `SigAlg`. The `Signature` parameter itself is excluded. If a developer rebuilds the string from decoded values, the signature fails. If they add parameters, the signature may not cover them.

This signature is distinct from an XML Signature. It protects the URL as transmitted. An XML Signature inside the message protects the XML. A deployment may use one or both. The request commonly uses the binding-level signature. The response delivered by POST uses an XML Signature.

`RelayState` has a limit of 80 bytes. It should be an opaque token that maps to stored state. If a deployment places a destination URL in it, the SP must validate the returned URL against an allowlist. Otherwise an attacker can modify it and turn the login endpoint into an open redirect.

URL length is the main constraint. A base64-encoded request with many attributes and a requested context can approach the limit. Test the longest realistic request against every proxy and browser in use. Some intermediaries truncate long URLs silently, which produces confusing parse errors.

Security also depends on logging discipline. Full URLs contain the encoded request and `RelayState`. Logging them may expose identifiers. Log a hash or a short identifier instead.

## Further case study: the reordered signature

An SP signs a redirect request. Its code builds the signed string in the order `SigAlg`, `SAMLRequest`, `RelayState` because that is how the parameters appear in a debug dump. The IdP rebuilds the string in the specification order and rejects the signature.

The developer verifies the signature manually with a tool that uses the SP's order and confirms it is valid. Both parties are computing signatures correctly; they simply disagree about the string. The fix is to follow the specified order exactly and never rely on the order returned by a dictionary or parser.

A second case omits `RelayState` from the signed string when it is present. The signature verifies only when `RelayState` is absent. Users who arrive from a deep link fail to log in. A third case URL-decodes the parameters before signing, producing a different byte string.

These cases show why redirect signing is a frequent source of integration bugs. The specification is precise, and implementations must be too.

## Further operational checklist

1. Use raw DEFLATE, not zlib-wrapped data.
2. Base64-encode after compression.
3. URL-encode after base64.
4. Build the signed string in the specified order.
5. Exclude `Signature` from the signed string.
6. Include `RelayState` when present.
7. Allowlist `SigAlg`.
8. Verify the binding signature before decoding.
9. Keep `RelayState` short and opaque.
10. Avoid custom query parameters.

## Further worked example

The following Python snippet builds the signed string correctly. It does not perform cryptography and is `NOT_TESTED`.

```python
import urllib.parse

def signed_string(params):
    parts = ["SAMLRequest=" + params["SAMLRequest"]]
    if "RelayState" in params:
        parts.append("RelayState=" + params["RelayState"])
    parts.append("SigAlg=" + params["SigAlg"])
    return "&".join(parts)
```

Purpose: to show the exact order of encoded values. Prerequisites: Python 3.9. Installation: none. Execution: pass a dictionary of already-encoded values. Expected output: the canonical string. Error handling: a missing key raises `KeyError`. Security considerations: the values must already be encoded; do not decode them. Limitations: no signature is created. Testing: `NOT_TESTED`.

## Further integration notes

The Redirect binding is used in [[25-Web-Browser-SSO-Profile]] for requests and in [[26-Single-Logout-Profile]] for logout. Compare it with [[22-HTTP-POST-Binding]]. The general layering is in [[06-Binding-Protocol-Profile]] and signature concepts in [[19-XML-Signature]].

## Further study questions

1. What encoding order is used? Answer: deflate, base64, URL encode.
2. What is raw DEFLATE? Answer: deflate without a wrapper.
3. What is the signed string order? Answer: message, RelayState, SigAlg.
4. Is Signature in the signed string? Answer: No.
5. Is RelayState signed? Answer: Yes, when present.
6. What is RelayState limited to? Answer: 80 bytes.
7. Does binding signing replace XML Signature? Answer: No.
8. Why avoid custom parameters? Answer: They may not be covered.
9. What is the size constraint? Answer: URL length.
10. Why verify before decoding? Answer: To reject tampered URLs.
11. Why hash URLs in logs? Answer: To avoid exposing identifiers.
12. Can the receiver use dictionary order? Answer: No; use the specified order.

## Final review: HTTP Redirect binding

This final section consolidates the operational view of HTTP Redirect binding. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. Where does the message travel? Answer: URL query string.
2. Encoding order? Answer: Deflate, base64, URL encode.
3. Signed string order? Answer: Message, RelayState, SigAlg.
4. Is Signature in the signed string? Answer: No.
5. Is RelayState signed? Answer: Yes when present.
6. RelayState limit? Answer: 80 bytes.
7. Does binding signing replace XML Signature? Answer: No.
8. Avoid custom parameters? Answer: Yes; may not be covered.
9. Main constraint? Answer: URL length.
10. Verify before decoding? Answer: Yes.
11. Why hash URLs in logs? Answer: To avoid exposing identifiers.
12. Use dictionary order? Answer: No; use specified order.

## Redirect binding trade-offs

The Redirect binding is convenient because it needs no form and no JavaScript. Its cost is a strict encoding pipeline and a URL length limit. Use it for short messages. Do not use it for a response with a full assertion.

The binding-level signature protects the URL parameters. It is not the same as an XML Signature. A developer must know which one is required at each step of the profile.

Parameter order is part of the signature. Building the string from a dictionary can silently change the order. Follow the specified order exactly, and exclude the Signature parameter itself.

RelayState is a small opaque value. It should map to stored state. Using it as a URL creates an open redirect. Keeping it short avoids the size limit.

### Additional review questions

1. Where does the message travel? Answer: In the URL.
2. What is raw DEFLATE? Answer: DEFLATE without wrapper.
3. Why raw? Answer: Because the binding defines it.
4. What encoding follows compression? Answer: Base64.
5. What encoding follows base64? Answer: URL encoding.
6. What are the signed parameters? Answer: Message, RelayState, SigAlg.
7. Is Signature signed? Answer: No.
8. Is RelayState signed when present? Answer: Yes.
9. What does SigAlg carry? Answer: The algorithm URI.
10. Why allowlist SigAlg? Answer: Downgrade prevention.
11. What is the size limit? Answer: URL length.
12. Why keep RelayState short? Answer: 80-byte limit.
13. Why verify before decoding? Answer: Reject tampered URLs.
14. Does binding signing replace XML Signature? Answer: No.
15. Why avoid custom parameters? Answer: They may be unsigned.
16. Why hash URLs in logs? Answer: Privacy.
17. Which messages commonly use this binding? Answer: Requests and logout.
18. Can both bindings appear in one login? Answer: Yes.
19. What causes decompression failures? Answer: Wrong DEFLATE wrapper.
20. What causes signature failures? Answer: Wrong parameter order or decoded values.

## Key takeaways

1. The Redirect binding carries a compressed, base64-encoded message in a URL query parameter.
2. Encode in order: serialize, raw DEFLATE, base64, URL encode.
3. Raw DEFLATE has no zlib header or checksum. A generic compression helper produces the wrong bytes.
4. The binding-level signature covers encoded values in the order message, RelayState, SigAlg.
5. The Signature parameter itself is excluded from the signed string.
6. RelayState is limited to 80 bytes and should be an opaque token mapped to stored state.
7. A binding-level signature protects the URL. It is not the same as an XML Signature inside the message.
8. Allowlist SigAlg to prevent algorithm substitution.
9. Verify the binding signature before decoding the message.
10. URL length is the main constraint. Use this binding for requests, not full assertions.
11. Custom query parameters may not be covered by the signature.
12. Hash or truncate URLs in logs to avoid exposing identifiers.

## Final deployment checklist

- Confirm that the sender uses raw DEFLATE, not a wrapped compression stream.
- Confirm that base64 encoding follows compression and URL encoding follows base64.
- Confirm that the signed string uses encoded values in the specified order.
- Confirm that Signature is excluded from the signed string.
- Confirm that RelayState is included in the signed string when present.
- Confirm that the receiver verify the binding signature before decoding.
- Confirm that the signature algorithm is allowlisted.
- Confirm that RelayState is an opaque token or a validated value.
- Confirm that the message fits within the URL length limit in use.
- Confirm that custom query parameters are avoided.
- Confirm that full URLs are not written to logs.
- Confirm that the message is decoded with raw DEFLATE on the receiving side.

## References

- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [RFC 1951 DEFLATE](https://www.rfc-editor.org/rfc/rfc1951) — IETF. Accessed 2026-11-27.
