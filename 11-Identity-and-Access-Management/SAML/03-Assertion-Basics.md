---
title: Assertion Basics
module: Identity and Access Management
category: SAML
difficulty: Beginner
tags:
  - saml
  - assertion
  - statements
  - xml
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Glossary
---

# Assertion Basics

> [!info]+ Key idea
>
> An assertion is a signed XML package that makes statements about a subject. SAML assertions carry authentication facts, attributes, or authorization decisions, and the receiving party validates them before acting on them.

The assertion is the heart of SAML. Protocols move assertions, bindings transport them, and profiles decide when to send them. If you understand assertions, the rest of SAML becomes much easier. This note explains what an assertion contains and how the pieces fit together. The full XML schema is in [[12-XML-Assertion-Structure]].

## 1. What an assertion is

An assertion is a set of statements made by an issuer about a subject. Think of it as a signed letter. The letter says who wrote it, who it is about, when it was written, how long it is valid, and what facts it claims. The recipient checks the signature and the conditions before believing the letter.

In SAML 2.0 an assertion is an XML element named `Assertion` in the namespace `urn:oasis:names:tc:SAML:2.0:assertion`. It has three required attributes.

- `Version` is always `2.0` for SAML 2.0.
- `ID` is a unique identifier for the assertion. It must follow the XML `ID` type rules.
- `IssueInstant` is the time when the assertion was created, in XML dateTime format.

The child elements appear in a fixed order defined by the schema. That order matters for schema validation and for signature canonicalization.

## 2. The parts of an assertion

An assertion contains the following children in order.

1. `Issuer` — required. Identifies the system that made the statement.
2. `Signature` — optional. An XML Signature over the assertion.
3. `Subject` — optional. Identifies the person or entity the statement is about.
4. `Conditions` — optional. Restricts when and where the assertion may be used.
5. `Advice` — optional. Holds additional information such as references to other assertions.
6. Statements — zero or more. The actual claims.

The three standard statement elements are `AuthnStatement`, `AttributeStatement`, and `AuthzDecisionStatement`. A generic `Statement` element also exists so that extensions can define new statement types using `xsi:type`.

The diagram below shows this structure as a tree.

```mermaid
flowchart TD
  A["Assertion"] --> B["Issuer required"]
  A --> C["Signature optional"]
  A --> D["Subject optional"]
  A --> E["Conditions optional"]
  A --> F["Advice optional"]
  A --> G["Statements zero or more"]
  G --> H["AuthnStatement"]
  G --> I["AttributeStatement"]
  G --> J["AuthzDecisionStatement"]
  G --> K["Extension Statement"]
```

Each branch is explained in the rest of this note and in later notes. The diagram is illustrative; it shows containment, not XML syntax.

## 3. The issuer

The `Issuer` element is always the first child. Its text content is the entity identifier of the system that issued the assertion. For an identity provider, this is normally the `entityID` from its metadata.

The SP compares the issuer value with the expected IdP identifier. A mismatch means the assertion came from a different system and must be rejected. This check is separate from signature verification. A valid signature only proves that the key holder wrote the message. The issuer check proves it was the expected key holder. See [[13-Issuer-and-Subject]].

## 4. The subject

The `Subject` element identifies the principal. It can contain one identifier and zero or more `SubjectConfirmation` elements. The identifier may be a `BaseID`, a `NameID`, or an `EncryptedID`.

A `SubjectConfirmation` says how the subject is confirmed to the recipient. The most common method is bearer, with the value `urn:oasis:names:tc:SAML:2.0:cm:bearer`. A bearer assertion is like a bearer token: whoever holds it may use it within its time window. That is why the SP must check the recipient and the time window in `SubjectConfirmationData`.

Other confirmation methods exist. The holder-of-key method requires the subject to prove possession of a key. That method is less common in web browser SSO. See [[13-Issuer-and-Subject]] and [[14-NameID]].

