---
title: NameID
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - nameid
  - identifiers
  - federation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Metadata
---

# NameID

> [!info]+ Key idea
>
> A NameID is the string that identifies a subject across two SAML systems. Its Format attribute tells the receiver how to interpret it, and the SP must decide whether that format is suitable as a local account key.

Identifiers are a frequent source of SAML bugs. Two systems may agree that a user signed in but disagree about who the user is. This note explains the NameID element, its formats, its qualifiers, and the request mechanism that asks an IdP for a particular identifier. See [[13-Issuer-and-Subject]] for the surrounding subject structure.

## 1. What a NameID is

`NameID` is an XML element of type `NameIDType`. Its text content is the identifier. It has four optional attributes defined by the assertion schema.

| Attribute | Meaning |
|---|---|
| `Format` | A URI that describes the identifier format |
| `NameQualifier` | The security or administrative domain of the identifier |
| `SPNameQualifier` | The domain of the SP for which the identifier was created |
| `SPProvidedID` | An identifier previously supplied by the SP |

The identifier itself may be an email address, a directory distinguished name, a random opaque string, or a value with meaning only inside one organization. The format tells the receiver which of these to expect.

## 2. Standard formats

SAML 2.0 and the earlier SAML 1.1 specification define several format URIs. The following table lists the ones most often seen.

| Format URI | Meaning |
|---|---|
| `urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified` | The meaning is not stated |
| `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` | An email address |
| `urn:oasis:names:tc:SAML:1.1:nameid-format:X509SubjectName` | An X.509 subject distinguished name |
| `urn:oasis:names:tc:SAML:1.1:nameid-format:WindowsDomainQualifiedName` | A Windows domain qualified name |
| `urn:oasis:names:tc:SAML:2.0:nameid-format:kerberos` | A Kerberos principal name |
| `urn:oasis:names:tc:SAML:2.0:nameid-format:entity` | The identifier names an entity, not a person |
| `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent` | A long-lived identifier for the subject at the SP |
| `urn:oasis:names:tc:SAML:2.0:nameid-format:transient` | A short-lived identifier for one session |
| `urn:oasis:names:tc:SAML:2.0:nameid-format:encrypted` | The identifier is encrypted |

`persistent` and `transient` are the most important for web SSO. A persistent identifier is stable across logins for the same subject and SP. A transient identifier changes for each session.

> [!important]+ Persistent is not automatically permanent
>
> A persistent identifier is stable only within the agreement between the IdP and the SP. The IdP may change it if policy changes. Treat it as a federation-level key, not as a primary key that can never change.

## 3. NameQualifier and SPNameQualifier

The qualifiers add context to the identifier value. `NameQualifier` names the domain in which the IdP created the identifier. `SPNameQualifier` names the domain of the service provider for which it was created.

These attributes matter when the same string might be used for different people in different domains. For example, an identifier `demo-42` could be meaningful only for one IdP and one SP. Without qualifiers, a collision is possible.

The SP should not try to guess the meaning of a qualifier. It should compare qualifier values with configured expectations when it relies on them.

## 4. Requesting a NameID

An SP can ask the IdP for a particular identifier format using `NameIDPolicy`. This element is part of the SAML protocol namespace, not the assertion namespace. It is a child of `AuthnRequest`.

```xml
<samlp:AuthnRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_req-6001" Version="2.0"
    IssueInstant="2026-11-27T15:00:00Z"
    Destination="https://idp.example.test/sso">
  <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
  <samlp:NameIDPolicy
      Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
      SPNameQualifier="https://app.example.test/metadata"
      AllowCreate="true"/>
</samlp:AuthnRequest>
```

This example is illustrative and `NOT_TESTED`. The attributes mean the following.

- `Format` states the requested format.
- `SPNameQualifier` asks the IdP to scope the identifier to this SP.
- `AllowCreate="true"` permits the IdP to create a new identifier if none exists.

The IdP is not required to honour the request. It may return a different format or refuse with a status code such as `urn:oasis:names:tc:SAML:2.0:status:UnsupportedRequest`. The SP must check the format that actually arrives.

