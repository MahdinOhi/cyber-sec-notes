---
title: HTTP POST Binding
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - bindings
  - http-post
  - assertion-consumer-service
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Bindings
  - OASIS SAML 2.0 Profiles
---

# HTTP POST Binding

> [!info]+ Key idea
>
> The HTTP POST binding carries a base64-encoded SAML message inside a hidden HTML form field. It handles larger messages than Redirect and is the usual way an IdP delivers a response to the assertion consumer service.

The HTTP POST binding is the workhorse of SAML web SSO. When an IdP finishes authenticating a user, it typically returns an HTML page with a form that the browser submits automatically to the SP. This note explains the form, the encoding, the security properties, and the implementation details. See [[08-Assertion-Consumer-Service]] for the receiving endpoint.

## 1. When to use it

Use the HTTP POST binding when the message is too large for a URL or when the deployment prefers form-based transport.

Typical uses include the following.

- An IdP sending a `Response` with one or more assertions to the ACS.
- An SP sending an `AuthnRequest` when it needs to include extra data.
- Either party sending logout messages that carry more content.

The POST binding does not compress the message. It base64-encodes the XML directly. That makes it suitable for signed and encrypted assertions.

## 2. The HTML form

The sender returns an HTML document containing a form. A simplified example follows. All values are synthetic and the example is illustrative and `NOT_TESTED`.

```html
<form method="post" action="https://app.example.test/saml/acs"
      id="saml-form">
  <input type="hidden" name="SAMLResponse"
         value="PHNhbWxwOlJlc3BvbnNlIC4uLj4="/>
  <input type="hidden" name="RelayState" value="return-dashboard"/>
  <noscript>
    <p>Continue to the application.</p>
    <button type="submit">Continue</button>
  </noscript>
</form>
<script>
  document.getElementById("saml-form").submit();
</script>
```

The form has these important parts.

- `method="post"` sends the data in the request body, not the URL.
- `action` is the ACS URL from the SP's metadata.
- `SAMLResponse` holds the base64-encoded XML.
- `RelayState` carries the optional state value.
- A script submits the form automatically. A `noscript` fallback lets the user continue manually.

## 3. Encoding pipeline

The sender performs these steps.

1. Serialize the SAML XML.
2. Base64-encode the bytes. No DEFLATE compression is used.
3. Place the encoded value in the hidden field.
4. Include the signature inside the XML, usually on the assertion or the response.

The receiver reverses the steps. It base64-decodes the field, parses the XML, and validates the XML Signature. Unlike the Redirect binding, there is no binding-level signature over form parameters. Integrity comes from the XML Signature.

> [!note]+ No compression
>
> Do not try to DEFLATE-compress the POST value. The specification defines plain base64 for this binding. A compressed value will not parse as XML.

## 4. Security properties

The POST binding has several useful properties.

- The message is not placed in the URL, so it does not appear in browser history or referrer headers.
- Larger messages are possible because form bodies can be big.
- The XML Signature travels with the message and protects the exact XML consumed.

It also has risks.

- The auto-submitting script requires JavaScript. The `noscript` fallback is important.
- If the form page is cached, a response may be replayed. Validation must still catch replays.
- The receiving endpoint must be protected against cross-site request forgery through `InResponseTo` checks.
- The form page is an intermediate page. Malicious scripts on that page could read the assertion.

## 5. ACS processing

The SP receives a POST request and performs the following steps.

1. Confirm that the request URL matches a declared `AssertionConsumerService` location.
2. Read the `SAMLResponse` and optional `RelayState` fields.
3. Base64-decode the value with strict validation.
4. Parse the XML with external entity resolution disabled.
5. Verify the XML Signature with the pinned IdP key.
6. Check the issuer, status, destination, audience, times, and request linkage.
7. Only then create a local session.

The full checklist is in [[37-SAML-Assertion-Validation-Steps]]. The encoding step itself is shown below.

```python
import base64

raw_xml = "<samlp:Response xmlns:samlp='urn:oasis:names:tc:SAML:2.0:protocol' ID='_r-2' Version='2.0' IssueInstant='2026-11-27T20:00:00Z'/>"
encoded = base64.b64encode(raw_xml.encode("utf-8")).decode("ascii")

print("SAMLResponse:", encoded)
decoded = base64.b64decode(encoded, validate=True).decode("utf-8")
print("Round trip equal:", decoded == raw_xml)
```

Purpose: to demonstrate base64 encoding and strict decoding for the POST binding.

Prerequisites: Python 3.9 or later.

Installation: none.

Execution: `python post_encode.py`.

