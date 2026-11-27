---
title: Identity Federation
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - federation
  - trust
  - circle-of-trust
  - metadata
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - NIST SP 800-63-4
  - OpenID Connect Core 1.0
---

# Identity Federation

> [!info]+ Key idea
>
> Identity federation lets independent organisations accept each other's identity statements without sharing passwords. Each side agrees in advance which provider is trusted and how to verify its signed statements.

## Why this note exists

Single sign-on inside one company is straightforward because every system belongs to the same administration. Federation is harder. Two companies have different user directories, different security policies, and different administrators. Neither wants to hand the other a password database. Yet a user at one company may need access to an application at the other.

This note explains how that arrangement works. It defines federation, describes the trust agreement, introduces metadata and circles of trust, and compares federation with simpler approaches. It also examines what can go wrong when the trust is too broad.

## Definition

Identity federation is an agreement between two or more independent domains to recognise identity information from one another. The agreement lets a user authenticated in one domain access resources in another domain without a separate local credential.

Three ideas sit inside this definition.

1. The domains are independent. Each has its own administration and its own identity store.
2. The statement is portable. A signed assertion or token crosses the boundary.
3. The trust is explicit. The receiving domain decides in advance which issuers to accept.

The organisation that authenticates the user is often called the identity provider or the asserting party. The organisation that hosts the application is the service provider or the relying party. These roles are not fixed globally. One organisation can assert identity to a partner and rely on a different partner in return.

> [!important]+ Federation is not password sharing
>
> A federated relationship never requires one organisation to hold the other's passwords. The asserting side keeps the credential. It sends a signed statement about the authentication event. If a design asks for a shared password store, it is password synchronisation, not federation. See [[05-SSO-vs-Password-Synchronization]].

## The problem federation solves

Consider a supplier portal. A manufacturer wants staff at a supplier company to read orders. Without federation, the manufacturer creates local accounts for every supplier employee. Those accounts need passwords, resets, and removal when staff leave. The manufacturer now manages identities it does not own.

Federation changes the arrangement. The supplier authenticates its own staff. The manufacturer trusts a signed statement from the supplier's IdP. No local password store is needed. When a supplier employee leaves, the supplier disables one account. Access at the manufacturer ends at the next login decision.

The same pattern appears in cloud services. A company uses a cloud application but keeps its own directory. The cloud application trusts the company IdP. This is often described as bring-your-own-identity.

Federation also supports consumer scenarios. A person uses an existing social or email identity to sign into an unrelated site. The site trusts the large provider's statement. This is federated SSO at internet scale.

## Building blocks

A federation relies on a small set of technical building blocks.

- A signing key at the asserting side. The key produces a digital signature over the statement.
- A public key or certificate at the relying side. It verifies the signature.
- An issuer identifier. A uniform resource locator (URL) names the asserting party uniquely.
- An audience value. It names the intended relying party so a statement cannot be replayed elsewhere.
- A set of endpoints. These are the addresses used for authentication requests, token issuing, and logout.
- A metadata document. It packages the identifiers, endpoints, and keys in a standard format.
- A name identifier format. It defines how the subject is named, for example as an email-style value or a persistent opaque identifier.

The relying party must bind all of these together. A valid signature from the wrong issuer is not acceptable. A valid statement with the wrong audience is not acceptable. A statement outside its time window is not acceptable.

## The circle of trust

A circle of trust is the set of participants that have agreed to accept each other's signed statements. The phrase appears in federation literature and in SAML documentation. It is not a technical protocol. It is a governance concept.

Joining a circle means several administrative actions.

1. Exchange metadata that contains endpoints and signing certificates.
2. Record which attributes the asserting side will release.
3. Agree on the identifier format used for subjects.
4. Agree on time limits, logout behaviour, and incident contacts.
5. Plan for certificate rotation and revocation.

Leaving a circle means removing the trust entry. If that removal is forgotten, a former partner can still issue statements that are accepted. This is a common finding in federation reviews. See [[26-Federation-Trust-Abuse]].

