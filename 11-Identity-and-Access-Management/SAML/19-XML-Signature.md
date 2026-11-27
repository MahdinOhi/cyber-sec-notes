---
title: XML Signature
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - xml-signature
  - canonicalization
  - cryptography
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - W3C XML Signature Syntax and Processing
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Security and Privacy Considerations
---

# XML Signature

> [!info]+ Key idea
>
> XML Signature protects SAML messages with a digital signature over a canonicalized XML node set. SAML uses enveloped signatures, and the receiver must verify that the signed node is the same node it consumes.

XML Signature is the cryptographic foundation of SAML trust. It is also the source of many implementation bugs. This note explains the structure, the canonicalization step, and the verification process. Attackers exploit confusion about which element is signed, so the details matter. See [[12-XML-Assertion-Structure]] for where the signature sits and [[27-XML-Signature-Wrapping]] for the attack.

## 1. What XML Signature provides

A digital signature provides integrity and authenticity. In SAML it answers these questions.

- Was this assertion changed after it was signed?
- Was it created by the holder of the expected private key?
- Which specific element did the signer cover?

It does not provide confidentiality. Anyone who sees the XML can read it. Encryption is a separate mechanism.

## 2. Enveloped signature

SAML uses the enveloped signature form. The `ds:Signature` element is a child of the element it signs. The reference in the signature points back to the parent using its `ID` attribute.

```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
    Version="2.0" ID="_a-9001" IssueInstant="2026-11-27T18:00:00Z">
  <saml:Issuer>https://idp.example.test/idp</saml:Issuer>
  <ds:Signature>
    <ds:SignedInfo>
      <ds:CanonicalizationMethod
          Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
      <ds:SignatureMethod
          Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
      <ds:Reference URI="#_a-9001">
        <ds:Transforms>
          <ds:Transform
              Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
          <ds:Transform
              Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
        </ds:Transforms>
        <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
        <ds:DigestValue>SYNTHETIC_DIGEST</ds:DigestValue>
      </ds:Reference>
    </ds:SignedInfo>
    <ds:SignatureValue>SYNTHETIC_SIGNATURE</ds:SignatureValue>
    <ds:KeyInfo>
      <ds:X509Data>
        <ds:X509Certificate>SYNTHETIC_CERT</ds:X509Certificate>
      </ds:X509Data>
    </ds:KeyInfo>
  </ds:Signature>
  <!-- Subject, Conditions, and statements follow. -->
</saml:Assertion>
```

This example is illustrative and `NOT_TESTED`. The digest and signature values are placeholders. The algorithms shown are examples of definitions from the XML Signature and XML Encryption specifications; a real implementation must check which algorithms it supports.

## 3. SignedInfo

`SignedInfo` is the part that is actually signed. It contains the following elements.

| Element | Purpose |
|---|---|
| `CanonicalizationMethod` | How `SignedInfo` itself is canonicalized before signing |
| `SignatureMethod` | The signature algorithm, such as RSA with SHA-256 |
| `Reference` | One or more references to the data being signed |

Each `Reference` has a `URI` attribute. For an enveloped SAML signature the URI is `#` followed by the `ID` of the assertion or response. The reference contains optional `Transforms`, a `DigestMethod`, and a `DigestValue`.

### 3.1 Transforms

Two transforms are common.

1. The enveloped-signature transform removes the `Signature` element itself from the node set. Without it the signature would sign itself, which is impossible.
2. A canonicalization transform normalizes the XML before digesting.

### 3.2 Digest

The receiver computes the digest of the canonicalized referenced element and compares it with `DigestValue`. A mismatch means the content changed.

### 3.3 SignatureValue

`SignatureValue` is the result of signing the canonicalized `SignedInfo` with the private key. The receiver verifies it with the public key from trusted metadata.

### 3.4 KeyInfo

`KeyInfo` may carry a certificate or key name. In SAML it is a hint. The receiver must not blindly trust a key found here. Use the key from metadata and use `KeyInfo` only to select among keys that are already trusted.

