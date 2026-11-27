---
title: XML Signature Wrapping
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - xml-signature
  - xsw
  - assertion-security
  - attack
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# XML Signature Wrapping

> [!info]+ Key idea
>
> XML Signature Wrapping (XSW) is an attack where an attacker changes the structure of a signed SAML message so that the signature validator checks one element while the application reads a different, attacker-controlled element. The signature is mathematically valid, but it no longer protects the data the application actually trusts.

## 1. Introduction: why a valid signature can still lie

SAML 2.0 relies on XML Signature (XMLDSig) to protect the integrity and authenticity of assertions and protocol messages. A service provider (SP) receives a `<samlp:Response>` from an identity provider (IdP), verifies the digital signature, and then reads the attributes inside to build a user session. The natural assumption is that "signature verified" means "every value I read was signed." In SAML, that assumption is false unless the implementation is careful.

XML Signature is not attached as a single blob at the end of a file. It is an XML element (`<ds:Signature>`) that lives inside the same document as the data it signs. A `<ds:Reference>` inside the signature points to the signed data using a URI such as `#_a1b2c3`, where `_a1b2c3` is the value of an `ID` attribute on the signed element. Verification therefore involves two separate questions:

1. Which element does the signature reference and verify?
2. Which element does the SAML application later read?

In many implementations these two questions are answered by different code. The XML security library resolves the reference by ID and verifies the cryptographic digest and signature. The SAML application then finds the assertion it wants by position, by element name, or by a simple search. If an attacker can make those two paths select different elements, the attacker gets a valid signature on harmless data and full control over the data that the application trusts. That is the essence of XML Signature Wrapping.

> [!warning]+ Authorized practice only
>
> The examples on this page are for local labs and authorized assessments. Never send crafted SAML messages to a production identity provider. Use synthetic identities and isolated systems. The attacker steps are described so defenders can test their own SP. See [[38-Local-IdP-SP-Setup]] for a safe environment.

The attack is not theoretical. Somorovsky and colleagues analysed 14 major SAML frameworks in 2012 and found critical wrapping vulnerabilities in 11 of them, including widely deployed products. Their paper, "On Breaking SAML: Be Whoever You Want to Be," is still the standard reference for XSW variants. The finding was that the flexibility of XML Signature, combined with a separation between the signature verification component and the SAML processing component, creates a semantic gap that attackers can exploit.

## 2. Background: how XML Signature references data

To understand wrapping, a reader must understand how XML Signature selects what to sign. This section builds the model from first principles.

### 2.1 The structure of an XML Signature

A `<ds:Signature>` element has two children that matter here:

- `<ds:SignedInfo>` contains the canonicalization method, the signature method, and one or more `<ds:Reference>` elements. The cryptographic signature is computed over `<ds:SignedInfo>`.
- `<ds:SignatureValue>` holds the signature bytes.

Each `<ds:Reference>` contains a URI and an optional list of transforms. The URI identifies the object to be digested. A same-document reference starts with `#` and points to an element by its `ID` attribute. The reference is resolved by looking up that ID in the document. In SAML, the most common reference is to the `<saml:Assertion>` element, for example `URI="#_a1b2c3"`.

When the SP receives the response, the signature library performs these steps:

1. Resolve the URI to a node set in the parsed document.
2. Apply transforms, normally the enveloped-signature transform followed by exclusive canonicalization.
3. Compute a digest over the resulting bytes.
4. Compare the digest with `<ds:DigestValue>`.
5. Verify `<ds:SignatureValue>` over `<ds:SignedInfo>` using the IdP public key.

The enveloped-signature transform removes the `<ds:Signature>` element itself before digesting, because the signature sits inside the data it signs.

### 2.2 ID attributes are not globally unique by default

XML has no universal rule that `ID` attribute values must be unique across a document. DTDs and schemas can declare an attribute to be of type `ID`, which imposes uniqueness, but many SAML deployments do not validate against a DTD when parsing, or they use attributes such as `ID` that the parser treats as ordinary strings. Even when uniqueness is enforced, an attacker can often place a second element with a different ID at a position the application prefers.