## 5. Conditions

The `Conditions` element limits the usefulness of the assertion. It has two optional attributes and several possible child elements.

Attributes:

- `NotBefore` — the assertion must not be used before this time.
- `NotOnOrAfter` — the assertion must not be used at or after this time.

Child condition types defined by SAML 2.0:

- `AudienceRestriction` — says which audiences may consume the assertion.
- `OneTimeUse` — says the assertion must be used at most once.
- `ProxyRestriction` — limits further assertions based on this one.
- `Condition` — an extension point for new condition types.

An SP must understand and evaluate every condition it receives. If a condition is unknown, the safe action is to reject the assertion. See [[15-Conditions-and-Audience]] and [[16-NotBefore-and-NotOnOrAfter]].

## 6. The three statement types

### 6.1 Authentication statement

An `AuthnStatement` says that the subject was authenticated. It carries these attributes.

- `AuthnInstant` — required. The time of authentication.
- `SessionIndex` — optional. An identifier the IdP uses to find the session later.
- `SessionNotOnOrAfter` — optional. The time at which the IdP session ends.

Inside the statement there is an optional `SubjectLocality` with `Address` and `DNSName` attributes, and a required `AuthnContext`. The authentication context names the method and strength of authentication. For example, `urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport` means a password was sent over a protected transport. See [[17-Authentication-Context]].

### 6.2 Attribute statement

An `AttributeStatement` carries one or more `Attribute` or `EncryptedAttribute` elements. Each `Attribute` has a required `Name`, an optional `NameFormat`, and an optional `FriendlyName`. Values are carried in `AttributeValue` children.

An attribute statement lets the SP learn facts such as a department, a role, or an email address. The SP must treat these values as input from another system. It should never assume that an attribute name alone grants authority. See [[18-Attribute-Statements]].

### 6.3 Authorization decision statement

An `AuthzDecisionStatement` says whether the subject may perform an action on a resource. It has these attributes.

- `Resource` — required. The resource identifier.
- `Decision` — required. One of `Permit`, `Deny`, or `Indeterminate`.

It contains one or more `Action` elements, each with a required `Namespace` attribute, and an optional `Evidence` element. In practice this statement is used less often than the other two. Many deployments prefer to send attributes and let the SP make its own authorization decision.

## 7. A complete synthetic assertion

The following example shows an assertion with all three statement types. Every identity is synthetic.

```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="_a-1001" Version="2.0"
                IssueInstant="2026-11-27T10:00:00Z">
  <saml:Issuer>https://idp.example.test/idp</saml:Issuer>
  <saml:Subject>
    <saml:NameID Format="urn:oasis:names:tc:SAML:2.0:nameid-format:transient">
      temp-demo-77bd
    </saml:NameID>
    <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
      <saml:SubjectConfirmationData NotOnOrAfter="2026-11-27T10:05:00Z"
                                    Recipient="https://app.example.test/acs"
                                    InResponseTo="_r-4400"/>
    </saml:SubjectConfirmation>
  </saml:Subject>
  <saml:Conditions NotBefore="2026-11-27T09:59:30Z"
                   NotOnOrAfter="2026-11-27T10:05:00Z">
    <saml:AudienceRestriction>
      <saml:Audience>https://app.example.test/sp</saml:Audience>
    </saml:AudienceRestriction>
    <saml:OneTimeUse/>
  </saml:Conditions>
  <saml:AuthnStatement AuthnInstant="2026-11-27T09:59:50Z"
                       SessionIndex="sid-demo-09">
    <saml:AuthnContext>
      <saml:AuthnContextClassRef>
        urn:oasis:names:tc:SAML:2.0:ac:classes:MobileTwoFactorContract
      </saml:AuthnContextClassRef>
    </saml:AuthnContext>
  </saml:AuthnStatement>
  <saml:AttributeStatement>
    <saml:Attribute Name="department"
                    NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:basic">
      <saml:AttributeValue>Laboratory</saml:AttributeValue>
    </saml:Attribute>
  </saml:AttributeStatement>
  <saml:AuthzDecisionStatement Resource="https://app.example.test/report/42"
                               Decision="Permit">
    <saml:Action Namespace="urn:example:actions:read">read</saml:Action>
  </saml:AuthzDecisionStatement>
</saml:Assertion>
```

