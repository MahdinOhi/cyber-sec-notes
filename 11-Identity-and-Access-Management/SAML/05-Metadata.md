---
title: SAML Metadata
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - metadata
  - entity-descriptor
  - endpoints
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Metadata
  - OASIS SAML Metadata Schema
---

# SAML Metadata

> [!info]+ Key idea
>
> SAML metadata is the XML document that describes a system: its name, its role, its endpoints, and its keys. Both parties load each other's metadata before they can exchange messages safely.

Metadata is the configuration backbone of SAML. Without it, every SP would need a handwritten list of IdP URLs and certificates, and every IdP would need a handwritten list of SP endpoints. Metadata replaces those lists with a standard format that software can load automatically. This note explains the structure and the most important elements. Exchange mechanics are in [[10-Metadata-Exchange]].

## 1. Purpose of metadata

Metadata answers four questions.

1. Who is this system? The answer is the `entityID`.
2. What role does it play? The answer is a role descriptor such as `IDPSSODescriptor` or `SPSSODescriptor`.
3. Where are its endpoints? The answer is a set of endpoint elements with bindings and URLs.
4. Which keys does it use? The answer is `KeyDescriptor` elements with public keys.

A fifth question is also important: for how long is this information valid? The answer comes from `validUntil` and `cacheDuration`.

Metadata does not contain secrets. It contains public keys, URLs, and names. It can be published openly, but it must be protected from modification. A changed certificate in metadata can redirect all trust to an attacker.

## 2. The top-level elements

The metadata schema defines two container elements.

### 2.1 EntityDescriptor

`EntityDescriptor` describes a single system. Its main attribute is `entityID`, a URI that uniquely names the system. The URI often looks like a URL, for example `https://idp.example.test/metadata`, but the software does not have to fetch that URL. It is an identifier, not necessarily a location.

`EntityDescriptor` may have a `validUntil` attribute and a `cacheDuration` attribute. These are of type dateTime and duration respectively.

### 2.2 EntitiesDescriptor

`EntitiesDescriptor` holds a collection of `EntityDescriptor` elements or other `EntitiesDescriptor` elements. It may also have a `validUntil` and a `cacheDuration`. Federations often publish one large `EntitiesDescriptor` that contains hundreds of entities.

The following diagram shows the nesting.

```mermaid
flowchart TD
  A["EntitiesDescriptor"] --> B["EntityDescriptor one"]
  A --> C["EntityDescriptor two"]
  A --> D["Nested EntitiesDescriptor"]
  D --> E["EntityDescriptor three"]
  B --> F["IDPSSODescriptor"]
  B --> G["Organization"]
  B --> H["ContactPerson"]
```

The diagram shows that entities may be grouped. Each entity holds one or more role descriptors.

## 3. Role descriptors

`EntityDescriptor` may contain several role descriptors. The most common are listed below.

| Element | Describes |
|---|---|
| `IDPSSODescriptor` | An identity provider that supports single sign-on |
| `SPSSODescriptor` | A service provider that supports SSO |
| `AuthnAuthorityDescriptor` | An authentication authority that answers authentication queries |
| `AttributeAuthorityDescriptor` | An attribute authority that answers attribute queries |
| `PDPDescriptor` | A policy decision point that answers authorization queries |
| `AffiliationDescriptor` | A group of entities that act together |

A system can have more than one descriptor. For example, an IdP may also be an attribute authority. Each descriptor has a `protocolSupportEnumeration` attribute that lists the protocol namespaces it supports. For SAML 2.0 the value is `urn:oasis:names:tc:SAML:2.0:protocol`.

## 4. Key descriptors

A `KeyDescriptor` publishes a public key. It has an optional `use` attribute with value `signing` or `encryption`. If `use` is omitted, the key may be used for both purposes.

Inside the `KeyDescriptor` there is an XML Signature `KeyInfo` element. It usually contains an `X509Data` element with an `X509Certificate`. It may also contain `EncryptionMethod` elements that say which encryption algorithms the system supports.

Separating signing and encryption keys is good practice. A signing key proves the origin of a message. An encryption key is used to encrypt data for the system. Keeping them separate limits the damage if one is exposed.

## 5. Endpoints

