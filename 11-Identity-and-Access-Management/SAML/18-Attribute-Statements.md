---
title: Attribute Statements
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - attributes
  - authorization
  - privacy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Metadata
---

# Attribute Statements

> [!info]+ Key idea
>
> An attribute statement carries named values about the subject. The values help the service provider personalize access and make authorization decisions, but they remain untrusted input until the assertion is validated.

Authentication tells an application who the user is. Attributes tell the application facts about that user. SAML carries these facts in `AttributeStatement`. This note explains the structure, naming formats, release policy, and the safe use of attributes. See [[03-Assertion-Basics]] for the other statement types.

## 1. Structure

An `AttributeStatement` contains one or more `Attribute` or `EncryptedAttribute` elements. There is no upper bound.

An `Attribute` has these attributes.

- `Name` — required. The name of the attribute.
- `NameFormat` — optional. A URI describing how to interpret `Name`.
- `FriendlyName` — optional. A human-readable label.

It contains zero or more `AttributeValue` children. Each value is of type `anyType`, so it may be a simple string or a structured XML element.

```xml
<saml:AttributeStatement xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <saml:Attribute Name="department"
      NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:basic">
    <saml:AttributeValue>Laboratory</saml:AttributeValue>
  </saml:Attribute>
  <saml:Attribute Name="urn:oid:0.9.2342.19200300.100.1.3"
      NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri"
      FriendlyName="mail">
    <saml:AttributeValue>grady.demo@example.test</saml:AttributeValue>
    <saml:AttributeValue>grady@example.test</saml:AttributeValue>
  </saml:Attribute>
  <saml:Attribute Name="expiresAt">
    <saml:AttributeValue xsi:type="xs:dateTime">
      2026-12-31T00:00:00Z
    </saml:AttributeValue>
  </saml:Attribute>
</saml:AttributeStatement>
```

This example is illustrative and `NOT_TESTED`. It shows a single-valued attribute, a multi-valued attribute, and a typed value.

## 2. Name formats

The `NameFormat` URI tells the SP how the `Name` string should be interpreted. The SAML 2.0 core specification defines the following values.

| NameFormat URI suffix | Meaning |
|---|---|
| `unspecified` | No format is stated |
| `uri` | The name is a URI, often an OID or a schema identifier |
| `basic` | A simple string name in a basic namespace |

The full URIs begin with `urn:oasis:names:tc:SAML:2.0:attrname-format:`.

Many federations, especially in education and research, use URI names based on object identifiers (OIDs). For example, the mail attribute often uses `urn:oid:0.9.2342.19200300.100.1.3`. The SP must know which names it accepts. `FriendlyName` is only a label and must not be used for matching.

> [!important+] Treat FriendlyName as decoration
>
> Two different attributes may share a friendly name. Always match on `Name` and `NameFormat`. Use `FriendlyName` only in logs or user interfaces.

## 3. Attribute release policy

The IdP decides what to release. The decision usually depends on the SP's entity identifier and the federation agreement.

The SP can express interest in metadata with `AttributeConsumingService` and `RequestedAttribute`. This is a request, not a command. The IdP may release more, fewer, or no attributes. The SP must handle missing attributes gracefully.

A release policy should follow data minimization. Release only what the application needs. Over-release creates privacy risk and increases the impact of an intercepted assertion.

The diagram shows the policy decision.

```mermaid
flowchart TD
  A["SP requests attributes in metadata"] --> B["IdP reads release policy"]
  B --> C["Policy permits for this SP"]
  C --> D["IdP includes values in assertion"]
  B --> E["Policy denies an attribute"]
  E --> F["IdP omits that attribute"]
  D --> G["SP validates assertion"]
  G --> H["SP maps accepted attributes"]
```

The diagram shows that the SP request is only an input. The policy is authoritative at the IdP.

## 4. Attribute values and types

Because `AttributeValue` is `anyType`, values can be simple text or XML. A common typed pattern uses `xsi:type` with an XML Schema type such as `xs:dateTime`, `xs:boolean`, or `xs:integer`.

The SP must parse values according to its own expectations. It should not execute values, interpret them as code, or use them directly in shell commands or SQL. Values are input from another system.

Multi-valued attributes appear as several `AttributeValue` children under one `Attribute`. The SP must read all of them. It should not assume there is exactly one.

## 5. Encrypted attributes

When an attribute is sensitive, the IdP can wrap it in `EncryptedAttribute`. The SP decrypts with its private key. Encryption protects the value from anyone who can observe the assertion in the browser. See [[20-XML-Encryption]].

## 6. Using attributes for authorization

There are two common models.

1. The IdP puts a role or group in an attribute. The SP maps that value to local permissions.
2. The IdP sends descriptive attributes such as department. The SP applies its own policy.

