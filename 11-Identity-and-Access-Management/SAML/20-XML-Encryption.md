---
title: XML Encryption
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - xml-encryption
  - confidentiality
  - attributes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - W3C XML Encryption Syntax and Processing
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Metadata
---

# XML Encryption

> [!info]+ Key idea
>
> XML Encryption provides confidentiality for sensitive SAML content. The sender encrypts data with the recipient's public key from metadata, and the recipient decrypts it with its private key before validation.

Signatures prove who wrote an assertion, but they do not hide it. When an assertion contains sensitive attributes, SAML can encrypt parts of it. This note explains the encrypted element types, the structure, and the decryption process. See [[19-XML-Signature]] for the complementary integrity mechanism.

## 1. Why encrypt

A SAML response passes through the user's browser. Anyone who can observe that browser, or who gains access to browser history or logs, may see the XML. Encryption protects the content from observers.

Encryption is most useful for the following.

- Sensitive attributes such as national identifiers or health information.
- The subject identifier when it is itself sensitive.
- A whole assertion when all its content is confidential.

Encryption does not replace TLS. TLS protects the connection. Encryption protects the data after it arrives and while it is stored or forwarded.

## 2. Encrypted element types

SAML defines three encrypted wrappers.

| Element | Wraps |
|---|---|
| `EncryptedAssertion` | A complete assertion |
| `EncryptedID` | A subject identifier |
| `EncryptedAttribute` | A single attribute |

Each wrapper has the same structure. It contains an `EncryptedData` element from the XML Encryption specification, followed by zero or more `EncryptedKey` elements.

```xml
<saml:EncryptedAssertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
  <xenc:EncryptedData Type="http://www.w3.org/2001/04/xmlenc#Element">
    <xenc:EncryptionMethod
        Algorithm="http://www.w3.org/2001/04/xmlenc#aes128-cbc"/>
    <xenc:CipherData>
      <xenc:CipherValue>SYNTHETIC_CIPHERTEXT</xenc:CipherValue>
    </xenc:CipherData>
  </xenc:EncryptedData>
  <xenc:EncryptedKey>
    <xenc:EncryptionMethod
        Algorithm="http://www.w3.org/2001/04/xmlenc#rsa-oaep-mgf1p"/>
    <xenc:CipherData>
      <xenc:CipherValue>SYNTHETIC_ENCRYPTED_KEY</xenc:CipherValue>
    </xenc:CipherData>
  </xenc:EncryptedKey>
</saml:EncryptedAssertion>
```

This example is illustrative and `NOT_TESTED`. The algorithms shown are identifiers defined by the XML Encryption specification. A real implementation must check which algorithms it supports.

## 3. Hybrid encryption

XML Encryption normally uses a hybrid scheme.

1. The sender generates a random symmetric key, often called a data key.
2. The sender encrypts the XML content with the data key using a symmetric algorithm such as AES.
3. The sender encrypts the data key with the recipient's public key from metadata.
4. Both the ciphertext and the encrypted data key travel in the message.

The recipient reverses the process. It decrypts the data key with its private key, then decrypts the content.

Hybrid encryption is efficient because asymmetric operations are slow for large data. It also lets one encrypted key serve several encrypted data elements when appropriate.

## 4. Key selection

The sender chooses the recipient's encryption key from metadata. The `KeyDescriptor` with `use="encryption"` provides the certificate. Some metadata also lists `EncryptionMethod` elements to advertise supported algorithms.

> [!warning]+ Do not use the signing key for encryption
>
> A signing key and an encryption key have different purposes. Using one key for both can create cryptographic weaknesses and makes rotation harder. Publish separate keys and select the one marked for encryption.

## 5. Decryption procedure

The SP follows these steps.

1. Find the encrypted element in the parsed XML.
2. Confirm that an expected encrypted element exists, or reject if the deployment requires encryption.
3. Read `EncryptedKey` and decrypt the data key with the SP's private key.
4. Read `EncryptedData`, note the algorithm, and decrypt the ciphertext with the data key.
5. Parse the resulting plaintext XML.
6. Validate the decrypted content exactly as if it had arrived in cleartext.