Endpoints are described by elements derived from `EndpointType`. Each has these attributes.

- `Binding` — a URI that names the SAML binding.
- `Location` — the URL to which messages are sent.
- `ResponseLocation` — an optional URL for responses when it differs from the request URL.

Common endpoint elements are listed below.

| Element | Found in | Meaning |
|---|---|---|
| `SingleSignOnService` | IDPSSODescriptor | Accepts `AuthnRequest` messages |
| `AssertionConsumerService` | SPSSODescriptor | Accepts `Response` messages |
| `SingleLogoutService` | Both | Sends and receives logout messages |
| `ArtifactResolutionService` | Both | Accepts `ArtifactResolve` messages |
| `ManageNameIDService` | Both | Accepts identifier management messages |

`AssertionConsumerService` adds two attributes: `index`, a short integer, and `isDefault`, a boolean. An `AuthnRequest` can refer to an ACS by index. This lets an SP change a URL without changing the request logic at the IdP.

## 6. A complete synthetic metadata document

The following document describes a synthetic SP. All identities and certificates are placeholders.

```xml
<md:EntityDescriptor xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
    xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
    entityID="https://app.example.test/metadata"
    validUntil="2026-12-27T00:00:00Z">
  <md:SPSSODescriptor
      protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol"
      AuthnRequestsSigned="true" WantAssertionsSigned="true">
    <md:KeyDescriptor use="signing">
      <ds:KeyInfo>
        <ds:X509Data>
          <ds:X509Certificate>SYNTHETIC_SIGNING_CERT</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </md:KeyDescriptor>
    <md:KeyDescriptor use="encryption">
      <ds:KeyInfo>
        <ds:X509Data>
          <ds:X509Certificate>SYNTHETIC_ENCRYPTION_CERT</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
      <md:EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#rsa-oaep-mgf1p"/>
    </md:KeyDescriptor>
    <md:SingleLogoutService
        Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
        Location="https://app.example.test/saml/slo"/>
    <md:NameIDFormat>
      urn:oasis:names:tc:SAML:2.0:nameid-format:persistent
    </md:NameIDFormat>
    <md:AssertionConsumerService
        Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
        Location="https://app.example.test/saml/acs"
        index="0" isDefault="true"/>
    <md:AttributeConsumingService index="0">
      <md:ServiceName xml:lang="en">Laboratory portal</md:ServiceName>
      <md:RequestedAttribute Name="department"
          NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:basic"/>
      <md:RequestedAttribute Name="mail"
          NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri"/>
    </md:AttributeConsumingService>
  </md:SPSSODescriptor>
  <md:Organization>
    <md:OrganizationName xml:lang="en">Example Laboratory</md:OrganizationName>
    <md:OrganizationDisplayName xml:lang="en">Example Lab</md:OrganizationDisplayName>
    <md:OrganizationURL xml:lang="en">https://example.test/</md:OrganizationURL>
  </md:Organization>
  <md:ContactPerson contactType="technical">
    <md:GivenName>Synthetic</md:GivenName>
    <md:SurName>Administrator</md:SurName>
    <md:EmailAddress>admin@example.test</md:EmailAddress>
  </md:ContactPerson>
</md:EntityDescriptor>
```

This example is illustrative and `NOT_TESTED`. The certificate values are not real certificates. The `EncryptionMethod` algorithm shown is one of the algorithms defined for XML Encryption; an implementation must check which algorithms it supports before using an advertised method.

Notice the two `KeyDescriptor` elements. One is for signing, one for encryption. Notice also that `AttributeConsumingService` is a request, not a command. The IdP may ignore it.

## 7. ValidUntil and cacheDuration

`validUntil` states the time after which the metadata must not be used. `cacheDuration` states how long a consumer may cache the metadata before refreshing it.

These two fields serve different purposes. `cacheDuration` is a hint for refresh timing. `validUntil` is a hard expiry. A consumer should reload before `validUntil` and should stop trusting the metadata when that time passes.

> [!warning]+ Expired metadata causes outages
>
> A common operational failure is metadata that expires over a weekend. Monitoring should alert before `validUntil`. Never set `validUntil` so far in the future that stale keys remain trusted indefinitely.

## 8. Signed metadata