This example is illustrative and `NOT_TESTED`. It deliberately omits the XML signature so the structure stays readable. A production assertion must be signed.

Notice the time values. The assertion is valid from 09:59:30 to 10:05:00. The subject confirmation expires at the same moment as the conditions. The SP checks both. Notice also the `OneTimeUse` condition, which requires a replay cache.

## 8. How assertions travel

An assertion never travels alone in web SSO. It is normally wrapped in a protocol `Response`. The response adds a status and links the assertion to the original request through `InResponseTo`.

The SP validates the response first, then the assertion. It checks the status code, then the signature, then the issuer, then the conditions, and so on. The full order is in [[37-SAML-Assertion-Validation-Steps]].

Assertions may also be encrypted. SAML defines `EncryptedAssertion` for this case. The SP decrypts it with its private key before validation. See [[20-XML-Encryption]].

## 9. Bearer semantics and replay

Most browser SSO assertions use bearer confirmation. This has an important consequence. Anyone who obtains the assertion before it expires can present it. The SP reduces this risk in several ways.

- It requires TLS so the assertion is not exposed in transit.
- It checks the `Recipient` so the assertion cannot be replayed at a different endpoint.
- It checks `InResponseTo` so the assertion must match a request this SP made.
- It keeps a replay cache of assertion identifiers and request identifiers.
- It honours `OneTimeUse` by storing used assertion IDs.

These controls are covered in [[29-Assertion-Replay]] and [[31-InResponseTo-Validation]].

## 10. Validation failure examples

A helpful way to learn assertions is to name the failure for each mistake.

| Mistake | Validation step that catches it |
|---|---|
| Assertion signed by an unknown key | Signature verification against trusted metadata |
| Issuer is a look-alike URL | Issuer comparison with pinned entity identifier |
| Audience names a different SP | Audience restriction check |
| Time window has passed | `NotOnOrAfter` check with clock skew |
| Response delivered to the wrong endpoint | `Destination` and `Recipient` checks |
| Assertion reused | Replay cache and `OneTimeUse` |
| Unknown condition ignored | Evaluate all conditions or reject |
| Attribute value used as authority without mapping | Authorization policy at the SP |

## 11. Practical parsing exercise

The following Python snippet extracts the statement types from an assertion. It uses the standard library and performs no cryptography.

```python
from xml.etree import ElementTree as ET

SAML = "{urn:oasis:names:tc:SAML:2.0:assertion}"
XML = "assertion.xml"

root = ET.parse(XML).getroot()
assertion = root.find(f"{SAML}Assertion") or root
print("Assertion ID:", assertion.get("ID"))
print("Issuer:", (assertion.findtext(f"{SAML}Issuer") or "").strip())

for tag in ("AuthnStatement", "AttributeStatement", "AuthzDecisionStatement"):
    count = len(assertion.findall(f"{SAML}{tag}"))
    print(tag, "count:", count)
```

Purpose: to list the statements inside an assertion for learning and debugging.

Prerequisites: Python 3.9 or later. A local XML file named `assertion.xml`.

Installation: none.

Execution: `python parse_statements.py`.

Expected output format: the assertion identifier, the issuer, and three count lines.

Error handling: a missing assertion falls back to the document root. A malformed file raises `ParseError`.

Security considerations: do not parse untrusted XML with an unsafe parser configuration. Disable external entity resolution in a real parser. See [[35-XXE]]. This snippet does not validate the signature.

Limitations: only direct children of the assertion are counted. Nested assertions in `Advice` are ignored.