This is the first root cause: the reference lookup and the application lookup can land on different nodes. The second root cause is that the signature verification result is usually reported as a single Boolean value ("valid"), without telling the application which exact node was verified. The application then makes its own choice about which assertion to trust.

### 2.3 The semantic gap

The W3C XML Signature Best Practices document calls this out directly. It recommends that implementations offer interfaces that tell the application what was actually signed, and that applications check both the name and the position of a referenced element. Best Practice 14 states that when checking a reference URI, a verifier must not check only the name of the element. The reason is exactly the wrapping pattern: a `<saml:Assertion>` with the right ID can be hidden away while a different `<saml:Assertion>` sits where the application will find it.

> [!note]+ Digital signature versus semantic meaning
>
> A digital signature proves that a byte string was signed by a key holder. It does not prove that the byte string is the one the application decided to use. Wrapping attacks exploit the gap between these two facts. See [[19-XML-Signature]] for the mechanics of XML Signature itself.

## 3. The classic wrapping attack

The classic attack is easiest to understand with a concrete, simplified document. All values below are synthetic. The legitimate response from the IdP contains one signed assertion for a low-privilege user.

```xml
<samlp:Response xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
                xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="_response1">
  <saml:Assertion ID="_signed123">
    <saml:Issuer>https://idp.lab.example.test</saml:Issuer>
    <saml:Subject>
      <saml:NameID>lab-user-01</saml:NameID>
    </saml:Subject>
    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
      <ds:SignedInfo>
        <ds:Reference URI="#_signed123">...</ds:Reference>
      </ds:SignedInfo>
      <ds:SignatureValue>...</ds:SignatureValue>
    </ds:Signature>
  </saml:Assertion>
</samlp:Response>
```

The attacker wants to be treated as `lab-admin-99`. The IdP never signed an assertion for that identity, so the attacker cannot change the signed content. Instead the attacker moves the original signed assertion into a harmless part of the document and inserts a new unsigned assertion at the position where the SP looks for it.

```xml
<samlp:Response xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
                xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="_response1">
  <saml:Assertion ID="_evil999">
    <saml:Issuer>https://idp.lab.example.test</saml:Issuer>
    <saml:Subject>
      <saml:NameID>lab-admin-99</saml:NameID>
    </saml:Subject>
  </saml:Assertion>
  <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
    <ds:SignedInfo>
      <ds:Reference URI="#_signed123">...</ds:Reference>
    </ds:SignedInfo>
    <ds:SignatureValue>...</ds:SignatureValue>
    <ds:Object>
      <saml:Assertion ID="_signed123">
        <saml:Subject>
          <saml:NameID>lab-user-01</saml:NameID>
        </saml:Subject>
      </saml:Assertion>
    </ds:Object>
  </ds:Signature>
</samlp:Response>
```

Here the signature still references `#_signed123`, and that element still exists, now inside `<ds:Object>`. The digest and signature still verify, because the signed bytes were not changed. A vulnerable SP takes the first `<saml:Assertion>` child of the response, reads `lab-admin-99`, and creates an administrator session. The signature check passed, but the signed assertion was ignored.

The `<ds:Object>` element exists precisely to carry arbitrary data inside a signature, so hiding a copy of the signed assertion there is valid XMLDSig. Other variants place the original assertion inside an extension element or wrap it in a different namespace. The principle is the same: preserve the signed node so verification succeeds, and place the attacker's node where the application looks.

### 3.1 Attack flow

```mermaid
flowchart TD
  A["IdP signs assertion for lab-user-01"] --> B["Attacker intercepts response in browser"]
  B --> C["Attacker moves signed assertion into ds:Object"]
  C --> D["Attacker inserts unsigned assertion with lab-admin-99"]
  D --> E["SP signature library verifies reference to signed ID"]
  E --> F["Verification returns true"]
  F --> G["SP application reads first Assertion"]
  G --> H["Session created for lab-admin-99"]
```

The diagram shows the critical split. Step E is performed by the XML security library. Step G is performed by the SAML application. The attack lives in the gap between them. A correct implementation makes step G read exactly the node that step E verified.

## 4. Variants of wrapping

Researchers have catalogued several families of XSW. Defenders do not need to memorise variant numbers, but they should recognise the mechanisms.