Metadata can carry an XML Signature as its first child. When metadata is signed, the consumer verifies the signature with a key that was trusted in advance, often the federation operator's key. This protects the endpoints and certificates from modification.

The signer's key must not come from the same document. If it does, an attacker can replace both the metadata and the key. This is the same rule that applies to assertions. See [[19-XML-Signature]].

## 9. Reading metadata in Python

The following snippet lists the endpoints of an entity. It uses only the standard library and performs no signature verification.

```python
from xml.etree import ElementTree as ET
import sys

MD = "{urn:oasis:names:tc:SAML:2.0:metadata}"
root = ET.parse(sys.argv[1]).getroot()

for entity in root.iter(f"{MD}EntityDescriptor"):
    print("Entity:", entity.get("entityID"), "validUntil:", entity.get("validUntil"))
    for child in entity.iter():
        for wanted in ("SingleSignOnService", "AssertionConsumerService",
                       "SingleLogoutService", "ArtifactResolutionService"):
            if child.tag == f"{MD}{wanted}":
                print("  ", wanted, child.get("Binding"), child.get("Location"))
```

Purpose: to inventory the endpoints declared by one or more entities.

Prerequisites: Python 3.9 or later and a local metadata file.

Installation: none.

Execution: `python list_endpoints.py metadata.xml`.

Expected output format: one entity line followed by indented endpoint lines.

Error handling: malformed XML raises `ParseError`. Missing attributes print as `None`.

Security considerations: this snippet does not verify a metadata signature. Use it only on metadata you already trust.

Limitations: the nested iteration may print endpoints more than once when descriptors are nested. Deduplicate in production code.

Testing: `NOT_TESTED`. Use a synthetic metadata file.

## 10. Common mistakes

1. Publishing an entity identifier that changes between deployments. Trust configuration breaks.
2. Forgetting to list the ACS URL that the application actually uses. Responses are rejected.
3. Using one certificate for both signing and encryption. Key rotation becomes risky.
4. Setting no `validUntil`. Stale keys stay trusted forever.
5. Editing metadata by hand without preserving namespace declarations. Parsers fail.
6. Publishing private keys inside `KeyInfo`. `KeyInfo` must contain public material only.

## 11. Relationship to other notes

[[02-Identity-and-Service-Provider]] explains the roles described by metadata. [[04-Federation-and-Trust]] explains how metadata establishes trust. [[10-Metadata-Exchange]] explains distribution. [[11-Signing-and-Encryption-Certificates]] covers the keys in detail. [[39-Metadata-Generation]] shows how to produce metadata in a lab.

## 12. Metadata as an operational contract

It helps to think of metadata as a contract rather than as descriptive documentation. A role descriptor is a promise that the system will accept messages at the listed endpoints using the listed bindings, and that the listed keys are the ones it uses. When a developer changes an ACS URL but forgets to update metadata, the contract is broken. The IdP follows the contract and sends the user to the old URL, where no service is listening.

This contractual view explains why metadata changes need review. A change to a key is a change to the trust anchor. A change to an endpoint can interrupt every login. A change to an entity identifier can orphan years of stored account links. Treat metadata changes with the same care as a production certificate change.

The contract is one-sided in an important sense. Each party publishes its own metadata and consumes the other party's metadata. Neither side can force the other to accept a change. This is why rollover requires overlap and why federation operators publish new bundles before members switch keys.

## 13. Reading metadata carefully

A reader should begin with the entity identifier. It is the primary key for everything else. If two documents claim the same entity identifier, they describe the same entity, and one of them is wrong or malicious. If one document changes its entity identifier, it is effectively a new entity.

Next, find the role descriptors. A document with an `IDPSSODescriptor` can receive authentication requests. A document with an `SPSSODescriptor` can receive responses. A document with both acts in both roles. The `protocolSupportEnumeration` attribute tells you which protocol version the role speaks. An entry that lacks `urn:oasis:names:tc:SAML:2.0:protocol` cannot participate in a SAML 2.0 exchange.

Then inspect the keys. Look at each `KeyDescriptor` and its `use` attribute. A signing key should exist if the system promises signed messages. An encryption key should exist if other systems need to encrypt data for it. If `use` is absent, the key is claimed for both purposes, which deserves a question during review.