> [!warning]+ Narrow trust beats broad trust
>
> A relying party should trust exactly one intended issuer for exactly one application. A wildcard or a default trust setting that accepts any signed statement is dangerous. See [[30-Excessive-Trust]].

## Architecture of a federated SSO exchange

The diagram below shows two organisations. Organization A owns the IdP. Organization B hosts the application. The browser carries messages across the boundary.

```mermaid
flowchart TD
  U["User in organization A"] -->|"authentication request"| IDPA["IdP of organization A"]
  U -->|"authenticates"| IDPA
  IDPA -->|"signed assertion"| U
  U -->|"assertion delivered"| SPB["Application in organization B"]
  SPB -->|"verifies signature and audience"| META["Stored federation metadata"]
  SPB -->|"local session"| U
```

The verifying step is the core of the design. The application in organization B does not ask organization A for the password. It checks the signature using a certificate obtained during setup. It checks the issuer name against stored metadata. It checks that the audience matches its own identifier.

Metadata may be exchanged manually or fetched from a published address. Automatic fetching is convenient but adds risk. A party that controls the metadata address can replace the signing certificate. Many deployments therefore pin a certificate and review rotations explicitly.

## Federation standards

Several standards support federation. Each has a different history and a different community.

| Standard | Origin | Statement format | Typical use |
|---|---|---|---|
| SAML 2.0 | OASIS | Signed XML assertion | Enterprise web federation |
| OpenID Connect | OpenID Foundation | JSON Web Token with an ID token | Modern web and mobile federation |
| WS-Federation | OASIS and Microsoft | Token formats with WS-Security | Older Microsoft stacks |
| Kerberos cross-realm | IETF | Tickets with shared keys | Domain-to-domain trust inside networks |

SAML 2.0 dominates enterprise federation. OpenID Connect is common in cloud and consumer settings. WS-Federation persists in older products. Kerberos cross-realm trust is usually confined to internal networks because it needs direct access to key distribution centres.

A modern design often uses an identity broker to translate between these formats. The broker speaks SAML to one partner and OpenID Connect to another. See [[11-Identity-Broker]].

## Metadata in detail

Metadata is the machine-readable description of a federation participant. In SAML it is an XML document. In OpenID Connect the equivalent information comes from discovery documents and client registration records.

A SAML metadata document declares the entity identifier, the supported protocols, the endpoint addresses, the name identifier formats, and the signing certificate. A relying party imports this document and stores the trust anchor. A change to the document should be reviewed before it is accepted.

A simplified synthetic metadata fragment is shown below. It contains no real keys or addresses.

```xml
<EntityDescriptor entityID="https://idp.partner-a.lab/metadata">
  <IDPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <KeyDescriptor use="signing">
      <KeyInfo xmlns="http://www.w3.org/2000/09/xmldsig#">
        <X509Data>
          <X509Certificate>SYNTHETIC_CERTIFICATE_PLACEHOLDER</X509Certificate>
        </X509Data>
      </KeyInfo>
    </KeyDescriptor>
    <SingleSignOnService
      Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
      Location="https://idp.partner-a.lab/sso"/>
  </IDPSSODescriptor>
</EntityDescriptor>
```

Purpose: the fragment records the issuer name, the signing certificate placeholder, and the single sign-on address of a synthetic partner. Prerequisites: a local lab that uses SAML and accepts metadata imports. Dependencies: none. Replace the placeholder with a certificate generated inside the lab before importing. Never paste a production certificate or key into a note.

A reader can confirm that an imported document declares the expected issuer with a short Python script. The `lxml` package must be installed with `python -m pip install lxml`.

```python
import os
from lxml import etree

path = os.environ["SAML_METADATA_PATH"]
tree = etree.parse(path)
entity_id = tree.getroot().get("entityID")
print("Imported issuer:", entity_id)
expected = "https://idp.partner-a.lab/metadata"
if entity_id != expected:
    raise SystemExit("Issuer mismatch: do not import")
```