### 4.1 Duplicate ID values

The attacker adds a second element with the same `ID` value as the signed assertion. The signature library resolves the reference to the first match in document order, which is the original signed element. The application searches by element name or takes a specific position and finds the attacker's copy. This variant works when the parser does not enforce ID uniqueness. A schema-validating parser that declares `ID` as type `xsd:ID` rejects duplicate values, which is one reason schema validation matters.

### 4.2 XPath and transform abuse

A signature can use an XPath transform to select which nodes are digested. If an application accepts arbitrary transforms, an attacker can supply an expression that selects nothing, or selects a different subtree, while the signature still verifies over the resulting empty or altered node set. The W3C best practices document gives examples of XPath expressions with misspelled function names that silently select nothing and raise no error. An application that does not check what was signed cannot detect this.

### 4.3 Enveloping and retriever tricks

An attacker can use `<ds:RetrievalMethod>` or external URI references to point verification at data the attacker controls, or create cyclic references that confuse the verifier. W3C Best Practices 7 and 8 recommend limiting `RetrievalMethod` support and controlling external references. SAML deployments should set strict rules on acceptable reference URIs and transforms.

### 4.4 Nested and multi-signature tricks

Some variants insert several signatures or nest a signed element inside another signed element. The goal is always the same: make the verifier happy with one part of the tree while the application consumes another. A robust defence is to reject any document that does not match the expected SAML structure exactly, rather than trying to recognise every known variant.

> [!important]+ Deny by structure, not by blacklist
>
> Do not try to detect wrapping by looking for a fixed list of bad patterns. Reject unexpected structure: more than one assertion, assertions outside the expected location, unknown signature transforms, external references, and duplicate IDs. A whitelist of valid shapes is far stronger than a blacklist of known attacks.

## 5. Why SAML is especially exposed

Several properties of SAML and its common deployments make wrapping a practical risk.

First, the `<samlp:Response>` is a container. It can hold status information, one or more assertions, encrypted assertions, extensions, and signatures at different levels. This flexibility gives an attacker room to rearrange elements.

Second, a SAML assertion can be signed at the response level, at the assertion level, or both. Implementations that accept either form must be careful about which node is covered. A signature on the response does not automatically cover a second assertion that was inserted after signing; a signature on an assertion does not cover the response wrapper. Confusion about which layer is signed is a common source of wrapping bugs.

Third, many integrations use HTTP POST binding, where the SAML message is base64-encoded in a form field. The browser and the user cannot see the XML structure, so a crafted message reaches the SP without any human notice.

Fourth, older library versions had real wrapping bugs. The python3-saml project notes that versions before 1.2.0 were vulnerable to signature wrapping and that 1.2.0 added extra validations to prevent it. Any deployment running old code is exposed even if its configuration looks correct. See [[33-Certificate-Management]] and [[36-Weak-Algorithms]] for related update discipline.

## 6. Detection and defensive testing

A defender can test an SP for wrapping in a local lab. The steps below assume a local IdP and SP built as in [[38-Local-IdP-SP-Setup]]. Use synthetic identities only.

1. Capture a valid signed response for a low-privilege lab user.
2. Copy the signed assertion into a `<ds:Object>` inside the signature and insert an unsigned assertion with a different `NameID` at the top level.
3. Base64-encode the modified XML and post it to the SP assertion consumer service.
4. Observe whether the SP creates a session for the modified identity.
5. Repeat with a duplicate `ID` variant and with an added XPath transform.
6. Confirm that the SP rejects every case with a clear validation error and creates no session.

> [!warning]+ Test environment only
>
> Run these tests only against a local or explicitly authorized SP. A successful test creates a real session in that system. Keep all identities synthetic. Record the results, not the crafted messages, in the lab report. See [[Signed-Assertion-Validation-Lab]] for a structured exercise.

Detection in production relies on logs. An SP should log the assertion ID, the InResponseTo value, the issuer, and the validation result for every response. A spike in signature-validation failures, or responses carrying multiple assertions, is a strong signal of probing. Do not log full assertion content, because it may contain personal data.

## 7. Mitigation: make the verified node the consumed node