Finally, examine endpoints. Each has a binding and a location. The binding tells you how to encode a message; the location tells you where to send it. An endpoint with an unexpected binding is not automatically wrong, but your software must support it. A `ResponseLocation` that differs from `Location` means requests and responses go to different URLs.

## 14. Endpoint selection and precedence

A service provider may list several assertion consumer services. Each has an index. An authentication request may name one by index, or it may provide an explicit URL. If neither is provided, the IdP uses the endpoint marked as default, or the first one.

This creates a precedence rule that both sides must implement consistently. A deployment should avoid relying on implicit selection. State the intended ACS explicitly in the request or mark a single default endpoint in metadata. Ambiguity here causes intermittent failures when a request generator and an IdP make different choices.

The same issue arises with single logout endpoints. A system may list several with different bindings. The sender picks one that both sides support. If the list includes obsolete bindings, the sender may choose one that the receiver handles poorly. Keep endpoint lists short and current.

## 15. Metadata in large federations

A federation bundle may contain hundreds or thousands of entities. Each is a separate `EntityDescriptor`. The bundle itself is an `EntitiesDescriptor` with its own validity fields.

Large bundles create two problems. First, they are expensive to parse on every login. Consumers should parse once, cache the result, and refresh on a schedule. Second, they are difficult to review. Nobody reads a thousand entity records by hand. Automated checks are needed for duplicate identifiers, expired records, unknown extensions, and unexpected key sizes.

A good validation pipeline checks the signature on the bundle before parsing member records. It then applies policy rules, such as requiring a minimum key length or forbidding certain algorithms in advertised encryption methods. Records that fail policy are skipped, and the reason is logged. This prevents one bad member record from breaking the whole bundle.

## 16. Common deployment mistakes

A frequent mistake is to publish metadata with a certificate that does not match the key actually used for signing. This usually happens after a rotation where the private key changed but the metadata file was not updated. Logins fail with signature errors. The fix is to compare the fingerprint of the certificate in metadata with the fingerprint of the certificate used by the signing service.

Another mistake is to publish a private key by accident. The `KeyInfo` element is meant for public material. If a private key appears there, treat it as exposed, rotate immediately, and review access to the metadata generation process.

A third mistake is to use a URL as an entity identifier and then move the site. Because the identifier is a name rather than a location, changing the URL breaks every trust relationship that references it. Choose a stable identifier that does not depend on a particular server.

## 17. Learning checklist

You should now be able to do the following.

1. Explain the difference between an entity descriptor and an entities descriptor.
2. Name the two most common role descriptors.
3. Describe the purpose of a `KeyDescriptor` and its `use` attribute.
4. Explain what `validUntil` and `cacheDuration` control.
5. List the attributes of an endpoint element.
6. Explain why an entity identifier should be stable.
7. Describe why metadata is a contract rather than documentation.

## 18. Metadata and the trust bootstrap problem

Every trust system needs a starting point. SAML solves this with metadata, but it does not specify how the very first metadata arrives. That is a deliberate choice. The standard describes the document format; the deployment decides the channel.

In a small deployment, the bootstrap is an administrator who obtains metadata from a known contact and verifies it by phone or another channel. The verification step is essential. A file downloaded from a look-alike domain is not a trust anchor. Once the file is accepted, it becomes the source of truth for the entity identifier and the signing key.

In a federation, the bootstrap is the operator's signing certificate. Each member obtains that certificate through a controlled process and pins it. The operator's signature on the bundle then protects all member records. If the operator's key is compromised, every member must replace it. This concentration of trust is both the strength and the weakness of the model.

A third pattern is to bootstrap from a certificate authority. The member certificate chains to a trusted root, and the entity identifier is checked separately. This adds infrastructure but can integrate with existing enterprise PKIX processes.

Whichever pattern is used, write down the bootstrap procedure. An undocumented bootstrap cannot be audited and cannot be repeated safely after an incident.

## 19. Extensions and compatibility

Both assertion and metadata schemas allow extension elements from other namespaces. This is useful but dangerous. An extension that one implementation ignores may be security-relevant to another.

Metadata extensions are commonly used for federation-specific information, such as attribute policies or contact details. A consumer should preserve extensions when it re-publishes metadata, but it should not attempt to interpret unknown ones.

