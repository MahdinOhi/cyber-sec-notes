---
title: Issuer and Subject
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - issuer
  - subject
  - subject-confirmation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML Assertion Schema
---

# Issuer and Subject

> [!info]+ Key idea
>
> The Issuer says who made an assertion. The Subject says who the assertion is about and how that subject is confirmed to the receiver. Both must be checked exactly; a valid signature alone does not make either field correct.

`Issuer` and `Subject` are the identity fields of an assertion. This note explains their exact structure and the validation that goes with them. It complements [[14-NameID]] and the structural reference in [[12-XML-Assertion-Structure]].

## 1. The Issuer element

`Issuer` is required in an assertion and optional in a protocol request or response. It is of type `NameIDType`, which means it may carry a text value and several attributes.

### 1.1 Text content

The text content of `Issuer` is normally the `entityID` of the issuing system. For example:

```xml
<saml:Issuer>https://idp.example.test/metadata</saml:Issuer>
```

The SP compares this string with the entity identifier of the IdP it expects. The comparison must be exact. Do not normalize the value by stripping a trailing slash or lowercasing it. Entity identifiers are case-sensitive strings.

### 1.2 Attributes

Because `Issuer` uses `NameIDType`, it may have the following attributes.

- `NameQualifier` — the security domain of the identifier.
- `SPNameQualifier` — the domain of the service provider for which the identifier was created.
- `Format` — a URI that describes the identifier format.
- `SPProvidedID` — an identifier previously provided by the service provider.

Most IdPs leave these attributes empty on `Issuer`. An SP should not require them. If an IdP uses a non-default format, the SP must understand it before relying on it.

### 1.3 Why issuer checking is separate from signature checking

A signature answers the question "who signed this XML?" The issuer field answers "who claims to have made this statement?" If the signer is trusted but the issuer text is a different entity, the assertion should be rejected. This prevents a trusted IdP from being tricked into making statements under another entity's name through configuration errors or confused deputies.

## 2. The Subject element

`Subject` identifies the principal. The schema allows two shapes.

1. An identifier (`BaseID`, `NameID`, or `EncryptedID`) followed by zero or more `SubjectConfirmation` elements.
2. One or more `SubjectConfirmation` elements with no top-level identifier.

The first shape is common in web SSO. The second is used when the subject is identified only inside each confirmation.

### 2.1 Identifier choices

| Element | Meaning |
|---|---|
| `BaseID` | An abstract base type. Concrete identifier types extend it. |
| `NameID` | The standard string identifier with a format. |
| `EncryptedID` | An identifier encrypted for the receiver. |

`BaseID` is abstract in the schema. Systems that need a new identifier type define a concrete type derived from `BaseIDAbstractType`. `NameID` is by far the most common. See [[14-NameID]].

### 2.2 SubjectConfirmation

A `SubjectConfirmation` says how the receiver can confirm that the subject is the one presenting the assertion. It has a required `Method` attribute. It may contain an identifier and a `SubjectConfirmationData` element.

SAML 2.0 defines several confirmation methods. The most important are the following.

| Method URI | Meaning |
|---|---|
| `urn:oasis:names:tc:SAML:2.0:cm:bearer` | Possession of the assertion is sufficient |
| `urn:oasis:names:tc:SAML:2.0:cm:holder-of-key` | The subject must prove possession of a key |
| `urn:oasis:names:tc:SAML:2.0:cm:sender-vouches` | The sender asserts the subject identity |

Web Browser SSO uses bearer confirmation. The SP must find at least one confirmation with the bearer method that passes all checks.

### 2.3 SubjectConfirmationData

`SubjectConfirmationData` carries the constraints on the confirmation. The schema defines these attributes.

- `NotBefore` — the earliest time the confirmation is valid.
- `NotOnOrAfter` — the time after which the confirmation is no longer valid.
- `Recipient` — the endpoint to which the assertion must be presented.
- `InResponseTo` — the request identifier this confirmation answers.
- `Address` — an optional network address of the subject.

For bearer confirmation, `Recipient` and `NotOnOrAfter` are especially important. `Recipient` stops the assertion from being used at a different endpoint. `NotOnOrAfter` limits the replay window. See [[30-Audience-and-Recipient-Validation]].

## 3. A complete example

The following XML shows an issuer and a subject with bearer confirmation. All identities are synthetic. The example is illustrative and `NOT_TESTED`.

