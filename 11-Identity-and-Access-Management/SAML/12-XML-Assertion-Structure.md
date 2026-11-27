---
title: XML Assertion Structure
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - assertion
  - xml
  - schema
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML Assertion Schema
---

# XML Assertion Structure

> [!info]+ Key idea
>
> A SAML assertion is an XML element with a fixed child order: Issuer, optional Signature, optional Subject, optional Conditions, optional Advice, then zero or more statements. Every parser and validator relies on that order and on the exact namespaces.

This note is the structural reference for the assertion. It describes the schema in detail, explains every attribute, and shows a fully annotated example. It builds on [[03-Assertion-Basics]] and prepares the ground for [[13-Issuer-and-Subject]] through [[20-XML-Encryption]].

## 1. Namespaces

SAML 2.0 uses three namespaces that appear together in most messages.

| Prefix | Namespace URI | Used for |
|---|---|---|
| `saml` | `urn:oasis:names:tc:SAML:2.0:assertion` | Assertions, subjects, statements |
| `samlp` | `urn:oasis:names:tc:SAML:2.0:protocol` | Requests and responses |
| `ds` | `http://www.w3.org/2000/09/xmldsig#` | XML Signature |
| `xenc` | `http://www.w3.org/2001/04/xmlenc#` | XML Encryption |

An assertion by itself needs only the assertion namespace. When it is wrapped in a response, both assertion and protocol namespaces are declared. Signature and encryption namespaces appear when those structures are present.

> [!note]+ Namespace correctness
>
> The namespace URI is an exact string. A typo in one character produces a different namespace, and schema validation fails. The SAML 2.0 assertion namespace differs from the SAML 1.1 namespace.

## 2. The AssertionType schema

The official schema defines `AssertionType` as a sequence. The sequence order is required.

```text
AssertionType
  sequence:
    Issuer                 required, NameIDType
    Signature              optional, ds:Signature
    Subject                optional
    Conditions             optional
    Advice                 optional
    choice (0..unbounded):
      Statement
      AuthnStatement
      AuthzDecisionStatement
      AttributeStatement
  attributes:
    Version                required, string
    ID                     required, ID
    IssueInstant           required, dateTime
```

This is a schema summary in text form, not executable code. It shows that statements come last and may repeat. An assertion with no statements is legal but not useful for web SSO.

### 2.1 Version

The `Version` attribute is `2.0` for SAML 2.0. A receiver must reject other values. SAML 1.1 used a different namespace, so a version mismatch is usually detected at the namespace level first.

### 2.2 ID

The `ID` attribute must be of type `ID` from XML Schema. In practice it must start with a letter or underscore and contain only name characters. It must be unique within the XML document. Reuse of an `ID` breaks XML Signature references and can cause signature wrapping confusion. See [[27-XML-Signature-Wrapping]].

### 2.3 IssueInstant

The `IssueInstant` attribute records when the assertion was created. The value is an XML `dateTime`, normally in UTC with a trailing `Z`. It is not the same as `AuthnInstant`, which records when authentication happened. An assertion can be issued shortly after authentication.

## 3. Child elements in detail

### 3.1 Issuer

`Issuer` is required and is of type `NameIDType`. Its text content is the entity identifier of the issuer. It may also carry the `Format`, `NameQualifier`, and `SPNameQualifier` attributes inherited from `NameIDType`. In most SAML 2.0 assertions only the text content is used. See [[13-Issuer-and-Subject]].

### 3.2 Signature

`Signature` is an XML Signature from the W3C specification. When present it must be the second child, immediately after `Issuer`. It signs the assertion using an enveloped signature. The reference URI normally points to the assertion's `ID`. See [[19-XML-Signature]].

### 3.3 Subject

`Subject` identifies the principal. It contains one identifier and zero or more `SubjectConfirmation` elements, or one or more `SubjectConfirmation` elements with no identifier. The identifier choices are `BaseID`, `NameID`, and `EncryptedID`. See [[13-Issuer-and-Subject]].

### 3.4 Conditions

`Conditions` restricts the validity of the assertion. It has optional `NotBefore` and `NotOnOrAfter` attributes and zero or more child conditions. The allowed child elements are `Condition`, `AudienceRestriction`, `OneTimeUse`, and `ProxyRestriction`. See [[15-Conditions-and-Audience]].

### 3.5 Advice

`Advice` holds supplementary information. It may contain `AssertionIDRef`, `AssertionURIRef`, `Assertion`, `EncryptedAssertion`, or extension elements from another namespace. The SP is allowed to ignore advice. It must not affect the core decision unless the deployment explicitly says otherwise.