Decryption does not make content trustworthy. An attacker may encrypt a forged assertion with the SP's public key, which is published in metadata. Signature validation is still required.

## 6. Sign and encrypt together

When both operations are used, the usual order is sign first, then encrypt. The IdP signs the assertion, then encrypts the signed assertion. The SP decrypts first, then verifies the signature on the decrypted XML.

```mermaid
flowchart TD
  A["IdP builds assertion"] --> B["IdP signs assertion"]
  B --> C["IdP encrypts assertion for SP"]
  C --> D["Browser carries EncryptedAssertion"]
  D --> E["SP decrypts with private key"]
  E --> F["SP verifies signature on plaintext"]
  F --> G["SP validates conditions and context"]
```

The diagram shows why decryption must come first. The signature is inside the encrypted content. A verifier cannot inspect it until decryption succeeds.

## 7. What remains visible

Encrypting an assertion does not hide everything.

- The response envelope still shows the issuer, status, and `InResponseTo`.
- The HTTP headers and URLs remain visible.
- Message sizes and timing remain observable.
- The fact that a SAML login happened is still clear.

If metadata such as the issuer must also be hidden, a different transport-level design is needed. In practice most deployments encrypt only the sensitive assertion content.

## 8. Algorithm and implementation safety

Use maintained XML security libraries. Do not implement encryption primitives from scratch. The Cryptography domain `04-Cryptography/` explains the underlying algorithms but production code should rely on libraries such as xmlsec or a maintained SAML framework.

Reject weak algorithms. Block processing limits must be set so that a tiny ciphertext does not cause excessive memory use. Parse decrypted XML with the same safe parser settings used for the outer document. See [[35-XXE]].

## 9. Inspecting encrypted elements in Python

The following snippet lists encrypted elements and their algorithms. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
X = "{http://www.w3.org/2001/04/xmlenc#}"

root = ET.parse("response.xml").getroot()
for tag in ("EncryptedAssertion", "EncryptedID", "EncryptedAttribute"):
    for node in root.iter(f"{S}{tag}"):
        print("Element:", tag)
        for method in node.iter(f"{X}EncryptionMethod"):
            print("  Algorithm:", method.get("Algorithm"))
        ciphers = list(node.iter(f"{X}CipherValue"))
        print("  CipherValue nodes:", len(ciphers))