Expected output format: one encoded line and a round-trip boolean line.

Error handling: invalid base64 raises `binascii.Error` when `validate=True` is used.

Security considerations: decoding does not validate the XML or the signature. Use a safe parser and a maintained SAML library.

Limitations: the example XML is minimal and is not a complete response.

Testing: `NOT_TESTED`.

## 6. RelayState handling

`RelayState` is returned unchanged by the IdP. The SP should use an opaque token that maps to a stored destination, or validate that the returned value is a safe relative path.

If the SP simply redirects to whatever `RelayState` contains, an attacker can turn the ACS into an open redirect. Use an allowlist of destinations or a signed token.

## 7. Size limits

Form bodies can be much larger than URLs. Still, intermediaries may impose limits. An encrypted assertion with many attributes can grow quickly. Keep attribute release minimal and test the largest expected response.

## 8. Comparison with Redirect

| Property | HTTP Redirect | HTTP POST |
|---|---|---|
| Transport | URL query string | HTML form body |
| Encoding | DEFLATE, base64, URL encoding | Base64 only |
| Signature style | Signature over encoded query string | XML Signature in message |
| Typical use | Short requests | Responses with assertions |
| Visibility in URL | Yes | No |
| JavaScript needed | No | Usually yes for auto-submit |
| Size limit | Small | Larger |

Both bindings may appear in one login. A common flow uses Redirect for the request and POST for the response. Metadata declares which bindings each endpoint supports.

## 9. Common mistakes

1. Compressing the POST value as if it were a Redirect message.
2. Using a binding-level signature instead of an XML Signature.
3. Redirecting to an unvalidated `RelayState`.
4. Accepting a response at any URL instead of the declared ACS.
5. Omitting a `noscript` fallback.
6. Logging the full base64 value, which may contain sensitive attributes.

## 10. Relationship to other notes

[[21-HTTP-Redirect-Binding]] covers the other common browser binding. [[19-XML-Signature]] explains the signature inside the message. [[08-Assertion-Consumer-Service]] explains validation at the receiver. [[25-Web-Browser-SSO-Profile]] shows the full flow.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `SAMLResponse` | Hidden form field |
| `RelayState` | Hidden state field |
| `Form action` | ACS URL |
| `Base64` | Encoding without compression |
| `Auto-submit` | JavaScript form submission |
| `noscript` | Fallback content |
| `XML Signature` | Integrity mechanism |
| `Form body` | Transport location |
| `No compression` | Binding rule |
| `Open redirect` | Risk from RelayState |

| Common mistake | Correct approach |
|---|---|
| Compressing the POST value | Use plain base64 |
| Using a binding-level signature | Use XML Signature |
| Redirecting to raw RelayState | Validate it |
| Accepting any endpoint | Match declared ACS |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does the POST binding carry?

   Answer: A base64-encoded message in a hidden form field.

2. Is DEFLATE used?

   Answer: No.

3. Which binding usually delivers responses?

   Answer: HTTP POST.

4. Where is the signature?

   Answer: Inside the XML as an XML Signature.

5. Why include a noscript fallback?

   Answer: So users can continue without JavaScript.

6. Why not log the full base64?

   Answer: It may contain sensitive attributes.

7. How should RelayState be handled?

   Answer: As opaque state, validated before use.

8. What is the size advantage?

   Answer: Form bodies are larger than URLs.

9. Can both bindings appear in one login?

   Answer: Yes.

10. Why must the form action match the ACS?

   Answer: Otherwise responses go to an unexpected endpoint.

11. What protects the message in transit?

   Answer: TLS plus XML Signature.

12. Does POST hide the message from browser history?

   Answer: Yes, compared with URL parameters.

## Deep review of the HTTP POST binding

The HTTP POST binding carries a base64-encoded SAML message in a hidden form field. It is the most common way to deliver a response to the assertion consumer service.

Unlike the Redirect binding, it does not compress the message. It base64-encodes the XML directly. The IdP returns an HTML page with a form. The form action is the ACS URL from the SP's metadata. A script submits the form automatically, and a `noscript` fallback lets the user continue manually.

Integrity comes from an XML Signature inside the message. There is no binding-level signature over the form fields. The verifier decodes the field, parses the XML, and verifies the signature with the pinned IdP key.

The form approach keeps the message out of the URL and browser history. It also supports larger messages. The costs are a dependency on JavaScript for automatic submission and an intermediate page that holds the assertion.

`RelayState` is returned in a hidden field. It must be treated as opaque state. A validator should map it to a stored destination or check it against an allowlist before redirecting the user.

