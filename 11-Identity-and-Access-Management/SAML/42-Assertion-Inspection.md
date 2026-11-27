---
title: SAML Assertion Inspection
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - inspection
  - debugging
  - base64
  - defusedxml
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Assertion Inspection

> [!info]+ Key idea
>
> Inspection means decoding a captured SAML message and reading its fields with a safe parser. It is the fastest way to understand a federation, diagnose a validation failure, and spot a tampered assertion. Inspect only lab messages, and never paste a real assertion into a third-party tool.

## 1. Introduction: reading the message itself

SAML failures are often invisible from the browser. A page says "sign-in failed" and the real cause is a mismatched destination, a missing audience, or a stale certificate. The message contains the answer. Learning to inspect it turns guesswork into diagnosis.

Inspection is also a security skill. An attacker who understands the fields can craft a wrapping attempt or a replay. A defender who understands them can spot the same thing in a captured response. The lab in [[38-Local-IdP-SP-Setup]] makes this safe: every message uses synthetic identities and local certificates.

> [!warning]+ Do not paste real assertions into online decoders
>
> A SAML assertion is a signed bearer credential and may contain personal data. A website that decodes it can replay it. Use local tools only, and keep captured messages in the lab. See [[29-Assertion-Replay]].

## 2. Capturing the message

The two common bindings carry messages differently.

### 2.1 HTTP POST binding

The IdP returns an HTML form that auto-submits to the SP. The response is in a hidden field named `SAMLResponse`, base64 encoded. In browser developer tools, open the Network tab, enable preservation of logs, complete a login, and select the POST request to the ACS URL. Copy the `SAMLResponse` value from the form data. Also copy `RelayState` if present.

### 2.2 HTTP Redirect binding

The message travels in the query string as `SAMLRequest` or `SAMLResponse`. It is base64 encoded after DEFLATE compression. A signature for this binding is carried in `Signature` and `SigAlg` query parameters, not inside the XML. Copy the full URL, including the raw query string, because signature validation depends on the exact encoding. See [[21-HTTP-Redirect-Binding]].

### 2.3 Capture checklist

- Record the source and destination URLs.
- Record the binding from the form or the query string.
- Preserve the exact encoded field, including all characters.
- Note the time of capture and the synthetic user used.
- Do not capture or store real credentials or real assertions.

## 3. Safe decoding

Decoding is where many learners make a mistake. They base64-decode and hand the bytes to a permissive XML parser. A hostile message can then trigger XXE before they look at anything. Always use a hardened parser, as in [[34-XML-Parser-Security]] and [[35-XXE]].

```python
import base64
from lxml import etree

MAX_BYTES = 1_000_000

SAFE_PARSER = etree.XMLParser(
    resolve_entities=False,
    no_network=True,
    load_dtd=False,
    dtd_validation=False,
    huge_tree=False,
)


def decode_post_binding(encoded: str):
    """Decode a POST-binding SAMLResponse safely."""
    raw = base64.b64decode(encoded, validate=True)
    if len(raw) > MAX_BYTES:
        raise ValueError("Decoded message too large")
    return etree.fromstring(raw, parser=SAFE_PARSER)
```

Purpose: turn a POST-binding form field into a safely parsed XML tree. Prerequisites: Python 3 and `lxml`. Explanation: `b64decode` with `validate=True` rejects non-base64 characters. The size check limits memory use. The parser disables DTDs, entity expansion, and network access. Expected output: an element tree rooted at `Response` or a protocol message. Error handling: a decode error means the field was copied incorrectly; a parse error means the XML is malformed or hostile. Security considerations: never use `resolve_entities=True` on a captured message. Limitations: illustrative and `NOT_TESTED` here. Testing: capture a lab response and confirm the root element and namespace.

For Redirect binding, add decompression with a bounded output size.

```python
import base64
import urllib.parse
import zlib

MAX_DECOMPRESSED = 1_000_000


def decode_redirect_binding(encoded: str):
    """Decode and inflate a Redirect-binding SAML message."""
    padded = urllib.parse.unquote(encoded)
    raw = base64.b64decode(padded, validate=True)
    inflater = zlib.decompressobj(-zlib.MAX_WBITS)  # raw DEFLATE
    out = inflater.decompress(raw, MAX_DECOMPRESSED + 1)
    if len(out) > MAX_DECOMPRESSED or not inflater.eof:
        raise ValueError("Message too large or incomplete")
    return etree.fromstring(out, parser=SAFE_PARSER)
```