The second model is usually safer. It keeps authorization logic at the SP where the resource is known. It also avoids a situation where a stale IdP role grants access to a resource the IdP does not understand.

> [!warning]+ Do not trust an attribute name as authority
>
> An attribute named `admin` is just a string from another system. The SP must apply its own authorization policy, including checks for the resource and action. Never grant access solely because an attribute has a particular name or value.

## 7. Validation and handling

The SP performs the following steps.

1. Confirm the assertion is valid before reading attributes.
2. Accept only attribute names and formats configured in advance.
3. Parse values with the expected type and reject malformed values.
4. Ignore unknown attributes instead of guessing their meaning.
5. Log which attributes were used, without logging sensitive values by default.
6. Apply local authorization policy to the accepted values.

## 8. Reading attributes in Python

The following snippet extracts attributes from an assertion. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
root = ET.parse("assertion.xml").getroot()

for statement in root.iter(f"{S}AttributeStatement"):
    for attribute in statement.findall(f"{S}Attribute"):
        name = attribute.get("Name")
        fmt = attribute.get("NameFormat")
        values = [(v.text or "").strip() for v in attribute.findall(f"{S}AttributeValue")]
        print("Name:", name, "Format:", fmt, "Values:", values)
```

Purpose: to show how attribute names, formats, and multiple values are read.

Prerequisites: Python 3.9 or later and an assertion file.

Installation: none.

Execution: `python inspect_attributes.py`.

Expected output format: one line per attribute with a list of values.

Error handling: malformed XML raises `ParseError`. Missing names print `None`.

Security considerations: the snippet does not validate the signature and does not decrypt encrypted attributes. Printed values may be personal data.

Limitations: typed values are treated as text. Structured values are not parsed.

Testing: `NOT_TESTED`.

## 9. Common mistakes

1. Matching on `FriendlyName` instead of `Name`.
2. Assuming a single value when several are present.
3. Trusting an attribute value for authorization without local policy.
4. Logging full attribute sets in shared logs.
5. Releasing more attributes than the application needs.
6. Forgetting to handle a missing attribute after policy changes.

## 10. Relationship to other notes

[[05-Metadata]] shows `AttributeConsumingService`. [[08-Assertion-Consumer-Service]] shows where attributes are read. [[20-XML-Encryption]] explains encrypted attributes. The `Authorization/` module covers authorization models that can consume these attributes.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `AttributeStatement` | Container of attributes |
| `Attribute` | Named values |
| `Name` | Required attribute identifier |
| `NameFormat` | Interpretation of the name |
| `FriendlyName` | Human-readable label |
| `AttributeValue` | One value, possibly typed |
| `EncryptedAttribute` | Encrypted attribute |
| `RequestedAttribute` | Metadata hint |
| `Release policy` | IdP decision on sharing |
| `Data minimization` | Share only what is needed |

| Common mistake | Correct approach |
|---|---|
| Matching on FriendlyName | Use Name and NameFormat |
| Assuming one value | Handle zero, one, and many |
| Trusting an admin attribute blindly | Apply local policy |
| Logging all values | Log names and outcomes |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does an attribute statement carry?

   Answer: Named facts about the subject.

2. Which name formats are defined?

   Answer: unspecified, uri, and basic.

3. Is FriendlyName authoritative?

   Answer: No. It is a label.

4. Can an attribute have no values?

   Answer: Yes.

5. Can values be structured?

   Answer: Yes, because AttributeValue is anyType.

6. Can attributes be encrypted?

   Answer: Yes, as EncryptedAttribute.

7. Is a RequestedAttribute a command?

   Answer: No. It is a hint.

8. Who controls release?

   Answer: The IdP.

9. Why prefer local authorization policy?

   Answer: The application knows the resource.

10. What is data minimization?

   Answer: Release only what is needed.

11. Why avoid logging values?

   Answer: They may be personal data.

12. What should happen with an unknown attribute?

   Answer: Ignore it.

## Deep review of attribute statements

Attributes are where a SAML assertion becomes useful beyond a simple login. They let the IdP tell the application facts that the application cannot know locally. A department, a cost centre, a role, or a clearance value can all travel in an attribute statement.

The structure is deliberately flexible. `AttributeStatement` contains one or more `Attribute` elements. Each has a required `Name`, an optional `NameFormat`, and an optional `FriendlyName`. Values are `AttributeValue` children. Because the value element is of type `anyType`, it may contain simple text or structured XML.

This flexibility creates work for the SP. It must know which attribute names it accepts. It must know the expected value type. It must handle zero values, one value, and many values. A common bug is to read only the first value and ignore the rest.

`NameFormat` changes how the name is interpreted. The basic format uses a simple string. The URI format uses a URI, often an object identifier. The unspecified format leaves the meaning open. An SP should not accept an unspecified format without a local rule. `FriendlyName` is only a label and must never be used for matching.

Release policy belongs to the IdP. An SP can declare `RequestedAttribute` elements in metadata, but that is a request. The IdP decides what to release. Good policy follows data minimization. The application should receive what it needs and nothing more.

Encryption is available for sensitive attributes. `EncryptedAttribute` wraps XML Encryption structures. The SP decrypts with its private key before reading values. Decryption does not make the content trusted; the assertion still needs signature and context validation.

Authorization is the most sensitive use of attributes. An attribute named `admin` is a string from another system. It should not grant authority by itself. The SP should apply its own policy, using attributes as inputs. This keeps decisions near the resource and allows policy to change faster than assertions.

Privacy deserves attention. Attribute values may be personal data. Avoid logging them by default. Log the attribute names and whether they were accepted. If full values must be captured for debugging, protect the logs and limit retention.

Study questions:

1. What does an attribute statement carry? Answer: named facts about the subject.
2. Which attribute is required on an Attribute? Answer: Name.
3. What is FriendlyName for? Answer: a human-readable label, not matching.
4. Which name formats does SAML define? Answer: unspecified, uri, and basic.
5. Can an attribute have no values? Answer: yes.
6. Can an attribute have several values? Answer: yes.
7. Can values be structured XML? Answer: yes, because AttributeValue is anyType.
8. Who decides what is released? Answer: the IdP.
9. What does RequestedAttribute mean? Answer: a hint from the SP, not a command.
10. Should an admin attribute grant access by itself? Answer: no. Apply local policy.

## Further case study: the overloaded attribute

An SP receives an attribute named `role` with the value `admin` and grants administrative access. An attacker who controls an IdP in the federation issues an assertion with that attribute. Because the SP treats the attribute name as authority, the attacker gains access.

The correct design maps attributes through local policy. The SP decides which values permit which actions for its own resources. It does not let an external string name grant privilege.

A second case involves multiple values. An IdP sends two values for `group`. The SP reads only the first and denies access even though the second would allow it. A correct implementation reads all values.

A third case involves `FriendlyName`. Two IdPs use the friendly name `mail` for different `Name` values. The SP matches on friendly name and reads the wrong data. Matching must use `Name` and `NameFormat`.

A fourth case involves a typed attribute. The SP treats an XML fragment as a string and stores it incorrectly. Because `AttributeValue` is of type `anyType`, the SP must know the expected shape.

## Further operational checklist

1. Maintain an allowlist of attribute names and formats.
2. Never match on FriendlyName.
3. Handle zero, one, and many values.
4. Validate value types before use.
5. Treat values as untrusted input.
6. Apply local authorization policy.
7. Release only needed attributes at the IdP.
8. Encrypt sensitive attributes.
9. Log names and outcomes, not values.
10. Ignore unknown attributes gracefully.

## Further worked example

The following Python snippet illustrates value handling. It is teaching code and is `NOT_TESTED`.

```python
S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
ALLOWED_NAMES = {"department", "mail"}