The strongest defence is architectural. The component that verifies the signature must hand the exact verified content to the component that consumes the assertion. The application must never re-find the assertion by its own search after verification.

### 7.1 Use a maintained library in strict mode

A maintained SAML toolkit implements the correct ordering and returns the signature-protected data. For python3-saml, set `strict` to `true`. The project documentation states that strict mode is active by default from version 1.8.0 and that production deployments must keep it enabled. Strict mode rejects unsigned or unencrypted messages when signatures or encryption are expected, and validates destination, NameID, and conditions.

```python
from onelogin.saml2.auth import OneLogin_Saml2_Auth

# req is a dict built from the web framework request.
# Settings are loaded from settings.json and advanced_settings.json.
auth = OneLogin_Saml2_Auth(req)

# process_response verifies the signature and the SAML security conditions,
# and returns the assertion data that was actually validated.
auth.process_response()
errors = auth.get_errors()
if errors:
    raise ValueError("Response rejected: " + ", ".join(errors))

if not auth.is_authenticated():
    raise PermissionError("No authenticated subject in response")

attributes = auth.get_attributes()
name_id = auth.get_nameid()
```

Purpose: process a response through the toolkit so that signature verification and assertion consumption happen inside one component. Prerequisites: Python 3.7 or newer, `python3-saml`, the `xmlsec` and `lxml` bindings, and a settings directory with the IdP certificate. Install with `pip install python3-saml` and follow the project note to install `lxml` from source to avoid library version conflicts. Explanation: `process_response` performs signature validation, status checks, destination checks, time checks, and request correlation in strict mode. `get_errors` returns validation failures. `is_authenticated`, `get_attributes`, and `get_nameid` read data from the validated assertion, not from a fresh search of the document. Expected output: an empty error list, then the subject and attributes of the signed assertion. Error handling: treat any error as a rejection and create no session. Security considerations: never bypass `process_response` to read the raw XML. Limitations: this example is a pattern, not executed output; it is `NOT_TESTED` in this environment. Testing: reproduce the wrapping cases from section 6 and confirm every one returns an error.

### 7.2 Enforce a strict security configuration

A toolkit can only validate what its configuration requires. The following fragment shows the relevant python3-saml security settings. Values are lab examples; no secrets appear.

```json
{
  "strict": true,
  "security": {
    "wantMessagesSigned": true,
    "wantAssertionsSigned": true,
    "wantNameId": true,
    "rejectDeprecatedAlgorithm": true,
    "signatureAlgorithm": "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
    "digestAlgorithm": "http://www.w3.org/2001/04/xmlenc#sha256"
  }
}
```

Purpose: require signatures on both the response and the assertion, require a NameID, and reject deprecated algorithms. Prerequisites: the IdP must be configured to sign at both levels; see [[41-IdP-Configuration]]. Explanation: `wantMessagesSigned` requires a valid response signature, `wantAssertionsSigned` requires a valid assertion signature, and `strict` activates detailed validation of destination, conditions, and request correlation. Expected output: responses that omit either signature are rejected. Error handling: surface the toolkit error reason to the log, not to the browser. Security considerations: enabling both signature requirements narrows the structural freedom an attacker has. Limitations: some older IdPs cannot sign both levels; in that case document the exception and compensate with assertion-level signature plus strict mode. Testing: remove one signature in a lab response and confirm rejection.

### 7.3 Validate structure and reject ambiguity

Independent of the toolkit, the SP should enforce these rules on every response:

- Exactly one `<saml:Assertion>` or one `<saml:EncryptedAssertion>` is present.
- The assertion is a direct child of the response, not hidden inside `<ds:Object>` or an extension.
- No duplicate `ID` values exist in the document.
- Reference URIs are same-document references to the expected assertion ID.
- Only the enveloped-signature and canonicalization transforms are allowed.
- No XSLT, XPath, or external references are accepted.
- The issuer, audience, destination, time conditions, and InResponseTo all match expected values.

The last item is a reminder that wrapping is not the only check. A correct SP validates signature, issuer, audience, destination, time conditions, and InResponseTo where applicable. An attacker who bypasses one check still fails the others. See [[37-SAML-Assertion-Validation-Steps]] for the complete sequence and [[30-Audience-and-Recipient-Validation]] for audience and destination rules.