Purpose: decode a compressed query-string message without unbounded decompression. Prerequisites: the safe parser from the previous example. Explanation: `unquote` reverses URL encoding. `decompressobj(-MAX_WBITS)` selects raw DEFLATE as used by the SAML Redirect binding. The maximum-length argument prevents a decompression bomb. Expected output: a parsed XML tree. Error handling: reject incomplete or oversized streams. Security considerations: record the raw query string separately if signature validation is needed. Limitations: illustrative and `NOT_TESTED` here. Testing: capture a lab AuthnRequest from a redirect and confirm the root element.

## 4. What to look for

A structured read is faster than scanning the XML from top to bottom. Read the response layer first, then the assertion, then the signature.

### 4.1 Response layer

| Field | What to check |
|---|---|
| `ID` | Unique, present, recorded for replay tracking |
| `InResponseTo` | Matches the request ID the SP issued |
| `Destination` | Exact ACS URL |
| `IssueInstant` | Reasonable time in UTC |
| `Version` | `2.0` |
| `Status/StatusCode` | `Success` |
| `Issuer` | Trusted IdP entity ID |

### 4.2 Assertion layer

| Field | What to check |
|---|---|
| `ID` | Unique, different from response ID |
| `Issuer` | Same trusted IdP |
| `NameID` | Expected synthetic subject and format |
| `SubjectConfirmation@Method` | Bearer for web SSO |
| `SubjectConfirmationData@Recipient` | Exact ACS URL |
| `SubjectConfirmationData@InResponseTo` | Same request ID |
| `SubjectConfirmationData@NotOnOrAfter` | Short, unexpired |
| `Conditions@NotBefore` | Not in the future beyond skew |
| `Conditions@NotOnOrAfter` | Not expired |
| `AudienceRestriction/Audience` | This SP's entity ID |
| `AuthnStatement@AuthnInstant` | Reasonable authentication time |
| `AuthnStatement@SessionNotOnOrAfter` | Session limit |
| `AuthnContextClassRef` | Expected assurance level |
| `AttributeStatement` | Only approved attributes |

### 4.3 Signature layer

| Field | What to check |
|---|---|
| `Signature` location | Expected level: response and/or assertion |
| `SignedInfo/CanonicalizationMethod` | Expected canonicalization |
| `SignedInfo/SignatureMethod` | SHA-256 or stronger |
| `Reference@URI` | Same-document ID reference to the consumed node |
| `Transforms` | Enveloped signature and canonicalization only |
| `DigestMethod` | SHA-256 or stronger |
| `DigestValue` | Matches content when verified |
| `SignatureValue` | Verifies with trusted key |
| `KeyInfo/X509Data/X509Certificate` | Matches trusted IdP certificate |

A single `<ds:Signature>` may sign either the response or the assertion. Confirm which node the reference points to. A reference to an element inside `<ds:Object>` is a strong wrapping indicator. See [[27-XML-Signature-Wrapping]] and [[36-Weak-Algorithms]].

```mermaid
flowchart TD
  A["Capture encoded message"] --> B["Decode with safe parser"]
  B --> C["Read response layer"]
  C --> D["Read assertion layer"]
  D --> E["Read signature layer"]
  E --> F["Compare fields with configuration"]
  F --> G{"All values expected?"}
  G -->|Yes| H["Document findings"]
  G -->|No| I["Investigate mismatch or tampering"]
```

The diagram makes the point that inspection ends with comparison. A field is not interesting by itself; it becomes meaningful when compared with the expected configuration.

## 5. An inspection helper

A small script can print the fields that matter. It uses namespace-aware lookups, so it is not fooled by prefix changes.