def collect(assertion):
    result = {}
    for statement in assertion.iter(f"{S}AttributeStatement"):
        for attribute in statement.findall(f"{S}Attribute"):
            name = attribute.get("Name")
            if name not in ALLOWED_NAMES:
                continue
            values = [(v.text or "").strip()
                      for v in attribute.findall(f"{S}AttributeValue")]
            result.setdefault(name, []).extend(values)
    return result
```

Purpose: to read all values and ignore unknown attributes. Prerequisites: Python 3.9 and an assertion. Installation: none. Execution: call with the assertion element. Expected output: a dictionary of lists. Error handling: malformed XML raises `ParseError`. Security considerations: signature validation is not shown. Limitations: typed and structured values are treated as text. Testing: `NOT_TESTED`.

## Further integration notes

Attribute statements connect to metadata requests in [[05-Metadata]], to encryption in [[20-XML-Encryption]], and to validation order in [[37-SAML-Assertion-Validation-Steps]]. Authorization models belong to the Authorization module.

## Further study questions

1. What does an attribute statement carry? Answer: Named facts about the subject.
2. Which attribute is required? Answer: Name.
3. Is FriendlyName authoritative? Answer: No.
4. Can an attribute have no values? Answer: Yes.
5. Can it have many values? Answer: Yes.
6. Are values always strings? Answer: No, AttributeValue is anyType.
7. Who controls release? Answer: The IdP.
8. Is RequestedAttribute a command? Answer: No.
9. Should an admin attribute grant access alone? Answer: No.
10. Why avoid logging values? Answer: They may be personal data.
11. Can attributes be encrypted? Answer: Yes.
12. What happens with an unknown attribute? Answer: Ignore it.

## Final review: attribute statements

This final section consolidates the operational view of attribute statements. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What does an attribute statement carry? Answer: Named facts.
2. Which attribute is required? Answer: Name.
3. Is FriendlyName authoritative? Answer: No.
4. Can an attribute have no values? Answer: Yes.
5. Can it have many values? Answer: Yes.
6. Are values always strings? Answer: No, AttributeValue is anyType.
7. Who controls release? Answer: The IdP.
8. Is RequestedAttribute a command? Answer: No.
9. Should an admin attribute grant access alone? Answer: No.
10. Why avoid logging values? Answer: They may be personal data.
11. Can attributes be encrypted? Answer: Yes.
12. What happens with unknown attributes? Answer: Ignore them.

## Attribute policy trade-offs

Attributes are useful because they carry facts the SP cannot know. They are dangerous because those facts arrive from another system. The SP must decide which names it trusts and what each value means in its own policy. Treating an attribute name as a permission is a common and serious error.

Format matters. A basic name and a URI name are different even when they describe the same concept. A friendly label is not a key. Matching on friendly name lets two different attributes collide.

Multiplicity matters. An attribute may have zero, one, or many values. Code that assumes one value will either crash or silently ignore information. Read all values and apply the policy to the set.

Privacy matters. Attributes may be personal data. Release only what is needed, encrypt sensitive values, and log names rather than values. Retention policies should cover assertion logs as well as application databases.

### Additional review questions

1. What is an attribute statement? Answer: A container of named facts.
2. Which attribute is required? Answer: Name.
3. Which attribute is optional? Answer: NameFormat and FriendlyName.
4. What is a basic name? Answer: A simple string in a basic namespace.
5. What is a URI name? Answer: A URI, often an OID.
6. Is FriendlyName a key? Answer: No.
7. Can values be empty in count? Answer: Yes.
8. Can values be many? Answer: Yes.
9. What is AttributeValue type? Answer: anyType.
10. Can values be structured? Answer: Yes.
11. Is RequestedAttribute binding? Answer: No.
12. Who sets release policy? Answer: The IdP.
13. What is data minimization? Answer: Share only what is needed.
14. Can attributes be encrypted? Answer: Yes.
15. Should values be logged? Answer: No by default.
16. Should unknown attributes be ignored? Answer: Yes.
17. Can an attribute grant authority alone? Answer: No.
18. Why apply local policy? Answer: The SP knows the resource.
19. Why validate types? Answer: To avoid incorrect interpretation.
20. Why retain attribute policy documentation? Answer: For audit and privacy review.

## Key takeaways

1. An attribute statement carries named facts about the subject. It is the main way an IdP supplies information beyond a login.
2. Name is required. NameFormat and FriendlyName are optional. Matching must use Name and NameFormat, never the friendly label.
3. An attribute may have zero values, one value, or many values. Code must handle all three cases without an assumption.
4. AttributeValue is of type anyType, so values may be structured XML. The SP must know the expected shape.
5. Release policy belongs to the IdP. A RequestedAttribute element in metadata is a hint, not a command.
6. Data minimization is the guiding rule. Release only the attributes the application actually needs.
7. Sensitive attributes can be encrypted with EncryptedAttribute. Decryption does not remove the need for validation.
8. An attribute name is not a permission. The SP must apply its own authorization policy to the values it accepts.
9. Treat attribute values as untrusted input from another system. Do not execute them or place them into commands.
10. Log attribute names and outcomes, not values. Values may be personal data covered by retention rules.
11. Ignore unknown attributes rather than guessing their meaning.
12. Document the attribute contract in the federation agreement so both sides agree on names and formats.

## Final deployment checklist

- Confirm that the SP allowlists attribute names and formats before reading any value.
- Confirm that FriendlyName is never used as a matching key.
- Confirm that zero, one, and many values are all handled correctly.
- Confirm that typed values are parsed according to the expected schema type.
- Confirm that sensitive attributes are encrypted when the policy requires it.
- Confirm that decryption happens before attribute values are read.
- Confirm that attribute values never grant authority without local policy evaluation.
- Confirm that unknown attributes are ignored rather than guessed.
- Confirm that attribute release at the IdP follows data minimization.
- Confirm that logs record names and outcomes rather than raw values.
- Confirm that the federation agreement documents each attribute name and format.
- Confirm that attribute-driven authorization has negative tests.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [W3C XML Schema Part 2](https://www.w3.org/TR/xmlschema11-2/) — W3C. Accessed 2026-11-27.