### 7.4 Keep the parser safe

Wrapping defence and parser hardening overlap. External entity resolution must be disabled before parsing, because an attacker can use a document type definition to change what the verifier sees. Use a maintained library that relies on `defusedxml` or an equivalent hardened parser. The python3-saml project added `defusedxml` in version 1.2.6 to prevent XML entity expansion and related attacks. See [[34-XML-Parser-Security]] and [[35-XXE]] for the full treatment.

## 8. Security analysis

### 8.1 Assets and trust boundaries

The asset is the authenticated identity and the privileges attached to the session. The trust boundary is the browser, which carries the SAML response and is under attacker influence, and the SP, which must decide whether to create a session. The IdP is trusted, but the SP cannot assume that every message arriving at its assertion consumer service came from the IdP. Anyone can post XML to that endpoint.

### 8.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Classic XSW | Signed assertion hidden, attacker assertion inserted | Consume the node returned by the verifier, reject assertions outside expected location |
| Duplicate ID wrapping | Two elements share the signed ID | Schema validation with `xsd:ID`, reject duplicate IDs |
| Transform abuse | XPath or XSLT changes what is digested | Whitelist transforms, reject XSLT and XPath |
| Old vulnerable library | Known wrapping bug in toolkit | Patch, track advisories, use strict mode |
| External reference trick | Reference points outside document | Disable external references, harden parser |

### 8.3 Residual risk

Even with a correct library, risk remains if the SP manually re-parses the response after validation, if it logs and later replays raw messages, or if it accepts relay state as a trusted redirect target. The last problem is an open redirect, not wrapping, but it can turn a valid login into a phishing step. Treat relay state as untrusted and check it against a list of allowed URLs before redirecting.

## 9. Common mistakes and misconceptions

- Believing that a valid signature proves that every element in the document was signed. It proves only that a specific node set was signed.
- Searching the DOM for an assertion after verification instead of using the verifier's result.
- Accepting any number of assertions and taking the first one.
- Allowing XSLT or XPath transforms because an IdP once used one. Reconfigure the IdP instead.
- Using a certificate fingerprint alone to choose the verification key. Prefer the full certificate from trusted metadata; fingerprints are hashes and collision concerns apply. See [[33-Certificate-Management]].
- Running an old toolkit version because "the signature still verifies." Wrapping bugs do not break valid signatures.
- Assuming schema validation is optional. It is one of the few controls that rejects duplicate IDs reliably.

## 10. Relation to other SAML checks

Wrapping is one entry in a chain of validation steps. A signature that verifies over the wrong node is useless, but so is a correctly signed assertion with the wrong audience or an expired time window. The checks reinforce each other:

- [[28-Signature-Validation-Errors]] explains how to interpret verification failures.
- [[29-Assertion-Replay]] covers reuse of a valid message.
- [[30-Audience-and-Recipient-Validation]] covers who the assertion is for.
- [[31-InResponseTo-Validation]] covers request correlation.
- [[32-Clock-Skew]] covers time-window handling.
- [[34-XML-Parser-Security]] and [[35-XXE]] cover parser-level threats.
- [[36-Weak-Algorithms]] covers algorithm strength.

No single check is sufficient. The SP must complete all of them before creating a session.

## 11. Summary

XML Signature Wrapping exploits the gap between "the signature verified a node" and "the application consumed that node." An attacker preserves the original signed assertion so verification succeeds, then places an attacker-controlled assertion where the application looks. Defences include using a maintained library in strict mode, requiring signatures at the expected levels, rejecting ambiguous structure and unsafe transforms, validating the full set of SAML conditions, hardening the XML parser, and keeping software patched. Treat the verifier's output as the only source of truth for the assertion that will be consumed.

## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [W3C XML Signature Syntax and Processing Version 1.1](https://www.w3.org/TR/xmldsig-core1/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [Somorovsky et al., On Breaking SAML: Be Whoever You Want to Be](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/somorovsky) — USENIX Security Symposium. 2012. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OASIS SAML 2.0 Approved Errata](http://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