```python
NS = {
    "samlp": "urn:oasis:names:tc:SAML:2.0:protocol",
    "saml": "urn:oasis:names:tc:SAML:2.0:assertion",
    "ds": "http://www.w3.org/2000/09/xmldsig#",
}


def summarize(root):
    """Print the key fields of a captured lab SAML response."""
    def attr(path, name):
        node = root.find(path, NS)
        return node.get(name) if node is not None else None

    print("Response ID:", root.get("ID"))
    print("InResponseTo:", root.get("InResponseTo"))
    print("Destination:", root.get("Destination"))
    print("Status:", attr("samlp:Status/samlp:StatusCode", "Value"))
    print("Issuer:", root.findtext("saml:Issuer", namespaces=NS))

    assertion = root.find("saml:Assertion", NS)
    if assertion is None:
        print("No direct assertion child")
        return
    print("Assertion ID:", assertion.get("ID"))
    print("NameID:", assertion.findtext(
        "saml:Subject/saml:NameID", namespaces=NS))
    scd = assertion.find(
        "saml:Subject/saml:SubjectConfirmation/saml:SubjectConfirmationData",
        NS,
    )
    if scd is not None:
        print("Recipient:", scd.get("Recipient"))
        print("Subject InResponseTo:", scd.get("InResponseTo"))
        print("Subject NotOnOrAfter:", scd.get("NotOnOrAfter"))
    for audience in assertion.findall(
        "saml:Conditions/saml:AudienceRestriction/saml:Audience", NS
    ):
        print("Audience:", audience.text)
    for method in assertion.findall(".//ds:SignatureMethod", NS):
        print("SignatureMethod:", method.get("Algorithm"))
    for ref in assertion.findall(".//ds:Reference", NS):
        print("Reference URI:", ref.get("URI"))
```

Purpose: extract the fields used in validation from a captured lab response. Prerequisites: the safe parser from section 3. Explanation: `find` and `findall` use namespace URIs from the `NS` map, not prefixes. The function prints only metadata fields, not full personal data. Expected output: labelled lines for each field. Error handling: a missing element prints a placeholder or a warning. Security considerations: run only on synthetic lab messages and do not write the output to a shared location. Limitations: illustrative and `NOT_TESTED` here. Testing: run it on a captured lab response and compare with the SP configuration.

## 6. Red flags

The following observations deserve investigation.

- More than one assertion, or an assertion not directly under the response.
- A reference URI pointing into `<ds:Object>` or to an unexpected element.
- A signature that covers the response but not the assertion when the SP requires both.
- SHA-1 or MD5 in `SignatureMethod` or `DigestMethod`.
- XSLT, XPath, or external references in the transforms.
- A DTD or entity declaration anywhere in the document.
- Audience or recipient that names a different SP.
- A time window much longer than the lab policy.
- `InResponseTo` missing in an SP-initiated flow.
- An X.509 certificate that does not match the trusted fingerprint.

Any one of these means the response should not be trusted. In the lab, modify a field deliberately and watch the SP reject it; this builds confidence that the controls work.

## 7. Verification tools

- Browser developer tools for capture.
- Local Python scripts with `lxml` or `defusedxml` for decoding and inspection.
- `xmlsec1 --verify` for independent signature verification; see [[28-Signature-Validation-Errors]].
- `openssl x509` for certificate fingerprints; see [[33-Certificate-Management]].
- Wireshark can capture the HTTP exchange, but TLS content requires the session keys, so local HTTP or a debug proxy is simpler in a lab.

Avoid tools that upload a message to a remote server. The convenience is not worth the replay risk.

## 8. Security considerations

Inspection itself creates risk if handled carelessly. Assertions contain identifiers and attributes, and a signed assertion is a replay asset. Keep captures inside the lab, restrict file permissions, delete them during cleanup, and never show a real user's assertion in documentation or screenshots. Use synthetic values everywhere.

> [!note]+ Inspecting is not validating
>
> Reading a response and seeing plausible values is not the same as the SP validating it. A human cannot recompute a signature or a digest by eye. Inspection supports diagnosis; the toolkit performs validation. See [[37-SAML-Assertion-Validation-Steps]].

## 9. Common mistakes and misconceptions

- Parsing captured XML with a permissive parser and triggering XXE.
- Pasting a real assertion into a public decoder website.
- Assuming the first assertion in the document is the one the SP used.
- Ignoring the reference URI and transform list.
- Forgetting that Redirect binding signatures are query parameters, not XML elements.
- Comparing audience values by eye with partial strings.
- Treating a displayed NameID as proof of identity without signature validation.

## 10. Relation to other topics

- [[12-XML-Assertion-Structure]] explains the assertion layout.
- [[19-XML-Signature]] explains the signature structure.
- [[27-XML-Signature-Wrapping]] explains structural tampering.
- [[28-Signature-Validation-Errors]] covers signature debugging.
- [[34-XML-Parser-Security]] and [[35-XXE]] cover safe parsing.
- [[Assertion-Inspection-Lab]] provides a hands-on exercise.