### 3.6 Statements

Statements carry the claims. The schema allows a choice repeated without an upper bound. That means an assertion can contain several authentication statements or several attribute statements. A consumer must handle multiple statements without assuming there is only one.

## 4. A fully annotated assertion

The following XML shows the structure with synthetic values. The signature element is shown as a placeholder with no real key data. The example is illustrative and `NOT_TESTED`.

```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
                Version="2.0"
                ID="_assert-4001"
                IssueInstant="2026-11-27T13:00:00Z">
  <saml:Issuer>https://idp.example.test/idp</saml:Issuer>

  <ds:Signature>
    <!-- An XML Signature over this assertion would appear here. -->
  </ds:Signature>

  <saml:Subject>
    <saml:NameID
        Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
        NameQualifier="https://idp.example.test/idp">
      demo-carol-31
    </saml:NameID>
    <saml:SubjectConfirmation
        Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
      <saml:SubjectConfirmationData
          NotOnOrAfter="2026-11-27T13:05:00Z"
          Recipient="https://app.example.test/saml/acs"
          InResponseTo="_req-4000"
          Address="192.0.2.10"/>
    </saml:SubjectConfirmation>
  </saml:Subject>

  <saml:Conditions NotBefore="2026-11-27T12:59:30Z"
                   NotOnOrAfter="2026-11-27T13:05:00Z">
    <saml:AudienceRestriction>
      <saml:Audience>https://app.example.test/metadata</saml:Audience>
    </saml:AudienceRestriction>
    <saml:OneTimeUse/>
  </saml:Conditions>

  <saml:Advice>
    <saml:AssertionIDRef>_prior-assertion-99</saml:AssertionIDRef>
  </saml:Advice>

  <saml:AuthnStatement AuthnInstant="2026-11-27T12:59:50Z"
                       SessionIndex="sid-demo-400"
                       SessionNotOnOrAfter="2026-11-27T13:30:00Z">
    <saml:SubjectLocality Address="192.0.2.10"
                          DNSName="client.example.test"/>
    <saml:AuthnContext>
      <saml:AuthnContextClassRef>
        urn:oasis:names:tc:SAML:2.0:ac:classes:Smartcard
      </saml:AuthnContextClassRef>
      <saml:AuthenticatingAuthority>
        https://idp.example.test/idp
      </saml:AuthenticatingAuthority>
    </saml:AuthnContext>
  </saml:AuthnStatement>

  <saml:AttributeStatement>
    <saml:Attribute Name="mail"
        NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri"
        FriendlyName="email">
      <saml:AttributeValue>carol.demo@example.test</saml:AttributeValue>
    </saml:Attribute>
  </saml:AttributeStatement>

  <saml:AuthzDecisionStatement
      Resource="https://app.example.test/reports"
      Decision="Permit">
    <saml:Action Namespace="urn:example:actions">read</saml:Action>
  </saml:AuthzDecisionStatement>
</saml:Assertion>
```

Read the example in the schema order. The signature sits after the issuer. The subject, conditions, and advice follow. The three statement types come last. The `Address` value uses a documentation range from RFC 5737 so it cannot point to a real host.

## 5. Structure tree

The diagram below repeats the containment as a tree. Use it as a memory aid.

```mermaid
flowchart TD
  A["Assertion"] --> B["Issuer"]
  A --> C["Signature"]
  A --> D["Subject"]
  A --> E["Conditions"]
  A --> F["Advice"]
  A --> G["AuthnStatement"]
  A --> H["AttributeStatement"]
  A --> I["AuthzDecisionStatement"]
  D --> J["NameID"]
  D --> K["SubjectConfirmation"]
  K --> L["SubjectConfirmationData"]
  E --> M["AudienceRestriction"]
  E --> N["OneTimeUse"]
  G --> O["AuthnContext"]
  H --> P["Attribute"]
```

Each arrow means containment. The diagram omits optional extension elements.

## 6. Schema validation in practice

Schema validation catches structural errors before application logic runs. It is not a substitute for signature validation. An assertion can be schema-valid and still be a replay or meant for another SP.

The following Python snippet uses the standard library to check the child order of an assertion. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

SAML = "{urn:oasis:names:tc:SAML:2.0:assertion}"
DS = "{http://www.w3.org/2000/09/xmldsig#}"

root = ET.parse("assertion.xml").getroot()
names = [c.tag.replace(SAML, "").replace(DS, "") for c in root]