## 5. Mapping NameID to a local account

The SP receives a NameID and must decide which local identity it represents. Common approaches are listed below.

| Approach | Strength | Risk |
|---|---|---|
| Store the NameID as an external identity link | Strong and explicit | Requires account linking on first login |
| Derive a local username from an email NameID | Convenient | Email addresses can change and be reused |
| Create an account automatically on first login | Good user experience | Needs controls to avoid unwanted accounts |
| Use a persistent identifier as a primary key | Stable | Depends on IdP policy staying constant |

Account linking needs care. If a user can claim an existing account by supplying an email NameID, an attacker may take over that account. Require a verified binding method, such as an earlier authenticated session or an out-of-band confirmation.

## 6. Transient identifiers and privacy

A transient NameID changes per session. This reduces the ability of SPs to correlate a person across logins. Use it when the application does not need a permanent account key.

If the SP creates a local session from a transient identifier, it must not store that identifier as the permanent account key. It may use it only for the duration of the session. For persistent mapping, ask the IdP for a persistent format explicitly.

## 7. Encrypted identifiers

When the identifier itself is sensitive, the IdP can wrap it in `EncryptedID`. The element contains `EncryptedData` from XML Encryption. The SP decrypts with its private key before mapping.

Encryption does not change the format semantics. After decryption, the SP still checks the format and qualifiers. See [[20-XML-Encryption]].

## 8. Validation checks

An SP validates the NameID as follows.

1. Confirm that an identifier exists in the subject or in a subject confirmation.
2. Read the `Format` attribute and reject formats the SP cannot handle.
3. Check qualifiers against configured expectations when they matter.
4. If the identifier is encrypted, decrypt it before use.
5. Map the identifier to a local account using a trusted rule.
6. Record the identifier and format for logging and audit.

Never ignore the format. An email address and an opaque persistent identifier must not be treated as interchangeable.

## 9. Example with mixed formats

The following XML shows a subject with a persistent top-level identifier and a transient confirmation identifier. All values are synthetic. The example is illustrative and `NOT_TESTED`.

```xml
<saml:Subject xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
  <saml:NameID
      Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
      NameQualifier="https://idp.example.test/idp">
    demo-erin-5501
  </saml:NameID>
  <saml:SubjectConfirmation
      Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
    <saml:NameID
        Format="urn:oasis:names:tc:SAML:2.0:nameid-format:transient">
      session-erin-77
    </saml:NameID>
    <saml:SubjectConfirmationData
        NotOnOrAfter="2026-11-27T15:10:00Z"
        Recipient="https://app.example.test/saml/acs"/>
  </saml:SubjectConfirmation>
</saml:Subject>
```

The validator uses the top-level persistent identifier for account mapping. The confirmation identifier is context for the bearer confirmation. Confusing the two can cause a session to be linked to the wrong account.

## 10. Common mistakes

1. Accepting `unspecified` without a local rule for interpreting the value.
2. Using an email NameID as a permanent key without verifying ownership.
3. Ignoring `AllowCreate` and then failing to link a newly created identifier.
4. Assuming the IdP honours the requested format without checking the response.
5. Logging full identifiers in shared logs where privacy rules forbid it.
6. Treating a transient identifier as a stable account key.

## 11. Inspecting NameID formats in Python

The following snippet lists NameID formats found in an assertion. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET

S = "{urn:oasis:names:tc:SAML:2.0:assertion}"
root = ET.parse("assertion.xml").getroot()

for name_id in root.iter(f"{S}NameID"):
    print("Format:", name_id.get("Format"))
    print("Value:", (name_id.text or "").strip())
    print("NameQualifier:", name_id.get("NameQualifier"))