The script parses the file and compares the declared entity identifier with an expected value. Expected output is one line naming the issuer. If the values differ, the script exits with an error and the import must stop. This is a small but important validation step. Security considerations: the script does not validate the certificate. That requires a separate check. Limitations: it assumes well-formed XML.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output described above is illustrative.

## Attributes and privacy

Federation often involves releasing attributes about the user. An application may need a display name, an email-style address, a role, or a department. Each attribute is a disclosure. The asserting side should release only what the relying side needs.

Privacy guidance recommends data minimisation. A famous principle in identity literature says that an identity system should disclose as little as possible while still doing its job. In practice this means a subject identifier should be opaque and pairwise. A pairwise identifier differs between relying parties so a site cannot correlate a user across services.

Name identifier formats deserve attention. An email-style address is convenient but leaks information and changes when a person changes address. A persistent opaque identifier is stable and private. A transient identifier changes on every authentication and suits short sessions. Choose deliberately.

## Federation lifecycle

A federation link is not set and forgotten. It has a lifecycle.

1. Planning. Both sides agree on purpose, attributes, and security requirements.
2. Registration. Each side registers the other's endpoints and certificates.
3. Testing. Both sides run a synthetic login and inspect the validation results.
4. Operation. Authentication flows run and logs are collected.
5. Rotation. Signing certificates are renewed before expiry with an overlap window.
6. Review. Both sides confirm the link is still needed and the attributes are still correct.
7. Termination. The trust entry is removed and the certificates are deleted.

Skipping step 7 is a frequent problem. An old partner entry continues to issue accepted statements long after the business relationship ends. A quarterly access review should include federation links, not only user accounts.

## Security analysis

Federation expands the trust surrounding an application. The application no longer controls authentication. It outsources that decision to another party. This creates specific risks.

- A compromised partner IdP can issue valid statements for any subject. The relying party cannot detect this through signature validation alone.
- An overly broad metadata import may accept multiple issuers. A statement from an unintended issuer may then pass validation.
- A stale certificate entry may allow an old key to sign statements after it should have been retired.
- Attribute release may disclose more personal information than necessary.
- Logout requests may be ignored because the two organisations use different protocols.

Mitigations include pinning a single issuer, restricting accepted audience values, short assertion lifetimes, replay caches keyed on assertion identifiers, and regular reviews of federation links. Incident response plans should name a contact at each partner. A compromise on one side must be communicated quickly to the other.

Residual risk cannot be eliminated. Trusting another party means accepting that party's security posture. A relying party can reduce the blast radius by keeping federation links narrow and by requiring step-up authentication for sensitive actions.

## Common mistakes

- Treating federation as a one-time setup with no review process.
- Accepting a metadata document without reading it.
- Using a shared test certificate in production.
- Releasing every available attribute because it is easy.
- Confusing federation with password synchronisation.
- Allowing any issuer that presents a valid signature.

## Comparison with related concepts

Federation is often confused with SSO and with directory sync. The table below separates them.

| Concept | Credential location | What crosses the boundary | Main purpose |
|---|---|---|---|
| SSO inside one domain | Central IdP in the same organisation | Signed proof | One login for local applications |
| Federation | IdP in the asserting organisation | Signed statement across organisations | Cross-organisation access without local passwords |
| Password synchronisation | Copies held in each system | Hashed or encrypted password data | Local login with the same password |
| Directory synchronisation | Directory copies in each system | Account and group objects | Consistent account data, not authentication |

Directory synchronisation may support SSO but does not provide it. It moves data, not authentication decisions.

## Federation in OpenID Connect

OpenID Connect expresses federation differently from SAML. There is no single metadata XML document. The relying party discovers the provider's configuration from a discovery document and registers itself as a client. The discovery document lists the issuer, authorization endpoint, token endpoint, JSON Web Key Set address, and supported scopes.

A federation administrator reads a discovery address that looks like `https://idp.partner-a.lab/.well-known/openid-configuration`. The response is JSON. The relying party uses it to configure the login flow. The issuer value in the document must equal the issuer value in every ID token. This equality is the federation anchor.