## 4. Canonicalization

XML allows many equivalent serializations. Attribute order, namespace declarations, whitespace, and quoting can differ. A byte-level hash would change when the same logical XML is written differently. Canonicalization (often called C14N) converts XML into a standard form before hashing.

SAML deployments commonly use Exclusive XML Canonicalization, identified by `http://www.w3.org/2001/10/xml-exc-c14n#`. Exclusive canonicalization includes only the namespace declarations that are visibly used by the node set. This makes it safer when XML is extracted from a larger document.

The following diagram shows the verification flow.

```mermaid
flowchart TD
  A["Locate Signature element"] --> B["Identify referenced ID"]
  B --> C["Resolve exactly one element"]
  C --> D["Apply enveloped transform"]
  D --> E["Canonicalize node set"]
  E --> F["Compute digest"]
  F --> G["Compare with DigestValue"]
  G --> H["Verify SignatureValue with trusted key"]
  H --> I["Accept signature"]
```

Every step is a gate. Ambiguity at step C is where signature wrapping attacks begin. See [[27-XML-Signature-Wrapping]].

## 5. Verification procedure

A correct verifier follows these rules.

1. Find exactly one `Signature` element in the expected location.
2. Read the `Reference` URI and confirm it points to the element you will consume.
3. Resolve the `ID` to exactly one element in the document. Duplicate IDs are a fatal error.
4. Apply the stated transforms and canonicalization.
5. Recompute the digest and compare it with `DigestValue`.
6. Verify `SignatureValue` over canonicalized `SignedInfo` using a key from trusted metadata.
7. Confirm the signature algorithm is strong enough.
8. Only then process the signed element.

> [!warning]+ Verify the element you consume
>
> A signature on a valid assertion is not useful if the application later reads a different assertion in the same document. Bind the verification result to the exact node object or element that is used for the login decision.

## 6. What the SP signs and verifies

SAML allows signatures on the response, the assertion, or both. The Web Browser SSO profile recommends signing the assertion. A response signature covers the status and all nested assertions.

If only the response is signed, the SP must verify the response and then consume assertions from within it. If only the assertion is signed, the SP must verify each assertion it uses. A common mistake is to verify the response and then read an unsigned assertion that was injected separately.

## 7. Algorithm strength

The algorithm identifiers in `SignatureMethod` and `DigestMethod` matter. SHA-1 based signature methods are weak and should be rejected. RSA with SHA-256 is a widely supported choice. Elliptic curve variants also exist.

The SP should maintain an allowlist of acceptable algorithms. It must not accept whatever the message requests. See [[36-Weak-Algorithms]].

## 8. Verifying with xmlsec1

The following command uses the `xmlsec1` tool to verify an enveloped signature. It is illustrative and `NOT_TESTED`.

```bash
xmlsec1 --verify \
  --pubkey-cert-pem idp-signing-cert.pem \
  --id-attr:ID "urn:oasis:names:tc:SAML:2.0:assertion:Assertion" \
  assertion.xml
```

Purpose: to verify a signed assertion with a certificate obtained from trusted metadata.

Prerequisites: the `xmlsec1` tool is installed and a PEM certificate is available.

Installation: install the `xmlsec1` package from your operating system package manager.

Execution: run the command in a shell from the directory containing the files.

Expected output format: a line beginning with `OK` on success or `FAIL` on failure, followed by diagnostic details.

Error handling: a failed digest or signature returns a non-zero exit status. Check the certificate path and the `id-attr` setting before assuming the message is forged.

Security considerations: the certificate must come from trusted metadata, not from the message. The command does not perform SAML-level validation such as audience or time checks.

Limitations: the command verifies XML Signature only. It does not validate the assertion's semantics.

Testing: `NOT_TESTED`. Verify that the exact command syntax works with your installed version.

## 9. Common mistakes

1. Using a key from `KeyInfo` without checking it against metadata.
2. Allowing duplicate `ID` attributes in a document.
3. Accepting SHA-1 signatures for compatibility.
4. Verifying the response but consuming a different assertion.
5. Ignoring canonicalization differences.
6. Treating signature verification as complete validation.