## 11. Summary

Capture the encoded message from browser developer tools, decode it with a hardened parser, and read the response layer, assertion layer, and signature layer in that order. Compare every field with the expected configuration. Watch for wrapping indicators, weak algorithms, DTDs, wrong audiences, and long time windows. Use local tools only and keep captures inside the lab. Inspection is a diagnostic skill; validation remains the toolkit's job.


## 7. Inspecting the AuthnRequest

The request is as informative as the response. Decode the Redirect-binding `SAMLRequest` and read the following fields.

| Field | What to check |
|---|---|
| `ID` | Random, high entropy, stored by the SP |
| `Version` | `2.0` |
| `IssueInstant` | Reasonable UTC time |
| `Destination` | IdP SSO endpoint from SP settings |
| `Issuer` | SP entity ID |
| `NameIDPolicy` | Requested format, if present |
| `RequestedAuthnContext` | Assurance the SP requires |
| `ForceAuthn` | Whether re-authentication was requested |
| `AssertionConsumerServiceURL` | Endpoint where the response should be delivered |
| Signature parameters | Present if the SP signs requests |

An SP that sends a predictable request ID is vulnerable to correlation attacks. Confirm the ID changes on every login. If the SP signs requests, confirm the `SigAlg` and `Signature` query parameters are present and that the raw query string was preserved during capture. Reconstructing the signed string from parsed parameters can change the result because of URL encoding differences. See [[21-HTTP-Redirect-Binding]].

A mismatch between `AssertionConsumerServiceURL` in the request and the `Recipient` in the response is a useful finding. The IdP should derive the recipient from the request or from registered metadata. If it uses a different value, the SP will reject the response, and the cause is visible by comparing the two documents.

## 8. A structured inspection workflow

Use the same sequence every time so nothing is missed. First record where the message came from, its binding, and the time. Second decode it with a safe parser and confirm the root element and namespace. Third read the transport-level fields: destination, ID, and issue instant. Fourth read the identity and security fields. Fifth read the signature metadata. Sixth compare everything with the expected configuration. Seventh write the report.

Comparing with configuration is the step that turns observation into diagnosis. A field value alone is not good or bad. An audience value is wrong only when it differs from this SP's entity ID. A time window is wrong only when it is inconsistent with the IdP policy or the SP clock. Keep the settings file open beside the decoded XML during inspection.

Record values, not interpretations, in the raw notes. Write the interpretation in the conclusion. This separation prevents a wrong assumption from contaminating the observations. For example, record the observed `NotOnOrAfter` and the SP clock time, then conclude that the window is or is not valid. A reader can check the arithmetic independently.

## 9. Inspecting encrypted assertions

If the IdP encrypts the assertion, the decoded response contains an `<saml:EncryptedAssertion>` element instead of readable content. The SP needs its private key to decrypt. Decryption is an operation performed by the toolkit or by a tool configured with the lab key; it is not something to attempt by hand in an inspection script. Use the toolkit's accessor that returns the decrypted XML, then apply the same safe parser rules to the result.

Confidentiality and integrity are separate properties. An encrypted assertion that decrypts successfully may still be unsigned, expired, or addressed to another SP. After decryption, run the full inspection checklist on the plaintext. Do not treat successful decryption as authentication.

In the lab, compare the encrypted and unencrypted flows. Capture both, confirm that the outer response still carries its own signature if configured, and confirm that the fields inside the decrypted assertion are identical. This demonstrates that encryption adds confidentiality, not validation.

## 10. Certificate inspection inside the signature

The `KeyInfo` element may contain the signing certificate. Extract it and compare its fingerprint with the trusted IdP certificate from metadata. This is a diagnostic check, not a trust decision: the certificate in a message is attacker-controlled until it matches a trusted value. A toolkit that validates with whatever certificate the message supplies is broken.

Some IdPs omit the certificate from `KeyInfo` and expect the SP to use the configured certificate. That is acceptable when the SP has exactly one trusted key for that issuer. During a rollover, when two certificates are trusted, the SP must select the right key, often by trying both. Log which certificate verified the signature so an operator can see the transition.