The equivalent of metadata exchange is registration. The relying party receives a client identifier and, for confidential clients, a client secret. The provider records an exact redirect address. Exact string matching of the redirect address is required by current OAuth security guidance. A mismatch must fail, not be normalised away.

The table below compares the two approaches.

| Aspect | SAML federation | OpenID Connect federation |
|---|---|---|
| Configuration document | Entity descriptor XML | Discovery JSON plus client registration |
| Trust anchor | Signing certificate in metadata | Issuer name and JSON Web Key Set |
| Statement format | Signed XML assertion | Signed ID token, a JWT |
| Attribute delivery | Attributes inside the assertion | ID token claims and UserInfo endpoint |
| Logout support | Single logout profile | Front-channel and back-channel logout specs |
| Key rotation | Replace certificate in metadata | Refresh JSON Web Key Set on unknown key |

Both models solve the same problem. Both require careful validation. A team should choose the model that matches its applications and its operational skills. See [[12-SAML-for-SSO]] and [[13-OIDC-for-SSO]].

## Real-world scenarios

Three scenarios show how federation is used in practice.

The first is the supply chain portal described earlier. A manufacturer grants supplier staff access to an order system. The supplier IdP asserts identity. The manufacturer application relies on it. The relationship is governed by a contract as well as by metadata. When the contract ends, the federation entry must be removed.

The second is academic identity federation. Universities and research institutions join national or international federations. A student at one institution can access a library resource at another. The resource trusts the institution's IdP. A central federation operator publishes a catalogue of trusted entities. This reduces the number of bilateral agreements.

The third is cloud adoption. A company moves email and applications to a cloud service. The cloud service becomes the IdP. Local applications trust it. This is federation in the sense that authentication happens in a different administrative system, even when the same company operates both.

Each scenario shows the same pattern. One side owns the identity. The other side consumes a signed statement. The trust is explicit and documented.

## Account linking and identity matching

Federation raises a difficult question. When a statement arrives, which local account does it describe? The answer seems obvious when an email-style address is present. In practice identifiers change and collide.

Account linking is the process of associating a federated identifier with a local account. Several approaches exist.

1. A persistent opaque subject identifier is stored at first login and used from then on. This is the most robust approach.
2. An email-style address is matched to a local account. This is convenient but breaks when the address changes.
3. A user is prompted to link the federated identity to an existing account after proving both. This adds user friction but handles migration.

A weak linking flow is a security problem. If an attacker can claim an email-style address that they do not control and have it linked to a victim's account, they gain access. The provider must verify control of the identifier before linking. See the account linking material in the OpenID Connect category of this domain.

Subject identifier ownership also matters. An.email-style address may be reused by an organisation after a person leaves. A persistent opaque identifier avoids this reuse problem. A design should prefer opaque, pairwise identifiers for federation.

## Detailed security analysis

A STRIDE review of federation identifies distinct threats at each step.

Spoofing: an attacker forges an assertion by using a stolen signing key or by exploiting weak signature validation. Mitigation uses hardware-protected keys, strict validation, and short assertion lifetimes.

Tampering: an attacker changes an attribute in transit. Signature verification detects this if the whole assertion is signed. A deployment that signs only part of a document is vulnerable.

Repudiation: an incident cannot be reconstructed because the relying party records only success or failure. Mitigation requires structured audit records at both sides with a shared assertion identifier.

Information disclosure: excessive attributes are released. Mitigation uses attribute release policies and data minimisation.

Denial of service: an attacker floods the assertion consumer endpoint. Mitigation uses rate limiting and validation before expensive cryptographic work where safe.

Elevation of privilege: an assertion for a low-privilege application is replayed against a high-privilege application. Audience checking and replay detection prevent this.

Trust is the central weakness. A signed statement is only as trustworthy as the issuer that produced it. If the asserting side is compromised, every relying party is exposed. This is an unavoidable consequence of federation. Organisations manage it with narrow trust links, monitoring, and incident contracts.

Residual risk should be documented. A relying party may require step-up authentication at the application for sensitive actions even after federation succeeds. A payment approval, for example, might require a fresh MFA prompt. This limits the damage of a stolen federation session.