```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                Version="2.0" ID="_a-5001"
                IssueInstant="2026-11-27T14:00:00Z">
  <saml:Issuer Format="urn:oasis:names:tc:SAML:2.0:nameid-format:entity">
    https://idp.example.test/metadata
  </saml:Issuer>
  <saml:Subject>
    <saml:NameID
        Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
        NameQualifier="https://idp.example.test/idp"
        SPNameQualifier="https://app.example.test/metadata">
      demo-dave-904
    </saml:NameID>
    <saml:SubjectConfirmation
        Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
      <saml:NameID
          Format="urn:oasis:names:tc:SAML:2.0:nameid-format:transient">
        short-lived-dave
      </saml:NameID>
      <saml:SubjectConfirmationData
          NotBefore="2026-11-27T13:59:30Z"
          NotOnOrAfter="2026-11-27T14:05:00Z"
          Recipient="https://app.example.test/saml/acs"
          InResponseTo="_req-5000"
          Address="192.0.2.22"/>
    </saml:SubjectConfirmation>
  </saml:Subject>
</saml:Assertion>
```

Notice that the `NameID` inside `SubjectConfirmation` differs from the top-level `NameID`. This is legal. The top-level identifier names the subject; the confirmation identifier may be a different, temporary value. Most IdPs use the same value in both places, but validators must not assume that.

## 4. Validation of issuer and subject

An SP performs the following checks.

1. The issuer text equals the expected IdP entity identifier exactly.
2. If an issuer format is present, the SP understands it.
3. The subject contains at least one usable identifier or confirmation.
4. At least one `SubjectConfirmation` uses the bearer method.
5. The confirmation data has a `Recipient` matching the receiving endpoint.
6. The confirmation data has a `NotOnOrAfter` time that has not passed.
7. The `InResponseTo` value matches a stored request, when present.
8. The identifier format is one the SP can map to a local account.

The diagram shows the decision path.

```mermaid
flowchart TD
  A["Assertion received"] --> B["Issuer equals expected entityID"]
  B --> C["Subject has identifier or confirmation"]
  C --> D["Bearer confirmation present"]
  D --> E["Recipient matches ACS URL"]
  E --> F["NotOnOrAfter valid"]
  F --> G["InResponseTo matches pending request"]
  G --> H["Map NameID to local account"]
  H --> I["Accept subject"]
```

Each node is a gate. A failure at any gate rejects the assertion. The diagram is illustrative and does not show signature validation, which happens earlier.

## 5. Holder-of-key confirmation

The holder-of-key method requires the subject to prove possession of a private key. The confirmation data then carries a `KeyInfo` element with the public key. This is defined by the `KeyInfoConfirmationDataType` restriction in the schema.

Holder-of-key is stronger than bearer because copying the assertion is not enough. The attacker also needs the private key. It is less common because browser flows do not naturally hold a suitable key. It appears more often in enhanced client or proxy scenarios.

## 6. Encrypted identifiers

If the subject identifier is sensitive, the IdP may send `EncryptedID`. It contains `EncryptedData` and optionally `EncryptedKey` elements from XML Encryption. The SP decrypts with its private key before mapping the subject. See [[20-XML-Encryption]].

## 7. Common errors

1. Comparing the issuer with a regular expression instead of an exact string.
2. Accepting any confirmation method because the signature is valid.
3. Ignoring the `Recipient` attribute.
4. Reading the top-level `NameID` when only a confirmation identifier exists.
5. Treating `Address` as proof of location. It is only a hint.
6. Accepting a confirmation with no time limit.
7. Mapping a transient identifier to a permanent account key.

## 8. Inspecting subject fields in Python

The following snippet extracts issuer and subject data from an assertion. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
root = ET.parse("assertion.xml").getroot()

print("Issuer:", (root.findtext(f"{S}Issuer") or "").strip())
subject = root.find(f"{S}Subject")
if subject is None:
    print("No subject")
else:
    name_id = subject.find(f"{S}NameID")
    print("NameID:", (name_id.text or "").strip() if name_id is not None else None)
    for confirmation in subject.findall(f"{S}SubjectConfirmation"):
        data = confirmation.find(f"{S}SubjectConfirmationData")
        print("Method:", confirmation.get("Method"))
        print("Recipient:", data.get("Recipient") if data is not None else None)