```

Purpose: to identify which formats an assertion actually carries.

Prerequisites: Python 3.9 or later and an assertion file.

Installation: none.

Execution: `python inspect_nameid.py`.

Expected output format: three labelled lines per NameID.

Error handling: malformed XML raises `ParseError`.

Security considerations: the snippet does not validate the signature. Printed identifiers may be personal data in a real deployment.

Limitations: encrypted identifiers are not decrypted.

Testing: `NOT_TESTED`.

## 12. Relationship to other notes

[[13-Issuer-and-Subject]] covers the subject container. [[04-Federation-and-Trust]] explains the federation agreement that gives identifiers meaning. [[08-Assertion-Consumer-Service]] shows where mapping happens. [[30-Audience-and-Recipient-Validation]] covers related context checks.

## 13. Identifier lifecycle

An identifier has a lifecycle that spans several logins.

At first login, the IdP may create a new persistent identifier for the subject at that SP. The SP stores it as an external identity link. On later logins, the IdP returns the same value, and the SP finds the same local account. If the IdP changes the identifier, the SP sees an unknown value and may create a duplicate account. Account linking procedures must handle that case.

A transient identifier has a much shorter life. It is valid for one session. The SP must not store it as the permanent key. It may use it for the session record and discard it afterwards.

An email identifier may change when a person changes their address. If it is used as an account key, the change breaks the link. Many deployments use a stable opaque identifier for linking and treat email as an attribute.

When a person leaves the organization, the IdP should stop issuing identifiers for them. Existing SP sessions do not disappear automatically, so short session lifetimes and single logout reduce the residual access.

## 14. Privacy implications of format choice

Format choice is a privacy decision, not just a technical one.

A persistent identifier lets an SP correlate a person across logins. That is useful for personalization and account linking. It also creates a long-lived pseudonym that can be shared or leaked. A federation agreement should state whether correlation is intended.

A transient identifier limits correlation. Each login gets a new value, so an SP cannot build a history from the identifier alone. The trade-off is that automatic account creation becomes impossible without another mapping method.

An email address is directly identifying and may be reused. It should be released only when the application needs it for communication.

> [!note+] Check what the IdP actually sends
>
> An SP can ask for a persistent identifier, but the IdP decides. Check the format on every response. An IdP that always sends transient values will break account linking even though the request looked correct.

## 15. Qualifiers in practice

`NameQualifier` identifies the domain in which the IdP created the identifier. `SPNameQualifier` identifies the domain of the SP for which it was created. Together they scope the value.

An SP should compare qualifiers with configured expectations when it relies on them. If the SP expects a qualifier naming its own entity identifier and receives a different one, the identifier may have been created for another purpose. Treat it as a mismatch.

Many IdPs omit qualifiers. In that case the SP must rely on the entity identifier of the issuer for context. Do not invent a meaning for a missing qualifier.

`SPProvidedID` records an identifier previously supplied by the SP. It is used in identifier management exchanges. A web SP can usually ignore it.

## 16. Study questions and answers

Question one: what does the `Format` attribute describe? Answer: how to interpret the identifier string. It does not change the string itself.

Question two: which two formats are most important for web SSO? Answer: persistent and transient.

Question three: why is a persistent identifier not necessarily permanent? Answer: the IdP may change it under its own policy. It is stable within the federation agreement.

Question four: what does `AllowCreate="true"` mean? Answer: the SP permits the IdP to create a new identifier if none exists.

Question five: must the IdP honour a requested format? Answer: no. The SP must check the format that actually arrives.

Question six: why should an email identifier not be used as a permanent key without verification? Answer: email addresses change and can be reassigned, and an unverified value can be claimed by an attacker.

Question seven: what is the privacy benefit of a transient identifier? Answer: it prevents an SP from correlating a person across logins using the identifier.

Question eight: can a NameID be encrypted? Answer: yes, using `EncryptedID`. The SP must decrypt before mapping.

Question nine: what does `SPNameQualifier` scope? Answer: it names the service provider domain for which the identifier was created.

Question ten: why must exact string comparison be used for identifiers? Answer: near matches can identify different subjects.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Format` | Interpretation of the identifier |
| `NameQualifier` | Domain of the identifier |
| `SPNameQualifier` | SP domain for the identifier |
| `SPProvidedID` | Identifier previously supplied by the SP |
| `Persistent` | Stable identifier for a subject at an SP |
| `Transient` | One-session identifier |
| `Entity format` | Identifier naming an entity |
| `NameIDPolicy` | SP request for a format |
| `AllowCreate` | Permission to create an identifier |
| `EncryptedID` | Encrypted identifier |