leading = ["Issuer", "Signature", "Subject", "Conditions", "Advice"]
position = 0
for expected in leading:
    if position < len(names) and names[position] == expected:
        position += 1

rest = names[position:]
allowed = {"Statement", "AuthnStatement", "AttributeStatement",
           "AuthzDecisionStatement"}
print("Leading order OK:", names[:position] == leading[:position])
print("Only statements remain:", all(n in allowed for n in rest))
```

Purpose: to demonstrate how schema order can be checked without a schema validator.

Prerequisites: Python 3.9 or later and an assertion file.

Installation: none.

Execution: `python check_order.py`.

Expected output format: two boolean lines.

Error handling: malformed XML raises `ParseError`.

Security considerations: this is a teaching aid. Use a real XML Schema validator and a maintained SAML library in production. Also verify the signature.

Limitations: the snippet assumes at most one of each leading element and does not validate attributes.

Testing: `NOT_TESTED`.

## 7. Common structural mistakes

1. Placing `Signature` after `Subject`. Schema validation fails.
2. Using the SAML 1.1 namespace with `Version="2.0"`. The element is unknown.
3. Reusing an `ID` in the response and the assertion. Signature references become ambiguous.
4. Forgetting the `samlp` namespace on `Response`. Parsers fail.
5. Treating `Advice` as authoritative. Advice is optional information.
6. Assuming exactly one `AttributeStatement`. The schema allows many.
7. Putting custom elements into the SAML namespace. Extensions belong in another namespace.

## 8. Relationship to SAML 1.1

SAML 1.1 assertions look similar but are not compatible. The namespace differs, the statement types differ, and the subject confirmation model differs. A system that supports both must branch on namespace and version before parsing. Mixing two versions in one message is not valid.

## 9. Relationship to other notes

[[03-Assertion-Basics]] explains the meaning of the statements. [[13-Issuer-and-Subject]] and [[14-NameID]] detail the identity fields. [[15-Conditions-and-Audience]] and [[16-NotBefore-and-NotOnOrAfter]] detail conditions. [[17-Authentication-Context]] and [[18-Attribute-Statements]] detail the two common statements. [[19-XML-Signature]] and [[20-XML-Encryption]] detail the cryptography.

## 10. Why the child order is fixed

XML Schema defines an assertion as a sequence, not as an unordered bag of elements. This has practical consequences. A signature calculation depends on the exact bytes of the canonicalized element. If a serializer reorders children, the canonical form changes and the digest fails.

Most SAML libraries construct elements in the correct order automatically. Problems arise when an application builds XML by string concatenation or when a middleware layer transforms the document. Reordering can also happen when an assertion is copied into a different document. Always use a proper XML API.

The order is also a useful validation signal. An assertion with `Signature` after `Subject` is not valid SAML 2.0. A parser that accepts it is being permissive, and that permissiveness may hide an attack. Reject structurally invalid documents rather than repairing them.

## 11. Attribute details that matter

Every required attribute on an assertion has a security role.

`Version` tells the receiver which specification to apply. A mismatch should be rejected. `ID` is used by XML Signature references and by replay detection. Duplicate identifiers are a fatal error because they make signature reference resolution ambiguous. `IssueInstant` records when the assertion was created and helps detect obviously old messages, though it is not a formal validity condition.

Optional attributes and children also matter. `Subject` may be absent in an assertion that only makes a statement about a resource. `Conditions` may be absent, but most profiles require it. `Advice` may be ignored. Statements may repeat.

A validator should not assume that exactly one of anything exists, except where the schema requires it. Several `AudienceRestriction` elements are legal. Several authentication statements are legal. Several attribute statements are legal. Code that reads the first match only may miss the relevant one.

## 12. Signature placement and references

A signature on an assertion appears as the second child. Its reference URI normally points to the assertion's own `ID`. The enveloped transform removes the signature from the node set before digesting.

A signature on the response appears in the response, and its reference points to the response identifier. A response signature covers everything inside the response at the time of signing, including nested assertions. If an assertion is added after the response was signed, the digest fails.

A document may contain both a response signature and an assertion signature. The verifier should check both if both are present. A common error is to check the response signature and then consume an assertion that was not covered because it was injected after signing.

## 13. Extension points

The assertion schema allows extension elements in two places. `Advice` permits elements from other namespaces. Statements can be extended through the abstract `Statement` element with an `xsi:type`.

Extensions are useful but risky. An SP that does not understand an extension should ignore it for decision making. An SP that treats an unknown extension as authoritative may grant access based on data it cannot validate. Preserve extensions when forwarding documents, but do not act on them.

## 14. Comparing schema validation with semantic validation

Schema validation and semantic validation answer different questions. Schema validation asks whether the XML follows the defined structure. Semantic validation asks whether the values are acceptable in this context.

A document can pass schema validation and still be an attacker's creation. It can have a valid issuer string that names the wrong IdP, a valid audience that names another SP, and valid time attributes that describe a window in the past. Only semantic checks catch these problems.

Conversely, a document may be semantically acceptable but structurally invalid. It should still be rejected, because permissive parsing can hide a second interpretation. Validate both.

## 15. Study questions and answers

Question one: what is the required child order of an assertion? Answer: Issuer, optional Signature, optional Subject, optional Conditions, optional Advice, then zero or more statements.

Question two: which namespace do assertion elements use? Answer: `urn:oasis:names:tc:SAML:2.0:assertion`. Protocol elements use a different namespace.

Question three: why must `ID` be unique? Answer: because XML Signature references resolve by identifier. Duplicate identifiers make the signed element ambiguous.

Question four: what is the difference between `IssueInstant` and `AuthnInstant`? Answer: issue time is when the assertion was created. authentication time is when the user authenticated. They can differ.

Question five: can an assertion contain more than one statement? Answer: yes. The schema allows zero or more of each statement type.

Question six: should advice be treated as authoritative? Answer: no. A consumer may ignore it. Any assertion referenced in advice must be validated separately.

Question seven: why is canonicalization relevant to structure? Answer: because a signature covers a canonical form of the XML. Changes in element order or namespace declarations can change that form.

## 16. Field reference for the assertion and its children

The table below is a compact reference for the fields most often checked during validation.

| Element or attribute | Required | Purpose |
|---|---|---|
| `Assertion/Version` | Yes | States the specification version |
| `Assertion/ID` | Yes | Unique identifier used by signatures and replay checks |
| `Assertion/IssueInstant` | Yes | Time of assertion creation |
| `Issuer` | Yes | Identifies the issuing system |
| `Signature` | No | XML Signature over the assertion |
| `Subject` | No | Identifies the principal and confirms the bearer |
| `Conditions/NotBefore` | No | Earliest use time |
| `Conditions/NotOnOrAfter` | No | Exclusive latest use time |
| `AudienceRestriction` | No | Restricts consuming systems |
| `OneTimeUse` | No | Requires single use |
| `ProxyRestriction` | No | Limits further assertions |
| `AuthnStatement/AuthnInstant` | Yes within statement | Time of authentication |
| `AuthnStatement/SessionIndex` | No | Links to a session for logout |
| `AuthnContextClassRef` | Conditional | Names the authentication method |
| `Attribute/Name` | Yes | Attribute identifier |
| `Attribute/NameFormat` | No | Interpretation of the name |
| `AttributeValue` | No | A value, possibly typed |

## 17. Common structural errors and their effects

| Error | Effect |
|---|---|
| Wrong namespace | Element is ignored or schema validation fails |
| Signature in the wrong position | Schema validation fails |
| Duplicate identifier | Signature reference becomes ambiguous |
| Missing issuer | Assertion cannot be attributed |
| Conditions after statements | Schema validation fails |
| Mixed SAML 1.1 and 2.0 elements | Parser rejects the document |
| Extension in the SAML namespace | Interoperability failure |

## 18. Further study questions

Question eight: can an assertion be valid without a subject? Answer: yes at the schema level. Such an assertion may make a statement about a resource rather than a person. It cannot be used as a login proof on its own.

Question nine: can conditions be absent? Answer: yes in the schema, but most profiles require them. An assertion without conditions has no audience or time restriction, so it should be rejected in a web SSO context.

Question ten: what is the danger of a duplicate identifier? Answer: XML Signature references use identifiers. If two elements share one, a verifier may check a different element from the one the application consumes.

Question eleven: why should unknown extensions be ignored rather than rejected? Answer: large federations often add local metadata. Rejecting an entire document because of an unfamiliar extension breaks interoperability. Ignore it for decisions but preserve it.

Question twelve: what is the safest way to build assertion XML? Answer: use a maintained library or an XML API that respects namespace and child order. Do not concatenate strings.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `AssertionType` | Schema type of an assertion |
| `NameIDType` | Type used by Issuer and NameID |
| `ID` | Unique identifier in XML |
| `IssueInstant` | Creation time |
| `Signature` | Enveloped XML Signature |
| `Advice` | Supplementary assertions and references |
| `Statement` | Extension statement type |
| `AuthnStatementType` | Type of authentication statement |
| `AttributeStatementType` | Type of attribute statement |
| `EncryptedElementType` | Type of encrypted wrappers |

| Common mistake | Correct approach |
|---|---|
| Reordering children | Use an XML API |
| Mixing namespaces | Declare exact URIs |
| Duplicating identifiers | Generate unique IDs |
| Building XML by string concatenation | Use a library |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What is the required child order?

   Answer: Issuer, Signature, Subject, Conditions, Advice, then statements.

2. Which namespace do assertion elements use?

   Answer: urn:oasis:names:tc:SAML:2.0:assertion.

3. Why must IDs be unique?

   Answer: Signature references depend on them.

4. Can statements repeat?

   Answer: Yes. Zero or more of each type are allowed.

5. What is the difference between IssueInstant and AuthnInstant?

   Answer: Creation time versus authentication time.

6. Is Advice authoritative?

   Answer: No. A consumer may ignore it.

7. Where does a signature sit?

   Answer: As the second child of the signed element.

8. What does a response signature cover?

   Answer: The whole response at signing time.

9. Why validate structure and semantics?

   Answer: They answer different questions.

10. What is an extension point?

   Answer: A place where other namespaces may add elements.

11. What breaks when a serializer reorders children?

   Answer: The canonical form and digest change.

12. How should assertion XML be built?

   Answer: With a maintained library or XML API.

## Advanced topics

### Threat analysis

Structural ambiguity is the main threat. Duplicate identifiers make signature references ambiguous. Wrong namespaces cause elements to be ignored. Unknown extensions may be security-relevant to another party.

A signature that covers a different element gives no protection. Bind verification to the exact node consumed. Reordering children by a serializer changes the canonical form and breaks the digest.

Parsing risk includes entity expansion and deep nesting. Use a safe parser and bound input.

A document may contain several assertions. Code that reads the first one can miss the relevant one.

### Implementation patterns

Build XML with a maintained library or a namespace-aware API. Never concatenate strings. Generate unique identifiers with a random source.

Validate against the schema before semantic checks. Reject rather than repair invalid documents.

Place the signature immediately after the issuer. Reference the parent identifier. Use exclusive canonicalization.

Handle all allowed repeats. Loop over statements, conditions, and confirmations instead of reading one.

Preserve unknown extensions but ignore them for decisions.

### Troubleshooting guide

If schema validation fails, check namespaces and child order first. These are the most common structural errors.

If signature validation fails after a transformation, check whether element order or namespace declarations changed.

If the wrong assertion is used, inspect all assertions in the document and the selection rule.

If a parser rejects a document, check for duplicate identifiers and mixed namespace versions.

If an extension causes a failure, confirm the consumer is configured to ignore unknown elements.

### Extended review questions

1. What is the child order? Answer: Issuer, Signature, Subject, Conditions, Advice, statements.
2. Which namespace? Answer: urn:oasis:names:tc:SAML:2.0:assertion.
3. Why unique IDs? Answer: For signature references.
4. Can statements repeat? Answer: Yes.
5. What is Advice? Answer: Supplementary information.
6. Where does the signature sit? Answer: Second child.
7. Why validate schema and semantics? Answer: They answer different questions.
8. What does an extension do? Answer: Adds elements from another namespace.
9. Why avoid string concatenation? Answer: Namespaces and order break.
10. What breaks canonicalization? Answer: Changed bytes from reordering.
11. Can conditions be absent? Answer: Yes, but profiles require them.
12. What should happen with duplicates? Answer: Reject.

## Final review: assertion structure

This final section consolidates the operational view of assertion structure. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What is the child order? Answer: Issuer, Signature, Subject, Conditions, Advice, statements.
2. Which namespace is used? Answer: urn:oasis:names:tc:SAML:2.0:assertion.
3. Why must IDs be unique? Answer: Signature references depend on them.
4. Can statements repeat? Answer: Yes.
5. What is Advice? Answer: Supplementary information.
6. Where does the signature sit? Answer: Second child.
7. Why validate schema and semantics? Answer: They answer different questions.
8. What is an extension? Answer: An element from another namespace.
9. Why avoid string concatenation? Answer: Namespaces and order break.
10. What breaks canonicalization? Answer: Changed bytes from reordering.
11. Can conditions be absent? Answer: Yes in schema, but profiles require them.
12. What should happen with duplicate IDs? Answer: Reject.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML Protocol Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [W3C XML Schema Part 1](https://www.w3.org/TR/xmlschema11-1/) — W3C. Accessed 2026-11-27.
- [OASIS Approved Errata for SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