```

Purpose: to display the identity fields that a validator will check.

Prerequisites: Python 3.9 or later and an assertion file.

Installation: none.

Execution: `python inspect_subject.py`.

Expected output format: an issuer line, a NameID line, and one pair of lines per confirmation.

Error handling: malformed XML raises `ParseError`. Missing elements print `None`.

Security considerations: the snippet does not validate signatures or times.

Limitations: encrypted identifiers are not decrypted.

Testing: `NOT_TESTED`.

## 9. Relationship to other notes

[[14-NameID]] explains identifier formats in detail. [[30-Audience-and-Recipient-Validation]] and [[31-InResponseTo-Validation]] cover the context checks. [[20-XML-Encryption]] explains encrypted identifiers. [[37-SAML-Assertion-Validation-Steps]] places these checks in the full order.

## 10. Exact comparison and its importance

Issuer and audience values are URIs, but they are not URLs in the operational sense. They are names. A name comparison must be exact, including case, trailing slashes, and percent encoding. Two systems that treat `https://app.example.test` and `https://app.example.test/` as equivalent will disagree with a system that treats them as different.

Normalization is tempting but dangerous. Lowercasing a string may make a look-alike identifier match a trusted one. Removing a trailing slash may collapse two distinct entities into one. Add query parameters or fragments, and the space of near-collisions grows further. The safest rule is byte-for-byte equality after the XML parser has resolved character references.

This rule applies to request issuers, response issuers, audience values, destination values, and recipient values. A single comparison helper used everywhere reduces mistakes. Avoid scattering string comparisons through the codebase.

## 11. Confirmation method selection

An assertion may contain several `SubjectConfirmation` elements. The SP must find one that it can use. For web SSO, that means bearer with valid data.

A confirmation may carry its own identifier, which can differ from the top-level identifier. The SP should not assume they are equal. If the identifier inside the confirmation is transient and the top-level one is persistent, use the top-level one for account mapping and the confirmation one only as context.

If no confirmation has an acceptable method, reject the assertion. A signature over an assertion with an unknown confirmation method does not make it usable. The method tells the receiver what it must do to confirm the subject. If the receiver cannot do that, it must not proceed.

Holder-of-key confirmation is the main alternative. It requires a key in the confirmation data and proof of possession. Most browser deployments do not use it because browsers do not naturally hold a suitable key. It appears in enhanced client scenarios.

## 12. Context values in confirmation data

`SubjectConfirmationData` carries several context values.

`Recipient` names the endpoint where the assertion must be presented. With bearer confirmation, this is the ACS URL. A mismatch means the assertion was intended for another endpoint.

`InResponseTo` links the confirmation to a request. It should match the value on the response. A mismatch between the two is a strong signal of tampering.

`NotBefore` and `NotOnOrAfter` limit the confirmation window. Both must be checked, with a small clock skew.

`Address` is a hint about the subject's network address. It is not proof of identity or location. NAT, VPNs, and mobile networks make it unreliable. Do not use it as an access control decision on its own.

## 13. Encrypted identifiers in the subject

A subject identifier can be encrypted. The `EncryptedID` element contains XML Encryption structures. The SP decrypts with its private key before it can map the subject.

Decryption must happen before identifier comparison. An encrypted NameID cannot be compared with a local account record. After decryption, the SP still checks the format and qualifiers, because encryption does not change the meaning of the identifier.

If the deployment expects encrypted identifiers, the absence of `EncryptedID` should be a rejection. Falling back to cleartext weakens the privacy goal.

## 14. Study questions and answers

Question one: what does the issuer value normally contain? Answer: the entity identifier of the system that made the statement. It should match the expected IdP from metadata.

Question two: why is issuer checking separate from signature checking? Answer: a valid signature proves who signed, but the issuer text might name a different entity. Both must agree.

Question three: what is the most common confirmation method in web SSO? Answer: bearer, identified by `urn:oasis:names:tc:SAML:2.0:cm:bearer`.

Question four: can the identifier inside a confirmation differ from the top-level identifier? Answer: yes. The schema allows it, and validators must not assume equality.

Question five: which confirmation data attributes are critical for bearer? Answer: `Recipient`, `NotOnOrAfter`, and `InResponseTo` when present.

Question six: is the `Address` attribute a security control? Answer: no. It is a hint. Network address translation makes it unreliable.

Question seven: what must happen before an encrypted identifier can be mapped? Answer: it must be decrypted with the SP's private key.

Question eight: what should a validator do with an unknown confirmation method? Answer: reject the assertion. An unrecognized method means the receiver cannot confirm the subject.