| Common mistake | Correct approach |
|---|---|
| Matching on FriendlyName | Match on Name and NameFormat |
| Using email as an unverified key | Verify ownership |
| Storing a transient identifier permanently | Use it only for the session |
| Assuming the requested format is honoured | Check the response |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What is a NameID?

   Answer: The string identifying a subject across systems.

2. Which formats matter most?

   Answer: Persistent and transient.

3. Is persistent permanent?

   Answer: Only within the federation agreement.

4. What does AllowCreate mean?

   Answer: The IdP may create a new identifier.

5. Must an IdP honour the request?

   Answer: No.

6. Why avoid email as a key?

   Answer: Addresses change and can be reassigned.

7. What is the privacy benefit of transient?

   Answer: It limits correlation across logins.

8. Can a NameID be encrypted?

   Answer: Yes, using EncryptedID.

9. What does NameQualifier do?

   Answer: Scopes the identifier to a domain.

10. What should happen on account linking?

   Answer: Verify ownership before linking.

11. Why exact comparison?

   Answer: Near matches can identify different people.

12. What is SPProvidedID used for?

   Answer: Identifier management exchanges.

## Further case study: the changing identifier

An organization deploys SAML with an SP that accepts an email NameID and creates accounts automatically on first login. A user changes their email address. At the next login the IdP sends a new identifier. The SP sees an unknown value and creates a second account with empty history. The user now appears twice.

The root cause is treating a mutable attribute as a stable key. Email addresses are useful for communication and display. They are poor identity keys because they change and may be reassigned.

A better design asks the IdP for a persistent opaque identifier. The SP stores it as an external identity link and uses email only as an attribute. When the address changes, the link stays intact.

A related case involves transient identifiers. An SP stores a transient value as a permanent key. Every login creates a new account. The failure is obvious in a lab but can be subtle in production if the IdP happens to reuse values.

A third case involves qualifiers. Two IdPs in a federation issue the same opaque string. Without qualifiers, the SP merges two different people. Including NameQualifier and checking it against the issuer prevents this.

These cases show that identifier design is a data modelling problem, not a formatting detail.

## Further operational checklist

1. Decide which format the SP requires and request it with `NameIDPolicy`.
2. Check the format on every response; do not assume the request was honoured.
3. Use an opaque stable identifier as the external account key.
4. Treat email as an attribute unless there is a strong reason to do otherwise.
5. Verify ownership before linking an incoming identifier to an existing account.
6. Handle `AllowCreate` explicitly and log when a new link is created.
7. Check qualifiers when they are part of the federation agreement.
8. Decrypt `EncryptedID` before comparison.
9. Use transient identifiers only for the session.
10. Log the format and qualifier, not just the value.

## Further worked example

The following XML shows a request asking for a persistent identifier scoped to the SP. It is illustrative and `NOT_TESTED`.

```xml
<samlp:AuthnRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_req-77" Version="2.0" IssueInstant="2026-11-27T09:00:00Z">
  <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
  <samlp:NameIDPolicy
      Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"
      SPNameQualifier="https://app.example.test/metadata"
      AllowCreate="true"/>
</samlp:AuthnRequest>
```

Purpose: to request a stable scoped identifier. Prerequisites: a valid request element. Installation: none. Execution: the IdP receives this in a login flow. Expected output: an assertion whose NameID format is persistent. Error handling: an IdP may return a different format or a failure status; the SP must check both. Security considerations: `AllowCreate` permits account creation, so linking rules must be safe. Limitations: the IdP is not obliged to honour the request. Testing: `NOT_TESTED`.

## Further integration notes