Testing: `NOT_TESTED`. Use a synthetic assertion file that you create.

## 12. Where to go next

Read [[12-XML-Assertion-Structure]] for the exact schema order and attributes. Read [[13-Issuer-and-Subject]] and [[14-NameID]] for identity details. Read [[19-XML-Signature]] to understand how the signature protects the assertion. The Security notes explain how attackers abuse weak implementations.

## 13. How statements compose

Statements are independent claims inside one signed package. The schema allows zero or more of each standard statement type. This flexibility matters in practice.

An assertion for web SSO usually has one authentication statement and one attribute statement. The authentication statement answers "how did the user sign in?" The attribute statement answers "what do we know about the user?" Both are protected by the same signature and the same conditions.

An assertion may have no authentication statement. For example, an attribute assertion issued by an attribute authority might contain only attributes about a subject. An SP cannot treat such an assertion as proof of a fresh login. It must look for an authentication statement and a bearer subject confirmation before creating a session from a login flow.

An assertion may also have several authentication statements. This can happen when a user completes step-up authentication and the IdP includes both the original and the stronger event. The SP must decide which one governs the current session. A safe rule is to use the strongest acceptable statement whose time values are still valid.

> [!note]+ Statements share conditions
>
> All statements in one assertion share the same `Conditions` element. You cannot give one statement a different audience or a longer lifetime inside the same assertion. If different lifetimes are needed, the IdP must issue separate assertions.

## 14. Advice and its limits

`Advice` holds supplementary information. It may contain references to other assertions, embedded assertions, or extension elements from another namespace. The specification allows a consumer to ignore advice.

Treat advice as context, not as authority. A referenced assertion inside `Advice` does not automatically become trusted. If an application wants to use a prior assertion, it must validate that assertion on its own terms. Ignoring advice entirely is a safe default for most SPs.

A common mistake is to assume that advice from a trusted IdP is automatically safe. The outer assertion is signed, so the advice content is authentic. But authenticity is not the same as relevance. The referenced assertion may be expired or intended for another system.

## 15. Authorization decision statements in practice

The `AuthzDecisionStatement` answers a direct question. It says whether a subject may perform an action on a resource. It has a required `Resource` attribute, a required `Decision`, one or more `Action` children, and optional `Evidence`.

The `Decision` attribute has three values: `Permit`, `Deny`, and `Indeterminate`. `Indeterminate` means the policy could not reach a decision, often because information was missing.

Each `Action` has a required `Namespace` attribute. The namespace gives the action name a stable meaning. Without it, two systems could interpret the same action string differently.

In practice this statement is used less than the other two. Most applications prefer to receive attributes and apply their own authorization policy. There are two reasons.

1. The application knows its own resources and actions best.
2. Authorization decisions can change faster than assertions are issued.

An SP that consumes an authorization decision statement must still apply its own checks. A signed `Permit` from an IdP is a fact about the IdP's policy, not a replacement for local access control.

## 16. A second worked example with two assertions

A response may carry more than one assertion. The following XML sketch shows the structure. It is illustrative and `NOT_TESTED`, with signatures omitted.

```xml
<samlp:Response xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_resp-9002" Version="2.0"
    IssueInstant="2026-11-27T18:30:00Z"
    InResponseTo="_req-9001">
  <saml:Issuer>https://idp.example.test/idp</saml:Issuer>
  <samlp:Status>
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
  </samlp:Status>
  <saml:EncryptedAssertion>
    <!-- Encrypted data and encrypted key appear here. -->
  </saml:EncryptedAssertion>
  <saml:Assertion ID="_a-9003" Version="2.0"
                  IssueInstant="2026-11-27T18:30:00Z">
    <saml:Issuer>https://idp.example.test/idp</saml:Issuer>
    <!-- Subject, Conditions, and statements appear here. -->
  </saml:Assertion>
</samlp:Response>
```