## 10. Relationship to other notes

[[11-Signing-and-Encryption-Certificates]] covers keys. [[20-XML-Encryption]] covers confidentiality. [[27-XML-Signature-Wrapping]] and [[28-Signature-Validation-Errors]] cover attacks and errors. The Cryptography domain `04-Cryptography/` explains digital signatures and hashing in depth.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `ds:Signature` | XML Signature element |
| `SignedInfo` | Signed portion of the signature |
| `Reference` | Pointer to signed data |
| `Transforms` | Processing applied before digest |
| `DigestValue` | Hash of canonicalized data |
| `SignatureValue` | Signature over SignedInfo |
| `KeyInfo` | Key hint |
| `Canonicalization` | Standard XML form |
| `Enveloped signature` | Signature inside signed element |
| `Exclusive c14n` | Common SAML canonicalization |

| Common mistake | Correct approach |
|---|---|
| Trusting a key from KeyInfo | Use metadata keys |
| Allowing duplicate IDs | Reject the document |
| Accepting SHA-1 | Use strong algorithms |
| Verifying a different element | Bind result to consumed node |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does a signature provide?

   Answer: Integrity and authenticity.

2. What form does SAML use?

   Answer: Enveloped signatures.

3. What is canonicalization for?

   Answer: To produce a stable byte form before hashing.

4. Why is an enveloped transform needed?

   Answer: To remove the signature from the signed data.

5. What does DigestValue compare?

   Answer: The computed digest of the referenced element.

6. Is KeyInfo trusted?

   Answer: No. It is a hint only.

7. Why reject duplicate identifiers?

   Answer: References become ambiguous.

8. What does a response signature cover?

   Answer: The response and its contents at signing time.

9. Why bind verification to the consumed node?

   Answer: Otherwise a different element could be used.

10. Which algorithm should be avoided?

   Answer: SHA-1 for signatures.

11. Does a signature hide content?

   Answer: No.

12. What must happen before processing signed content?

   Answer: Signature verification must succeed.

## Deep review of XML Signature

XML Signature is harder than a compact binary signature because XML has many equivalent forms. Attribute order, namespace declarations, whitespace, and quoting can differ while the logical content is the same. A hash over raw bytes would change when the same information is serialized differently. Canonicalization solves this by converting a node set into a standard form before hashing.

SAML uses enveloped signatures. The `Signature` element sits inside the element it signs. The `SignedInfo` child contains the canonicalization method, the signature method, and one or more references. A reference points to an identifier, applies transforms, and records a digest.

The enveloped-signature transform removes the signature itself from the node set. Without this, the signature would have to sign itself. A canonicalization transform then normalizes the remaining XML. The receiver recomputes the digest and compares it with `DigestValue`. It then verifies `SignatureValue` over canonicalized `SignedInfo`.

Exclusive XML Canonicalization is common in SAML. It includes only namespace declarations visibly used by the node set. This matters when an assertion is moved from one document into another.

Verification must be bound to the exact element the application consumes. A signature on one assertion does not protect a different assertion in the same document. Duplicate identifiers make reference resolution ambiguous and must be rejected.

`KeyInfo` is a hint. It may contain a certificate or a key name. The verifier must use keys from trusted metadata. Trusting a key supplied in the message allows an attacker to sign their own assertion and provide the matching key.

Algorithm choice matters. Weak digest or signature algorithms undermine the signature. Maintain an allowlist and reject anything outside it. A signature with SHA-1 should be rejected in a modern deployment.

Two signatures may appear. A response signature covers the whole response. An assertion signature covers one assertion. An SP must verify the element it uses. If both are present, verify both.

Finally, remember the limits. A signature proves integrity and origin. It does not prove that the assertion is fresh, intended for your SP, or free of malicious content. Audience, time, issuer, and replay checks remain required.

Study questions:

1. Why is canonicalization needed? Answer: XML has many equivalent serializations.
2. What is an enveloped signature? Answer: a signature inside the element it signs.
3. What does SignedInfo contain? Answer: methods, references, and digests.
4. Why use an enveloped transform? Answer: to remove the signature from signed data.
5. What does DigestValue compare? Answer: the computed digest of referenced data.
6. Is KeyInfo trusted? Answer: no.
7. Why reject duplicate identifiers? Answer: references become ambiguous.
8. What does exclusive canonicalization include? Answer: visibly used namespace declarations.
9. Which algorithms should be rejected? Answer: weak ones such as SHA-1 signatures.
10. Does a signature prove the assertion is fresh? Answer: no.

## Further case study: the signature that covered the wrong node

A signed response contains one assertion. An attacker inserts a second unsigned assertion with a different subject. The SP verifies the response signature, which covers the original assertion, and then reads the first assertion it finds in the document. Depending on document order, it may read the attacker's assertion.

This works because the verifier did not bind the signature result to the element it consumed. The signature was valid, but it protected a different node. This is the essence of signature wrapping.

A second case involves duplicate identifiers. Two elements share the same `ID`. A signature reference resolves to one of them, but the application reads the other. Again, validation succeeded on a different node.

A third case involves a key from `KeyInfo`. An attacker signs a forged assertion and includes their own certificate. The SP uses that certificate and accepts. The fix is to use only keys from metadata.

A fourth case accepts SHA-1 because an older partner requires it. Over time, this weakens every signature. An allowlist prevents the downgrade.

## Further operational checklist

1. Locate exactly one signature in the expected position.
2. Confirm the reference points to the element you will consume.
3. Reject duplicate identifiers.
4. Apply the enveloped transform.
5. Canonicalize with the declared method.
6. Recompute and compare the digest.
7. Verify SignatureValue with a metadata key.
8. Enforce an algorithm allowlist.
9. Bind the result to the exact node object.
10. Only then process the content.

## Further worked example

The following Python snippet shows how a verifier might confirm the reference before cryptographic work. It is teaching code and is `NOT_TESTED`.

```python
DS = "{http://www.w3.org/2000/09/xmldsig#}"

def reference_target(signed_element):
    sig = signed_element.find(f"{DS}Signature")
    if sig is None:
        return False
    info = sig.find(f"{DS}SignedInfo")
    ref = info.find(f"{DS}Reference")
    uri = ref.get("URI", "")
    if not uri.startswith("#"):
        return False
    return signed_element.get("ID") == uri[1:]
```

Purpose: to demonstrate reference binding. Prerequisites: Python 3.9 and a signed assertion. Installation: none. Execution: call with the assertion element. Expected output: a boolean. Error handling: missing nodes raise `AttributeError`. Security considerations: this is not a complete verifier; cryptography is required. Limitations: only one reference is handled. Testing: `NOT_TESTED`.

## Further integration notes

XML Signature is the basis of trust in [[11-Signing-and-Encryption-Certificates]], is attacked in [[27-XML-Signature-Wrapping]] and [[28-Signature-Validation-Errors]], and sits in the validation sequence at [[37-SAML-Assertion-Validation-Steps]]. Canonicalization and hashing belong to the Cryptography module.

## Further study questions

1. What does a signature provide? Answer: Integrity and authenticity.
2. What form does SAML use? Answer: Enveloped signatures.
3. Why canonicalize? Answer: To get a stable byte form.
4. Why an enveloped transform? Answer: To remove the signature from signed data.
5. Is KeyInfo trusted? Answer: No.
6. Why reject duplicate IDs? Answer: References become ambiguous.
7. What does a response signature cover? Answer: The response contents at signing time.
8. Which algorithms should be rejected? Answer: Weak ones such as SHA-1 signatures.
9. Does a signature hide content? Answer: No.
10. Does a signature prove freshness? Answer: No.
11. Why bind to the consumed node? Answer: To prevent wrapping attacks.
12. Must both signatures be checked when present? Answer: Yes.

## Final review: XML Signature