## Operating a federation at scale

Large federations contain hundreds of entities. Manual metadata handling becomes impractical. Operators use a federation aggregator that signs a catalogue of entity metadata. Relying parties consume the catalogue and verify the aggregator signature.

Scale introduces operational rules.

- Every entity needs a unique and stable identifier. A rename is a migration project.
- Certificate rollover must be staged. Old and new certificates overlap for a defined window.
- Metadata must have an expiry. An entity that is not refreshed should be flagged.
- Automated import must fail closed. A malformed document must not replace a valid trust entry.
- Changes must be logged and reviewed. An unexpected certificate change may signal a compromise.

A small organisation can manage federation manually. A large one needs tooling. The underlying security rules do not change with scale.

## Practical example: validating an audience

The code below shows the kind of check a relying party performs after it receives a statement. It uses only synthetic values and does not implement cryptography from scratch. A real deployment would use a maintained library such as an OIDC or SAML SDK.

```python
import os
import time

EXPECTED_ISSUER = "https://idp.partner-a.lab"
EXPECTED_AUDIENCE = "https://app.partner-b.lab"

def validate_context(claims: dict) -> None:
    if claims.get("iss") != EXPECTED_ISSUER:
        raise ValueError("issuer mismatch")
    audience = claims.get("aud")
    audiences = [audience] if isinstance(audience, str) else list(audience or [])
    if EXPECTED_AUDIENCE not in audiences:
        raise ValueError("audience mismatch")
    now = int(time.time())
    expires = int(claims.get("exp", 0))
    if now >= expires:
        raise ValueError("statement expired")

sample = {
    "iss": os.environ.get("LAB_ISSUER", EXPECTED_ISSUER),
    "aud": EXPECTED_AUDIENCE,
    "exp": int(time.time()) + 300,
}
validate_context(sample)
print("context accepted")
```

Purpose: the function checks issuer, audience, and expiry before an application accepts a statement. Prerequisites: Python 3 and a local lab. Dependencies: none; a real system adds signature verification with a maintained library. Installation is not required beyond Python.

The function rejects a wrong issuer, a wrong audience, or an expired statement. Expected output is the line `context accepted` for the synthetic sample. If the environment variable `LAB_ISSUER` is set to a different value, the script raises `ValueError` with `issuer mismatch`. That behaviour is the intended fail-closed result.

Security considerations: the example does not verify signatures and must never be used alone in production. It demonstrates context checks only. Limitations: it ignores clock skew and replay detection. Testing can set `LAB_ISSUER` to a wrong value and confirm the error.

> [!note]+ Code validation status
>
> The example is marked NOT_TESTED because it was not executed in this environment. The printed output is illustrative.

## Common mistakes revisited

A final list of mistakes helps a designer audit a federation.

- Importing metadata from an untrusted address without pinning the expected issuer.
- Leaving a federation link active after a partnership ends.
- Accepting any audience because the application cannot easily check it.
- Using a long-lived assertion with no replay cache.
- Sharing one signing key across many partners.
- Treating a discovered configuration as trusted without checking the issuer name.

Each mistake turns a controlled trust into an uncontrolled one. The cost of prevention is small compared with the cost of a cross-organisation incident.

## Summary

Federation extends SSO across organisational boundaries. Trust is established through metadata, signing keys, and explicit issuer and audience checks. The model removes password sharing and centralises authentication at the asserting organisation. Its risks come from broad trust, stale configuration, and dependence on a partner's security posture.

## References

- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [SAML Technical Overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html) - OASIS. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [The Kerberos Network Authentication Service (V5), RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) - IETF. July 2005. Accessed 2026-11-27.
- [Metadata for the OASIS Security Assertion Markup Language (SAML) V2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) - OASIS. March 2005. Accessed 2026-11-27.
- [Microsoft Learn: Federation concepts](https://learn.microsoft.com/azure/active-directory/hybrid/whatis-fed) - Microsoft. Accessed 2026-11-27.