Question nine: why should issuer comparison be exact? Answer: because entity identifiers are names, and near matches can belong to different entities.

Question ten: can an assertion contain more than one subject confirmation? Answer: yes. The SP must find at least one usable one.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Issuer` | Identifies the statement maker |
| `Subject` | Identifies the principal |
| `BaseID` | Abstract identifier base |
| `NameID` | String identifier with format |
| `EncryptedID` | Encrypted identifier |
| `SubjectConfirmation` | Method of confirming the subject |
| `Bearer` | Possession-based confirmation |
| `Holder-of-key` | Key-possession confirmation |
| `Recipient` | Intended endpoint |
| `Address` | Optional network hint |

| Common mistake | Correct approach |
|---|---|
| Normalizing issuer strings | Compare exactly |
| Assuming confirmation identifiers match | Read both independently |
| Trusting the Address hint | Do not use it alone for access control |
| Accepting unknown confirmation methods | Reject |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does Issuer normally contain?

   Answer: The IdP entity identifier.

2. Why compare issuer exactly?

   Answer: Near matches can name different entities.

3. What is the common confirmation method?

   Answer: Bearer.

4. Can a confirmation carry a different identifier?

   Answer: Yes.

5. Which confirmation fields are critical?

   Answer: Recipient, NotOnOrAfter, and InResponseTo.

6. Is Address a security control?

   Answer: No. It is only a hint.

7. What must happen to an encrypted identifier first?

   Answer: It must be decrypted.

8. What if no confirmation is usable?

   Answer: Reject the assertion.

9. Can an assertion have several confirmations?

   Answer: Yes.

10. What does holder-of-key require?

   Answer: Proof of possession of a key.

11. Why is the issuer check separate from the signature?

   Answer: They answer different questions.

12. What does SPNameQualifier scope?

   Answer: The SP domain for an identifier.

## Further case study: a mocked issuer

A service provider receives a response whose signature verifies with the key of a trusted IdP. The issuer text in the assertion reads `https://idp.example.test` while the expected entity identifier is `https://idp.example.test/idp`. Everything else looks correct. The SP compares the issuer loosely by checking whether one string contains the other, and accepts the login.

This is a real class of bug. The signature is genuine, so the IdP did create the assertion. But the issuer value names a different entity, perhaps a test instance. A loose comparison lets a statement from one system be treated as a statement from another. The fix is exact string equality against the configured entity identifier.

A second variation involves the subject. The assertion has no top-level identifier, only a `SubjectConfirmation` with a bearer method and valid data. The SP reads only the top-level `NameID`, finds nothing, and rejects a valid assertion. The correct code searches both shapes allowed by the schema.

A third variation has two confirmations. The first uses an unknown method and the second uses bearer with correct data. Code that reads the first confirmation rejects a valid assertion. Code that reads the last one might accept an unusable one. The correct approach evaluates all confirmations and accepts if any is usable.

The lesson is that field-level correctness is not enough. The comparison and selection logic around those fields must also be exact and complete.

## Further operational checklist

1. Confirm that the issuer comparison uses exact equality, with no normalization.
2. Confirm that the expected issuer comes from trusted metadata, not configuration typed by hand in several places.
3. Confirm that both subject shapes are handled: identifier plus confirmations, and confirmations alone.
4. Confirm that all confirmations are evaluated and at least one usable bearer is required.
5. Confirm that confirmation data carries `Recipient`, `NotOnOrAfter`, and `InResponseTo` where expected.
6. Confirm that `Recipient` is compared exactly with the receiving endpoint.
7. Confirm that an identifier inside a confirmation is not assumed to equal the top-level identifier.
8. Confirm that encrypted identifiers are decrypted before mapping.
9. Confirm that the `Address` attribute is not used as an access control decision.
10. Confirm that the issuer and subject values are logged as identifiers without full personal data.

Each item maps to a rejection condition. A validator that fails to implement one of them has a gap.

## Further worked example

The following function illustrates the selection logic without performing cryptography. It is teaching code and is `NOT_TESTED`.

```python
S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
BEARER = "urn:oasis:names:tc:SAML:2.0:cm:bearer"

def usable_subject(subject, expected_recipient, now):
    top = subject.find(f"{S}NameID")
    confirmations = subject.findall(f"{S}SubjectConfirmation")
    if top is None and not confirmations:
        return None
    for confirmation in confirmations:
        if confirmation.get("Method") != BEARER:
            continue
        data = confirmation.find(f"{S}SubjectConfirmationData")
        if data is None:
            continue
        if data.get("Recipient") != expected_recipient:
            continue
        if data.get("NotOnOrAfter") is None:
            continue
        return top, confirmation
    return None
```