The response contains an encrypted assertion and a cleartext assertion. The SP must process both. It decrypts the first, verifies signatures, and then decides which assertion supplies the login. An implementation that only reads the first assertion it finds will fail in this scenario.

The order of assertions in the response is not a security signal. Do not assume the first assertion is the important one. Search the whole document, verify each candidate, and apply a documented selection rule.

## 17. Security analysis of assertions

A short threat view helps connect assertions to the later security notes.

| Asset | Threat | Control |
|---|---|---|
| Authentication statement | Forgery | XML Signature with pinned key |
| Attribute values | Disclosure | XML Encryption and strict release policy |
| Subject identifier | Correlation across SPs | Transient NameID and minimal release |
| Assertion freshness | Replay | Time windows, InResponseTo, replay cache |
| Intended recipient | Misuse at another SP | Audience restriction and recipient check |
| Parsing process | Denial of service or file disclosure | Safe parser and input limits |

Residual risk remains. A compromised IdP can issue valid assertions for any user. No amount of SP-side validation detects that, because the signature is genuine. This is why IdP key protection and federation governance matter as much as protocol checks.

## 18. Learning checklist

After this note you should be able to do the following.

1. Name the three standard statement types and describe each.
2. Explain why an assertion needs an issuer, a subject, and conditions.
3. Distinguish authentication time from issue time.
4. Explain why `AuthnContext` matters for step-up authentication.
5. Describe why attributes are not the same as authorization decisions.
6. List three checks that happen after signature verification.
7. Explain why multiple assertions in one response need careful handling.

Use these questions to test yourself before moving to the structural detail in [[12-XML-Assertion-Structure]].

## 19. Reading an assertion like a reviewer

A reviewer does not start with the signature. Starting with the signature encourages the belief that a valid signature settles all questions. A better review reads the assertion as a story.

First, read the issuer. Ask whether this is the system you expected to make a statement about the user. An unfamiliar issuer is a stop condition even if the signature is valid.

Second, read the subject. Ask who the statement is about and whether the identifier format is one your system can interpret. An email address and an opaque identifier require different mapping rules.

Third, read the conditions. Ask who is supposed to use this assertion and until when. The audience should name your system. The time window should include the current moment. A `OneTimeUse` condition means you need a replay cache.

Fourth, read the statements. Ask what the IdP actually claims. Is there an authentication statement with a meaningful context? Are the attributes the ones you need, and are they typed as you expect?

Fifth, and only then, verify the signature over the exact element you just read. If the signature does not cover that element, none of your reading matters.

This order is a mental discipline. Implementations may verify the signature first for efficiency, but they must bind the result to the element they later consume.

## 20. Differences between assertion and token thinking

Developers coming from OAuth 2.0 or OpenID Connect often carry assumptions that do not hold for SAML assertions.

A JSON Web Token is usually a compact string with three parts. A SAML assertion is a full XML subtree that may contain nested elements, extensions, and encrypted children. You cannot treat it as an opaque blob and decode it once. You must parse it with namespace awareness.

A JWT signature covers the compact serialization of the token. An XML Signature covers a canonicalized node set selected by a reference. The same logical XML can have many byte representations, so canonicalization is essential. Two parsers that disagree about canonicalization may disagree about validity.

A JWT has claims such as `iss`, `aud`, and `exp`. A SAML assertion has elements such as `Issuer`, `Audience`, and `NotOnOrAfter`. The concepts are similar, but the validation rules belong to different specifications. Do not copy a JWT validation library and point it at SAML XML.

Finally, a JWT is usually bearer-only. SAML supports several subject confirmation methods, including holder-of-key. A SAML validator that assumes bearer confirmation for every assertion will accept statements it should challenge.

## 21. Assertion lifetime and session lifetime

A frequent design error is to conflate the assertion's validity window with the user's session length.