Certificate encoding can cause interoperability problems. The XML Signature Best Practices note that re-encoding a certificate before verification can invalidate its signature. Treat the certificate bytes as opaque and use the library's comparison helpers. Do not pretty-print or re-encode the base64 value before checking a fingerprint.

## 11. Turning inspection into a habit

Good operators inspect before they change configuration. When a login fails, capture the response first. A configuration change made without a captured message is a guess, and a guess can weaken a control. With a captured response, the failing field is usually visible in minutes.

Keep an inspection template in the lab notes with the field list from sections 4 and 7. Fill it in for each significant lab exercise. After several runs the template becomes a personal reference that is faster than rereading the specification. Revisit it when a library is upgraded, because new fields or defaults may appear.

End every inspection by answering three questions. What did the IdP assert? What did the SP expect? Which value differed? If all three match and the login still fails, the problem is in cryptographic validation or in application state, and [[28-Signature-Validation-Errors]] is the next place to look.

## 12. Closing summary

Inspection makes SAML concrete. Capture with developer tools, decode with a hardened parser, read the response, assertion, and signature layers, and compare every field with local configuration. Inspect the AuthnRequest as well, because correlation problems are often visible there. Handle captures as replay assets and keep them inside the lab. The skill transfers directly to incident response, where the same fields are the evidence that tells you whether a login was legitimate.

## 13. Practice exercises

Run three inspection exercises to build speed. First, capture a login for `lab-user-01` and fill the field table without looking at the notes. Second, capture a login for `lab-admin-99` and identify every field that changed. Third, capture a failed login and identify the field that caused the failure. Compare each result with the SP configuration. These exercises turn a checklist into a skill.

For the second exercise, expect only the subject and attributes to change. The issuer, audience, recipient, time window, and signature algorithm should stay the same. If any other field changes, investigate; an IdP that varies its security fields between users may have a configuration bug. For the third exercise, the failing field usually identifies the control: an audience error points at the IdP relying-party entry, a destination error at a URL setting, and a time error at clock drift.

Keep the filled tables as a reference, but remove any captured message before sharing them. A table of field names and values is educational; a base64 assertion is a credential. When the tables are complete, the reader should be able to diagnose a federation by reading one response, which is the practical goal of this note.

## 14. Final summary

Inspection is the bridge between theory and practice. The protocol descriptions explain what should happen; a captured message shows what did happen. Capture safely, decode with a hardened parser, read the response, assertion, and signature layers, and compare every field with locally configured expectations. Inspect the request as well as the response, and handle encrypted assertions with the toolkit rather than by hand. Keep captures private and synthetic. The habit of inspecting before changing configuration is one of the most valuable skills in identity work.

### Final note on tooling discipline

Use a small set of local tools that you understand: browser developer tools for capture, a hardened parser for decoding, and a namespace-aware script for field extraction. Avoid a large collection of decoders with different parsing behaviour, because a disagreement between tools can send you in the wrong direction. When in doubt, return to the raw XML and the namespace URIs defined by the specification.

Keep the inspection report short and factual. Record the observed values, the expected values, and the conclusion. Do not paste full messages. A report written this way is safe to keep and useful to a colleague; a report containing a captured assertion is a credential that someone must eventually delete.

### Closing reminder

The field that fails validation is almost always visible in the message. Inspection turns a vague login error into a specific comparison. Keep the process safe, local, and repeatable, and the same skill will serve in any SAML federation.

### Final checklist expansion

Before finishing an inspection, confirm that you have recorded the source binding, the capture time, the response layer, the assertion layer, and the signature layer. Missing one of these leaves a gap. A signature error cannot be interpreted without knowing which node was referenced. A time error cannot be interpreted without the capture time. A correlation error cannot be interpreted without the AuthnRequest. The five parts form one picture.

If a field is absent, note its absence rather than skipping it. A missing audience is different from a correct audience, and a missing signature is different from an invalid one. Recording absences explicitly prevents a future reader from assuming the field was simply not checked. This is a small discipline that makes inspection notes reliable.
## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [lxml documentation](https://lxml.de/) — lxml project. Accessed 2026-11-27.
- [defusedxml documentation](https://defusedxml.readthedocs.io/) — defusedxml project. Accessed 2026-11-27.
- [xmlsec library](https://www.aleksey.com/xmlsec/) — Aleksey Sanin. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