This final section consolidates the operational view of XML Signature. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What does a signature provide? Answer: Integrity and authenticity.
2. What form does SAML use? Answer: Enveloped signatures.
3. Why canonicalize? Answer: For a stable byte form.
4. Why an enveloped transform? Answer: To remove the signature from signed data.
5. Is KeyInfo trusted? Answer: No.
6. Why reject duplicate IDs? Answer: References become ambiguous.
7. What does a response signature cover? Answer: The response at signing time.
8. Which algorithms to reject? Answer: Weak ones such as SHA-1 signatures.
9. Does a signature hide content? Answer: No.
10. Does it prove freshness? Answer: No.
11. Why bind to the consumed node? Answer: To prevent wrapping.
12. Check both signatures? Answer: Yes.

## Signature implementation trade-offs

XML Signature gives integrity and authenticity, but it is easy to implement incorrectly. The verifier must resolve the reference to exactly one element and then consume that same element. A signature that verifies on one node while the application reads another provides no protection.

Canonicalization is the source of many interoperability failures. Two serializers may produce equivalent XML with different bytes. Canonicalization normalizes it. Exclusive canonicalization is common because it handles namespace declarations predictably when assertions move between documents.

Key selection is a trust decision. A message may carry a certificate, but that certificate is only a hint. Use keys from metadata. This single rule prevents a large class of forgery attacks.

Algorithm policy is another trust decision. Accept only algorithms you have reviewed. Weak digest or signature methods must be rejected even if a partner requests them.

### Additional review questions

1. What does a signature cover? Answer: A referenced node set.
2. What is a reference URI? Answer: A pointer to an identifier.
3. Why an enveloped transform? Answer: To remove the signature itself.
4. What is canonicalization? Answer: A standard form of XML.
5. What is exclusive c14n? Answer: Canonicalization using visibly used namespaces.
6. What is DigestValue? Answer: A hash of canonicalized data.
7. What is SignatureValue? Answer: The signature over SignedInfo.
8. Is KeyInfo trusted? Answer: No.
9. Why reject duplicate IDs? Answer: Ambiguous reference resolution.
10. What algorithm should be rejected? Answer: SHA-1 signatures.
11. Can a signature be on the response? Answer: Yes.
12. Can it be on the assertion? Answer: Yes.
13. Check both when present? Answer: Yes.
14. Does a signature hide content? Answer: No.
15. Does it prove freshness? Answer: No.
16. Does it prove audience? Answer: No.
17. Why bind to consumed node? Answer: To prevent wrapping.
18. What tool can verify XML Signature? Answer: xmlsec1.
19. Does xmlsec1 validate SAML context? Answer: No.
20. Why use maintained libraries? Answer: Canonicalization is subtle.

## Key takeaways

1. A signature provides integrity and authenticity over a referenced node set. It does not provide confidentiality.
2. SAML uses enveloped signatures, where the signature sits inside the element it signs.
3. Canonicalization converts XML into a stable form before hashing. Without it, equivalent documents would produce different digests.
4. Exclusive canonicalization is common because it handles namespace declarations predictably.
5. The enveloped transform removes the signature from the node set before the digest is computed.
6. KeyInfo is a hint. Use public keys from trusted metadata for verification.
7. Duplicate identifiers make reference resolution ambiguous and must be rejected.
8. Bind the verification result to the exact element the application consumes. This prevents wrapping attacks.
9. A response signature covers the response contents at signing time. An assertion signature covers one assertion.
10. Weak algorithms such as SHA-1 signatures must be rejected through an allowlist.
11. A signature does not prove that an assertion is fresh, intended for your SP, or free of unexpected content.
12. Use maintained libraries. Canonicalization and reference handling are too subtle for hand-written code.

## References

- [W3C XML Signature Syntax and Processing](https://www.w3.org/TR/xmldsig-core/) — W3C. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [W3C Exclusive XML Canonicalization](https://www.w3.org/TR/xml-exc-c14n/) — W3C. Accessed 2026-11-27.