NameID interacts with federation policy in [[04-Federation-and-Trust]], with subject structure in [[13-Issuer-and-Subject]], with logout in [[09-Single-Logout-Service]], and with encryption in [[20-XML-Encryption]]. Account linking belongs to the broader IAM module. Keep the protocol explanation here and the policy discussion in those notes.

## Further study questions

1. Why is email a weak account key? Answer: It changes and can be reassigned.
2. What does a persistent identifier provide? Answer: A stable federation-level key.
3. Is persistent guaranteed permanent? Answer: No. It is stable under the IdP policy.
4. What does AllowCreate permit? Answer: Creation of a new identifier.
5. Must the IdP honour the requested format? Answer: No.
6. What is the privacy benefit of transient? Answer: It prevents correlation across logins.
7. What is SPNameQualifier for? Answer: Scoping an identifier to an SP.
8. Can a NameID be encrypted? Answer: Yes.
9. When should account linking require verification? Answer: Before binding an incoming identifier to an existing account.
10. What does unspecified format mean? Answer: The interpretation is not stated.
11. Why check the format on every response? Answer: Because requests may be ignored.
12. What happens when an identifier changes? Answer: The SP sees an unknown link unless migration is handled.

## Advanced topics

### Threat analysis

Identifier confusion is the main threat. A mutable email used as a key creates duplicate or stolen accounts. A transient value stored permanently creates one account per login. A shared opaque value across IdPs merges different people.

Account linking is an attack surface. If an attacker can claim an existing account by supplying an email NameID, they gain that account. Verify ownership before linking.

Over-release of identifiers harms privacy. A persistent value allows correlation. Choose the format deliberately.

Encrypted identifiers must be decrypted safely. Do not log them in plaintext by default.

### Implementation patterns

Request the format you need with `NameIDPolicy`. Check the actual format on every response.

Use an opaque stable identifier as the external key. Treat email as an attribute. Verify ownership before linking.

Scope identifiers with qualifiers when the federation agreement requires it. Use transient values only for the session.

Handle `AllowCreate` explicitly. Log when a new link is created. Keep migration procedures for identifier changes.

### Troubleshooting guide

If accounts are duplicated, check the NameID format. A transient value is the usual cause.

If account linking fails, check the format returned and the qualifier values.

If a user is linked to the wrong account, review the linking rule and whether ownership was verified.

If privacy is a concern, review whether persistent identifiers are necessary. Ask for transient where possible.

If decryption fails, confirm the SP holds the private key and that `EncryptedID` is expected.

### Extended review questions

1. What is a NameID? Answer: A subject identifier string.
2. Which formats matter? Answer: Persistent and transient.
3. Is persistent permanent? Answer: Only under the IdP policy.
4. What does AllowCreate allow? Answer: New identifier creation.
5. Must the IdP honour a request? Answer: No.
6. Why avoid email as key? Answer: It changes and can be reassigned.
7. Privacy benefit of transient? Answer: No cross-login correlation.
8. Can it be encrypted? Answer: Yes.
9. What is a qualifier? Answer: A domain scope.
10. When verify ownership? Answer: Before linking to an existing account.
11. What does unspecified mean? Answer: No stated interpretation.
12. Why check every response? Answer: Requests may be ignored.

## Final review: NameID handling

This final section consolidates the operational view of NameID handling. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What is a NameID? Answer: A subject identifier string.
2. Which formats matter? Answer: Persistent and transient.
3. Is persistent permanent? Answer: Only under the IdP policy.
4. What does AllowCreate allow? Answer: New identifier creation.
5. Must the IdP honour a request? Answer: No.
6. Why avoid email as key? Answer: It changes and can be reassigned.
7. Privacy benefit of transient? Answer: No cross-login correlation.
8. Can it be encrypted? Answer: Yes.
9. What is a qualifier? Answer: A domain scope.
10. When verify ownership? Answer: Before linking to an existing account.
11. What does unspecified mean? Answer: No stated interpretation.
12. Why check every response? Answer: Requests may be ignored.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Assertion Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-assertion-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML Protocol Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