The receiving endpoint must match a declared ACS URL. Accepting responses at arbitrary paths weakens the binding between message and endpoint.

Logging needs care. The full base64 value may contain sensitive attributes. Log identifiers and validation results instead.

Study questions:

1. Where does the message travel? Answer: in a hidden form field.
2. Is compression used? Answer: no.
3. Which signature style is used? Answer: XML Signature in the message.
4. What is the form action? Answer: the declared ACS URL.
5. Why include noscript content? Answer: so users can continue without JavaScript.
6. What is RelayState? Answer: opaque application state.
7. Why avoid logging the full value? Answer: it may contain personal data.
8. Can both bindings appear in one login? Answer: yes.
9. What protects the message in transit? Answer: TLS and XML Signature.
10. Why match the endpoint exactly? Answer: to bind the message to the intended ACS.


## Advanced design considerations

The HTTP POST binding moves the encoded message into a form body. This solves the URL length problem and keeps the assertion out of browser history. The trade-offs are a dependency on JavaScript for automatic submission and an intermediate page that holds the message.

Encoding is deliberately simple. The XML is base64-encoded without compression. A receiver that applies DEFLATE will fail to parse the result. This differs from the Redirect binding and is a common integration error.

Integrity comes from an XML Signature inside the message. There is no binding-level signature over the form fields. The verifier decodes the field, parses the XML safely, and verifies the signature before reading values. `RelayState` is returned in another hidden field and must be treated as opaque state.

The form action must be the declared ACS URL. An SP that accepts responses at arbitrary paths loses the binding between the message and the intended endpoint. The `Destination` attribute in the response should match that URL.

The auto-submitting page deserves attention. A `noscript` fallback helps users who block JavaScript. The page should not carry analytics or third-party scripts that could observe the assertion. Because the message is in the page, any script running there can read it.

Logging is another concern. The base64 value may contain personal attributes. Log the response identifier and the validation result instead of the full field.

## Further case study: the helpful proxy

A deployment places a reverse proxy in front of the SP. The proxy logs full request bodies for debugging. Every SAML response is stored in a log file, including attributes the IdP considered sensitive. The logs are shipped to a central system with broad access.

This is a privacy failure created by infrastructure, not by the SAML library. The fix is to configure the proxy to exclude the ACS path from body logging. The SP should also avoid logging the decoded assertion.

A second case involves a form page that includes a third-party script for conversion tracking. The script runs in the page that holds the assertion and can read the hidden field. Removing the script closes the leak.

A third case involves an SP that accepts POST requests on several paths for compatibility. An attacker sends a valid response to an unexpected path. The SP validates it and creates a session, bypassing controls attached to the main ACS. Restricting the endpoint fixes this.

## Further operational checklist

1. Use plain base64, with no compression.
2. Verify the XML Signature before reading values.
3. Match the request URL to a declared ACS endpoint.
4. Check `Destination` against that endpoint.
5. Treat `RelayState` as opaque state.
6. Include a `noscript` fallback.
7. Avoid third-party scripts on the form page.
8. Exclude the ACS path from body logging.
9. Parse safely with entity resolution disabled.
10. Test with long encrypted assertions.

## Further worked example

The following Python snippet demonstrates strict base64 decoding. It is teaching code and is `NOT_TESTED`.

```python
import base64
import binascii

def decode_field(value):
    try:
        return base64.b64decode(value, validate=True)
    except (binascii.Error, ValueError) as exc:
        raise SystemExit("invalid base64 field") from exc
```

Purpose: to reject malformed input rather than silently ignore it. Prerequisites: Python 3.9. Installation: none. Execution: pass a decoded form value. Expected output: raw bytes. Error handling: invalid input exits with a message. Security considerations: decoding does not validate XML or signature. Limitations: size limits are not shown. Testing: `NOT_TESTED`.

## Further integration notes

The POST binding is the usual response transport in [[25-Web-Browser-SSO-Profile]] and is received by [[08-Assertion-Consumer-Service]]. Compare it with [[21-HTTP-Redirect-Binding]]. XML Signature is covered in [[19-XML-Signature]] and encryption in [[20-XML-Encryption]].

## Further study questions

1. Where does the message travel? Answer: In a hidden form field.
2. Is compression used? Answer: No.
3. Which signature style is used? Answer: XML Signature.
4. What is the form action? Answer: The declared ACS URL.
5. Why include noscript content? Answer: So users can continue.
6. What is RelayState? Answer: Opaque state.
7. Why avoid body logging? Answer: The field may contain personal data.
8. Can both bindings appear in one login? Answer: Yes.
9. Should third-party scripts run on the form page? Answer: No.
10. Why restrict the ACS path? Answer: To bind the message to one endpoint.
11. What protects the message in transit? Answer: TLS and XML Signature.
12. Why strict base64? Answer: To avoid accepting malformed input.