```

Purpose: to see which parts of a message are encrypted and with which algorithms.

Prerequisites: Python 3.9 or later and a response file.

Installation: none.

Execution: `python inspect_encryption.py`.

Expected output format: an element line, algorithm lines, and a cipher count line.

Error handling: malformed XML raises `ParseError`. Missing elements produce no output.

Security considerations: the snippet does not decrypt anything. It does not validate signatures. Ciphertext must not be treated as plaintext.

Limitations: it does not show which key is selected or whether the algorithms are safe.

Testing: `NOT_TESTED`.

## 10. Common mistakes

1. Encrypting without signing, leaving authenticity unchecked.
2. Verifying a signature before decrypting, which cannot work.
3. Using the signing certificate for encryption.
4. Accepting weak encryption algorithms from the message.
5. Treating decrypted attributes as trusted without validation.
6. Forgetting that the outer response remains visible.

## 11. Relationship to other notes

[[11-Signing-and-Encryption-Certificates]] covers the keys in metadata. [[19-XML-Signature]] covers integrity. [[12-XML-Assertion-Structure]] shows where encrypted elements appear. [[18-Attribute-Statements]] explains encrypted attributes.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `EncryptedAssertion` | Encrypted assertion wrapper |
| `EncryptedID` | Encrypted identifier |
| `EncryptedAttribute` | Encrypted attribute |
| `EncryptedData` | XML Encryption data structure |
| `EncryptedKey` | Encrypted symmetric key |
| `CipherValue` | Encrypted bytes |
| `EncryptionMethod` | Algorithm identifier |
| `Data key` | Random symmetric key |
| `Hybrid encryption` | Asymmetric key wrapping plus symmetric data encryption |
| `Decryption` | Recovering plaintext |

| Common mistake | Correct approach |
|---|---|
| Encrypting without signing | Sign first, then encrypt |
| Verifying before decrypting | Decrypt first |
| Using the signing key for encryption | Use the encryption key |
| Accepting weak algorithms | Enforce an allowlist |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does encryption provide?

   Answer: Confidentiality.

2. Which three encrypted wrappers exist?

   Answer: EncryptedAssertion, EncryptedID, EncryptedAttribute.

3. What is hybrid encryption?

   Answer: A symmetric data key wrapped by a public key.

4. Which key does the sender use?

   Answer: The recipient's encryption key from metadata.

5. What order is used with signing?

   Answer: Sign first, then encrypt.

6. What order is used at the receiver?

   Answer: Decrypt first, then verify.

7. Does encryption prove origin?

   Answer: No.

8. What remains visible?

   Answer: The response envelope, headers, URLs, and sizes.

9. Why keep TLS?

   Answer: It protects the transport connection.

10. Why limit decrypted XML size?

   Answer: To avoid resource exhaustion.

11. Can an attacker encrypt a forged assertion with the public key?

   Answer: Yes, which is why signatures are still required.

12. Where are encryption algorithms advertised?

   Answer: In EncryptionMethod within KeyDescriptor.

## Deep review of XML Encryption

XML Encryption provides confidentiality, a property that signatures do not provide. A signed assertion can be read by anyone who sees the XML. Encryption hides selected parts of it.

SAML defines three encrypted wrappers. `EncryptedAssertion` hides an entire assertion. `EncryptedID` hides a subject identifier. `EncryptedAttribute` hides one attribute. Each wrapper contains `EncryptedData` and optionally `EncryptedKey`, both defined by the XML Encryption specification.

The usual scheme is hybrid. A random symmetric data key encrypts the XML content quickly. The data key is then encrypted with the recipient's public key from metadata. Both pieces travel together. The recipient decrypts the data key with its private key, then decrypts the content.

The order of operations matters. The sender signs first, then encrypts. The receiver decrypts first, then verifies the signature. The signature is inside the encrypted content, so it cannot be inspected until decryption succeeds.

Key selection uses the `KeyDescriptor` marked for encryption in metadata. The signing key should not be reused for encryption. During rotation, the recipient keeps the old private key available until no encrypted messages using it can arrive.

Encryption does not prove origin. An attacker can encrypt a forged assertion with the public key, which is published. Signature validation is still required. Encryption also does not hide everything. The response envelope, headers, URLs, message sizes, and timing remain visible.

Implementation safety matters. Use maintained libraries rather than writing cryptographic primitives. Reject weak algorithms. Limit decrypted size and parse decrypted XML with the same safe settings used for the outer document.

Study questions:

1. What property does encryption add? Answer: confidentiality.
2. Which three wrappers does SAML define? Answer: EncryptedAssertion, EncryptedID, EncryptedAttribute.
3. What is hybrid encryption? Answer: a symmetric data key wrapped with a public key.
4. Which key does the sender use? Answer: the recipient's encryption key from metadata.
5. What order is used at the sender? Answer: sign, then encrypt.
6. What order is used at the receiver? Answer: decrypt, then verify.
7. Does encryption prove origin? Answer: no.
8. What remains visible? Answer: the outer envelope, headers, URLs, sizes, and timing.
9. Why keep TLS? Answer: encryption does not protect the transport connection itself.
10. Why limit decrypted XML size? Answer: to prevent resource exhaustion.


## Advanced design considerations

Encryption in SAML is optional in most profiles, which means a deployment must decide deliberately whether to use it. The decision should be driven by the sensitivity of the attributes and the trustworthiness of the path between the IdP and the SP. Because the response passes through a browser, any party with access to that browser or its logs may see the XML. Encryption protects the content after it is received and while it is stored.

A deployment that encrypts assertions must still sign them. These are independent controls. A common mistake is to assume that encryption provides authenticity because only the recipient can decrypt. That reasoning fails because the recipient's public key is published in metadata. Anyone can encrypt a message for the recipient. Signing is what proves who created it.

Key selection deserves care. The sender uses the `KeyDescriptor` marked for encryption. During rotation, a recipient may publish two encryption keys. The sender chooses one, often the newest. The recipient must keep the corresponding private keys available until no messages encrypted with the old key can arrive. Removing an old private key too early produces decryption failures that look like signature failures.

Algorithm choice is another decision. The `EncryptionMethod` element in metadata advertises algorithms the entity supports. A sender should honour those advertisements. A receiver should enforce its own allowlist rather than accepting whatever the message requests. Weak symmetric algorithms or obsolete key wrapping methods should be rejected.

The scope of encryption is a design choice. Encrypting the whole assertion hides the subject, conditions, and statements. Encrypting only one attribute hides that value but leaves the rest visible. Encrypting the identifier protects privacy but complicates account mapping until decryption occurs. Most deployments encrypt either the assertion or selected attributes.

Operationally, decryption failures need good logging. Log which encrypted element failed and which key was selected, but never log plaintext or ciphertext by default. A spike in decryption failures often means a key changed at one side.

## Further case study: the missing private key

A federation adds encryption for a sensitive attribute. The IdP begins encrypting the attribute with the SP's published encryption key. The SP has been configured with only a signing key and does not have the matching private key. Every login fails at decryption.

Because decryption happens before signature verification in this flow, the SP cannot even check the signature. The failure appears as a generic login error. Investigation requires reading logs on both sides and comparing the certificate in metadata with the keys the SP actually holds.

The fix is to generate an encryption key pair for the SP, publish the public half in a `KeyDescriptor` marked for encryption, and load the private half into the SP. The IdP then selects that key. A lab should test this sequence before production use.

A related failure occurs after rotation. The SP publishes a new encryption key but discards the old private key. The IdP continues using the old key for one more day because its metadata cache has not refreshed. Decryption fails during that day. The correct sequence keeps the old private key until every sender has refreshed.

## Further operational checklist

1. Confirm that signing and encryption keys are separate.
2. Confirm that the IdP selects the encryption key from metadata.
3. Confirm that the SP holds the matching private key.
4. Confirm that an allowlist restricts encryption algorithms.
5. Confirm that decryption happens before signature verification.
6. Confirm that expected encrypted elements are required when policy demands them.
7. Confirm that decrypted XML is parsed with safe settings.
8. Confirm that decrypted size is bounded.
9. Confirm that plaintext attributes are still validated.
10. Confirm that logs contain outcomes but not values.

## Further worked example

The following Python snippet shows how an SP might discover which encryption algorithms an entity advertises. It uses only the standard library and is `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