The assertion window is short, often a few minutes. Its job is to limit replay. The session may last hours. After the SP creates a session, it does not keep revalidating the original assertion on every request. The session cookie becomes the local credential.

This separation has consequences. If a user is disabled at the IdP, existing SP sessions do not automatically disappear. Single logout helps, but it is best effort. Short session lifetimes at the SP reduce the gap. Some deployments re-check with the IdP at intervals, but that adds a dependency and is not part of the basic profile.

`SessionNotOnOrAfter` on the authentication statement gives the SP an upper bound for its session. Honouring it reduces the mismatch. The SP should set its own expiry no later than that value when it is present.

## 22. Common misunderstanding about attribute statements

An attribute statement is often described as carrying user profile data. That description is too narrow. Attributes can carry authorization-relevant facts, device posture, or session context. They can also be empty, because the schema allows an attribute with no values.

An empty attribute is meaningful in some deployments. It can mean "this attribute is known but no value is available." An SP that assumes every attribute has at least one value will crash. Read the `AttributeValue` list and handle zero, one, and many values.

Attributes may have complex values. Because `AttributeValue` is of type `anyType`, a value may be a structured XML element with its own namespace. The SP must know which shape to expect for each attribute name. Treating a structured value as plain text loses information and can break comparisons.

## 23. Learning checklist

You should now be able to do the following.

1. Draw the child order of an assertion from memory.
2. Explain the difference between `IssueInstant` and `AuthnInstant`.
3. Name the three standard statement types and give an example use for each.
4. Explain why all statements in an assertion share conditions.
5. Describe the role of `Advice` and why it is not authoritative.
6. Compare SAML assertions with JWTs in three ways.
7. Explain why assertion lifetime is not session lifetime.

Use these questions before moving to the field-level detail in [[12-XML-Assertion-Structure]].

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Issuer` | System that made the statement |
| `Subject` | Entity the statement is about |
| `Conditions` | Restrictions on use |
| `AuthnStatement` | Record of an authentication event |
| `AttributeStatement` | Named values about the subject |
| `AuthzDecisionStatement` | Permit, Deny, or Indeterminate decision |
| `Advice` | Supplementary information |
| `Bearer confirmation` | Possession of assertion is sufficient |
| `AudienceRestriction` | Intended consumers |
| `OneTimeUse` | Single-use requirement |

| Common mistake | Correct approach |
|---|---|
| Assuming one statement per assertion | Handle multiple statements |
| Treating advice as authoritative | Validate referenced assertions separately |
| Ignoring the confirmation method | Require bearer with valid data |
| Using an attribute name as authority | Apply local authorization policy |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What are the three statement types?

   Answer: Authentication, attribute, and authorization decision.

2. Can an assertion have no statements?

   Answer: Yes at the schema level, but it is not useful for web SSO.

3. Do all statements share conditions?

   Answer: Yes. One Conditions element applies to the whole assertion.

4. What does bearer confirmation mean?

   Answer: Whoever holds the assertion may use it within its window.

5. Why is the audience check required?

   Answer: A signature does not prove the assertion was meant for your SP.

6. What does Advice contain?

   Answer: References or embedded assertions and extensions.

7. When is an authorization decision statement used?

   Answer: Less often; most SPs apply their own policy to attributes.

8. What is a residual risk after validation?

   Answer: A compromised IdP can issue genuinely signed assertions.

9. How do assertions travel in web SSO?

   Answer: Wrapped in a protocol Response.

10. Can an assertion be encrypted?

   Answer: Yes, as EncryptedAssertion.

11. What is the replay window?

   Answer: The time during which a captured assertion could be reused.

12. Why read the issuer first?

   Answer: It tells you whether the statement came from the expected system.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Glossary](https://docs.oasis-open.org/security/saml/v2.0/saml-glossary-2.0-os.pdf) — OASIS. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Authentication Context](https://docs.oasis-open.org/security/saml/v2.0/saml-authn-context-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