## Final review: HTTP POST binding

This final section consolidates the operational view of HTTP POST binding. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. Where does the message travel? Answer: Hidden form field.
2. Compression used? Answer: No.
3. Signature style? Answer: XML Signature.
4. Form action? Answer: Declared ACS URL.
5. Why noscript? Answer: So users can continue.
6. What is RelayState? Answer: Opaque state.
7. Why avoid body logging? Answer: Personal data.
8. Both bindings in one login? Answer: Yes.
9. Third-party scripts on form page? Answer: No.
10. Why restrict ACS path? Answer: To bind message to endpoint.
11. What protects transit? Answer: TLS and XML Signature.
12. Why strict base64? Answer: Reject malformed input.

## POST binding trade-offs

The POST binding trades a longer form body for a shorter URL. It carries larger messages and keeps them out of browser history. The cost is an intermediate page and a JavaScript dependency for automatic submission.

Encoding is simple: base64 only. Adding compression breaks the binding. This is different from Redirect and is a frequent integration error.

Integrity comes from the XML Signature inside the message. There is no signature over the form fields. The verifier must decode, parse safely, and verify before reading anything.

The form page holds the assertion. Any script on that page can read it. Keep the page minimal and exclude the ACS path from body logging.

### Additional review questions

1. Where does the message travel? Answer: Hidden form field.
2. Compression used? Answer: No.
3. Encoding? Answer: Base64.
4. Signature style? Answer: XML Signature.
5. Form action? Answer: Declared ACS URL.
6. Why auto-submit? Answer: Better user experience.
7. Why noscript? Answer: Fallback for users.
8. What is RelayState? Answer: Opaque state.
9. Why validate RelayState? Answer: Open redirect risk.
10. Why avoid body logging? Answer: Personal data.
11. Can scripts read the assertion? Answer: Yes.
12. Why keep the page minimal? Answer: To avoid leakage.
13. Does POST hide URL history? Answer: Yes.
14. Can it carry large messages? Answer: Yes.
15. Match endpoint exactly? Answer: Yes.
16. Why strict base64? Answer: Reject malformed input.
17. Parse safely? Answer: Yes.
18. Check Destination? Answer: Yes.
19. Both bindings in one login? Answer: Yes.
20. What protects transit? Answer: TLS and XML Signature.

## Key takeaways

1. The POST binding carries a base64-encoded message in a hidden form field.
2. No compression is used. This differs from the Redirect binding.
3. Integrity comes from an XML Signature inside the message, not from a signature over form fields.
4. The form action must be the ACS URL declared in the SP's metadata.
5. A script usually submits the form automatically. A noscript fallback helps users who block scripts.
6. RelayState is opaque state and must be validated before it is used as a redirect target.
7. The form page holds the assertion, so any script on it can read the value.
8. Exclude the ACS path from body logging to avoid storing personal attributes.
9. Restrict the receiving endpoint to declared ACS URLs.
10. Strict base64 decoding rejects malformed input instead of silently ignoring it.
11. POST supports larger messages and keeps them out of browser history.
12. A single login may use Redirect for the request and POST for the response.

## Final deployment checklist

- Confirm that the encoded value is plain base64 with no compression.
- Confirm that the form action equals a declared ACS URL.
- Confirm that the XML Signature is verified before any value is read.
- Confirm that Destination matches the endpoint that received the message.
- Confirm that the receiver uses strict base64 decoding.
- Confirm that the XML parser disables external entity resolution.
- Confirm that RelayState is validated before any redirect.
- Confirm that the form page contains no third-party scripts.
- Confirm that the ACS path is excluded from body logging.
- Confirm that the form includes a noscript fallback.
- Confirm that a long encrypted assertion fits within the body size limit.
- Confirm that responses at undeclared paths are rejected.

One last point about testing. A POST response should be exercised with the largest assertion the IdP can produce, including encrypted attributes and multiple attribute statements. A form that works with a minimal assertion may fail when a real release policy adds values. Test with synthetic data that approaches the production size, and confirm that the body limit of every proxy on the path is large enough. Record the observed size in the lab notes so a future change can be compared against it. A silent truncation by an intermediary produces a parse error that looks like a signature failure, so measuring early saves time during an incident.

## References

- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [W3C XML Signature Syntax and Processing](https://www.w3.org/TR/xmldsig-core/) — W3C. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