Purpose: to show that every confirmation is evaluated. Prerequisites: Python 3.9 or later and a time comparison helper. Installation: none. Execution: call the function from a test harness with synthetic XML. Expected output: a tuple of the identifier and usable confirmation, or None. Error handling: a malformed time raises `ValueError` in the helper. Security considerations: signature validation is not shown and is required. Limitations: encrypted identifiers and holder-of-key are not handled. Testing: `NOT_TESTED`.

## Further integration notes

Issuer and subject checks belong between signature verification and session creation. They appear in [[37-SAML-Assertion-Validation-Steps]] at that point. Identifier formats are explained in [[14-NameID]], time values in [[16-NotBefore-and-NotOnOrAfter]], and replay linkage in [[31-InResponseTo-Validation]]. The structural rules come from [[12-XML-Assertion-Structure]]. Do not repeat those explanations here; follow the links when a detail is needed.

## Further study questions

1. What happens if the issuer value is a different but similar string? Answer: Reject. Entity identifiers are exact names.
2. Can a subject have no top-level identifier? Answer: Yes, if confirmations are present.
3. How many confirmations may there be? Answer: One or more, and any usable one suffices.
4. What is a bearer confirmation? Answer: Possession of the assertion is sufficient within its constraints.
5. What does Recipient protect against? Answer: Use of the assertion at a different endpoint.
6. Should Address block a login? Answer: No. It is a hint.
7. What must be done before mapping an encrypted identifier? Answer: Decrypt it.
8. Why evaluate all confirmations? Answer: The first may be unusable while a later one is valid.
9. Is the issuer from metadata or from the message? Answer: The expected value comes from metadata.
10. Can an identifier in a confirmation differ from the top-level one? Answer: Yes.
11. What does holder-of-key require? Answer: Proof of possession of a key.
12. When is a subject rejected? Answer: When no usable confirmation exists.

## Advanced topics

### Threat analysis

Issuer confusion occurs when a statement from one entity is treated as coming from another. Exact comparison prevents it. Loose matching with substrings or normalization is dangerous.

Subject confusion occurs when the wrong identifier is used. An assertion may have a top-level identifier and a different one in the confirmation. Code that assumes equality can map the wrong account.

Confirmation bypass occurs when a validator ignores the method or the data. An unknown method means the receiver cannot confirm the subject. A missing recipient check lets the assertion be used elsewhere.

Encrypted identifiers must be decrypted before comparison. Address is only a hint and must not be an access control decision.

### Implementation patterns

Use one comparison helper for issuer, audience, destination, and recipient. Apply exact equality everywhere.

Handle both subject shapes. Evaluate all confirmations and accept if any is usable. Require bearer data with recipient and an upper time bound.

Decrypt identifiers before mapping. Read qualifiers when they are part of the agreement.

Log issuer and identifier format. Avoid logging full values when they are personal data.

### Troubleshooting guide

If an issuer is rejected unexpectedly, compare strings character by character. A trailing slash is often the cause.

If a subject is missing, check whether the assertion uses only confirmations.

If a confirmation is rejected, check the method and the recipient value.

If account mapping fails, check the identifier format and whether it is encrypted.

If a login is accepted for the wrong user, inspect all confirmations and identifiers in the document.

### Extended review questions

1. What does Issuer identify? Answer: The statement maker.
2. Why exact comparison? Answer: Near matches can name other entities.
3. Can a subject lack an identifier? Answer: Yes, if confirmations exist.
4. How many confirmations? Answer: One or more.
5. Which method is common? Answer: Bearer.
6. What does Recipient check? Answer: The intended endpoint.
7. Is Address authoritative? Answer: No.
8. What about encrypted IDs? Answer: Decrypt before mapping.
9. Why evaluate all confirmations? Answer: The first may be unusable.
10. Can identifiers differ? Answer: Yes.
11. What is holder-of-key? Answer: A key-possession method.
12. When do you reject a subject? Answer: When no confirmation is usable.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [W3C XML Encryption Syntax and Processing](https://www.w3.org/TR/xmlenc-core/) — W3C. Accessed 2026-11-27.