MD = "{urn:oasis:names:tc:SAML:2.0:metadata}"
root = ET.parse("sp-metadata.xml").getroot()
for desc in root.iter(f"{MD}KeyDescriptor"):
    if desc.get("use") != "encryption":
        continue
    for method in desc.iter(f"{MD}EncryptionMethod"):
        print("Advertised algorithm:", method.get("Algorithm"))
```

Purpose: to confirm which algorithms a partner advertises. Prerequisites: Python 3.9 and a metadata file. Installation: none. Execution: `python check_algorithms.py`. Expected output: one line per advertised algorithm. Error handling: malformed XML raises `ParseError`. Security considerations: an advertisement is not a guarantee; enforce your own policy. Limitations: the snippet does not validate the metadata signature. Testing: `NOT_TESTED`.

## Further integration notes

Encryption connects to certificate management in [[11-Signing-and-Encryption-Certificates]], to attribute sensitivity in [[18-Attribute-Statements]], to identifier privacy in [[14-NameID]], and to parser safety in [[35-XXE]]. Signature verification remains covered by [[19-XML-Signature]].

## Further study questions

1. Does encryption prove who created a message? Answer: No. It only hides content.
2. Which key does the sender use? Answer: The recipient's encryption key from metadata.
3. What happens if the recipient lacks the private key? Answer: Decryption fails and no login occurs.
4. Why keep old private keys during rotation? Answer: Senders may still use the old key.
5. What order is used at the receiver? Answer: Decrypt, then verify.
6. Can only one attribute be encrypted? Answer: Yes, using EncryptedAttribute.
7. Why enforce an algorithm allowlist? Answer: To reject weak algorithms.
8. What remains visible after encryption? Answer: The response envelope, headers, URLs, and sizes.
9. Should plaintext be logged? Answer: No.
10. Must decrypted content be validated? Answer: Yes.
11. Why bound decrypted size? Answer: To prevent resource exhaustion.
12. Is metadata advertising trustworthy? Answer: Treat it as a hint; keep local policy.

## Final review: XML Encryption

This final section consolidates the operational view of XML Encryption. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What does encryption provide? Answer: Confidentiality.
2. Which wrappers exist? Answer: EncryptedAssertion, EncryptedID, EncryptedAttribute.
3. What is hybrid encryption? Answer: Symmetric data key wrapped by a public key.
4. Which key does the sender use? Answer: Recipient encryption key from metadata.
5. Sender order? Answer: Sign, then encrypt.
6. Receiver order? Answer: Decrypt, then verify.
7. Does encryption prove origin? Answer: No.
8. What remains visible? Answer: Envelope, headers, URLs, sizes.
9. Why keep TLS? Answer: It protects the connection.
10. Why bound decrypted size? Answer: Resource exhaustion.
11. Must decrypted content be validated? Answer: Yes.
12. Is metadata advertising authoritative? Answer: No; keep local policy.

## Encryption implementation trade-offs

Encryption scope is the first decision. Encrypting a whole assertion gives the strongest confidentiality but complicates debugging and processing. Encrypting one attribute protects the most sensitive value while leaving the rest readable. Choose based on the data, not on convenience.

Key management is the second decision. The sender uses the recipient's public key from metadata. The recipient must hold the matching private key. Rotation must keep old decryption keys available until no old messages can arrive.

Ordering is the third decision. Sign before encrypting. Decrypt before verifying. Getting this wrong produces either invalid signatures or unreadable content.

Implementation safety is the fourth decision. Use maintained libraries. Bound input and output sizes. Parse decrypted XML with safe settings. Encryption does not remove the need for validation.

### Additional review questions

1. What property does encryption add? Answer: Confidentiality.
2. Which wrapper hides a whole assertion? Answer: EncryptedAssertion.
3. Which hides an identifier? Answer: EncryptedID.
4. Which hides one attribute? Answer: EncryptedAttribute.
5. What structures do wrappers contain? Answer: EncryptedData and optional EncryptedKey.
6. What is hybrid encryption? Answer: Symmetric data key plus public-key wrapping.
7. Where does the sender get the key? Answer: From recipient metadata.
8. Which KeyDescriptor use? Answer: encryption.
9. Sign before or after encrypt? Answer: Before.
10. Decrypt before or after verify? Answer: Before.
11. Does encryption prove origin? Answer: No.
12. What remains visible? Answer: Envelope, headers, URLs.
13. Why keep TLS? Answer: Connection protection.
14. Why bound decrypted size? Answer: Resource limits.
15. Why enforce an allowlist? Answer: Weak algorithms.
16. Should plaintext be logged? Answer: No.
17. Must decrypted content be validated? Answer: Yes.
18. How long keep old private keys? Answer: Until old messages cannot arrive.
19. Can a forged message be encrypted with the public key? Answer: Yes.
20. Why use maintained libraries? Answer: Cryptographic primitives are error-prone.

## Key takeaways

1. Encryption provides confidentiality. It does not prove who created the message.
2. SAML defines EncryptedAssertion, EncryptedID, and EncryptedAttribute for different scopes of protection.
3. Hybrid encryption uses a random symmetric data key wrapped with the recipient's public key.
4. The sender selects the recipient's encryption key from metadata, using the KeyDescriptor marked for encryption.
5. Sign first, then encrypt. The receiver decrypts first, then verifies the signature.
6. Keep signing and encryption keys separate. Rotation risks and purposes differ.
7. During rotation, keep old private keys until no messages encrypted with them can arrive.
8. Reject weak algorithms with an allowlist instead of accepting whatever the message requests.
9. Encryption leaves the response envelope, headers, URLs, sizes, and timing visible.
10. Bound decrypted size and parse decrypted XML with safe settings.
11. Decrypted content must still pass signature, audience, time, and replay validation.
12. Log outcomes and key identifiers, never plaintext or ciphertext.

## References

- [W3C XML Encryption Syntax and Processing](https://www.w3.org/TR/xmlenc-core/) — W3C. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