When reading metadata, a consumer must decide what to do with an unknown role descriptor or an unknown endpoint type. The safe behaviour is to ignore elements that are not needed, while still validating the ones that are used. A consumer that rejects an entire entity because of an unfamiliar extension will fail in large federations, where members often add local metadata.

The reverse risk also exists. A consumer that accepts an unknown element and treats it as authoritative may grant access based on a field it does not understand. Apply a simple rule: unknown elements are ignored for decision making but preserved for transparency.

## 20. Validating metadata before use

A metadata file should pass several checks before it is loaded.

1. The XML is well formed and validates against the metadata schema.
2. The signature is valid if the source uses signed metadata.
3. The `validUntil` time has not passed.
4. Entity identifiers are unique within the file.
5. Endpoint bindings are ones the consumer supports.
6. Key sizes and algorithms meet local policy.
7. The expected role descriptor is present.

A failure in any check should stop the load. Continuing with partially valid metadata is how subtle impersonation attacks succeed. If a bundle contains a bad record, the correct action depends on the source. A signed bundle from an operator should be rejected entirely. A locally maintained file may be fixed and reloaded.

## 21. Metadata change management

Treat metadata as code. Keep it in a version-controlled location, require review for changes, and record who approved each change. A diff that changes a certificate fingerprint should trigger a closer look than a diff that changes a contact email address.

Automated fetches need their own discipline. A scheduled job should write to a staging location, validate the result, and only then replace the active file. An atomic replacement avoids a partially written file being read by a login in progress. Keep the previous version available for rollback.

Alerting is part of change management. Alert on expiry, on signature failures, on a new entity identifier that resembles an existing one, and on a key that disappears from a bundle. These signals catch most operational and malicious changes early.

## 22. Summary

Metadata describes roles, endpoints, keys, and validity. It is the mechanism that turns a set of independent systems into a working federation. Its public nature makes it easy to distribute but also makes integrity essential. Protect it from modification, refresh it before expiry, and review every change. The next note, [[10-Metadata-Exchange]], explains how metadata moves between parties in practice.

A final practical hint: when a federation provides both a full bundle and a query service, use the bundle for startup and the query service for later lookups. This reduces the chance that a login fails because a query service is temporarily unavailable. Keep the last known good copy of every record you use, so a brief outage does not become a login outage.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `EntityDescriptor` | Description of one system |
| `EntitiesDescriptor` | Collection of entities |
| `IDPSSODescriptor` | IdP role descriptor |
| `SPSSODescriptor` | SP role descriptor |
| `KeyDescriptor` | Published public key |
| `EndpointType` | Binding plus location |
| `index` | Short identifier for an ACS |
| `isDefault` | Marks the default endpoint |
| `validUntil` | Hard expiry |
| `cacheDuration` | Refresh hint |

| Common mistake | Correct approach |
|---|---|
| Changing an entity identifier | Choose a stable name |
| Publishing a private key | Remove and rotate immediately |
| Omitting validUntil | Set an expiry and monitor it |
| Listing obsolete bindings | Keep endpoint lists current |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does metadata describe?

   Answer: A system's name, roles, endpoints, keys, and validity.

2. Which two containers exist?

   Answer: EntityDescriptor and EntitiesDescriptor.

3. What is protocolSupportEnumeration?

   Answer: The protocol versions a role supports.

4. What does KeyDescriptor use indicate?

   Answer: Whether a key is for signing, encryption, or both.

5. What is a ResponseLocation?

   Answer: A different URL for responses when requests go elsewhere.

6. What does index identify?

   Answer: One assertion consumer service among several.

7. Why is metadata a contract?

   Answer: Partners rely on it to route messages and verify signatures.

8. What does validUntil control?

   Answer: The time after which the metadata must not be used.

9. What does cacheDuration control?

   Answer: How long a consumer may keep a copy before refreshing.

10. Why must signed metadata's key be trusted in advance?

   Answer: Otherwise an attacker can replace both metadata and key.

11. How should unknown extensions be treated?

   Answer: Ignored for decisions but preserved.

12. What is a metadata query service?

   Answer: A service returning metadata for one entity on request.

## References

- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Metadata Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-metadata-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
