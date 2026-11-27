---
title: Federation and Trust
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - federation
  - trust
  - circle-of-trust
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Metadata
  - OASIS SAML 2.0 Security and Privacy Considerations
---

# Federation and Trust

> [!info]+ Key idea
>
> A federation is a set of independent organizations that agree to exchange identity information under shared rules. Trust in SAML is established locally by loading another party's metadata and pinning its keys, not by asking a global authority.

Federation is the reason SAML exists. A user belongs to one organization and needs to use a service run by another organization. Neither side controls the other. They need a way to agree on identity without sharing a user database or a password. This note explains how that agreement is built and maintained.

## 1. What federation means

Identity federation is an agreement between separate administrative domains to recognize each other's identity assertions. The word "domain" here means a security boundary, not a DNS domain. Each organization keeps control of its own users. The service organization does not need to create or manage those users locally.

A simple example makes this concrete. A university runs an identity provider for its students. A research portal runs a service provider. The two organizations sign an agreement. The university publishes metadata that names its single sign-on endpoint and its signing certificate. The portal loads that metadata. A student can now sign in to the portal with the university account. The portal never sees the student's password.

Three properties define a federation.

1. The participants remain independent. Each runs its own systems.
2. The participants exchange metadata so they know each other's endpoints and keys.
3. The participants agree on policy, such as which attributes are released and how long assertions live.

## 2. Circle of trust

SAML uses the term circle of trust for a group of systems that have established trust relationships. The circle is not a technical protocol message. It is a description of the operational arrangement.

Inside a circle of trust, an SP accepts assertions from the IdPs in the circle. An IdP agrees to send assertions only to SPs in the circle. The circle is defined by metadata and by configuration, not by a central server that grants permission at runtime.

The diagram shows a small circle with one IdP and three SPs.

```mermaid
flowchart TD
  A["Identity provider"] --> B["Service provider accounting"]
  A --> C["Service provider library"]
  A --> D["Service provider laboratory"]
  B --> E["Shared metadata bundle"]
  C --> E
  D --> E
  A --> E
```

Each arrow represents a configured trust relationship. The shared metadata bundle is one way to distribute the descriptions of all participants. In practice each system may load only the metadata it needs.

## 3. Trust models

There is no single way to decide that a key is trustworthy. SAML deployments use several models.

### 3.1 Metadata pinning

The SP stores the IdP's signing certificate in local configuration or in a metadata file that was obtained through a trusted channel. When a signed assertion arrives, the SP verifies it with that pinned key. This is the most common model.

The strength of the model depends on how the metadata was obtained. Downloading metadata over HTTPS from the IdP's own site is reasonable if the site is well protected. Receiving metadata by email from an unknown contact is not. Federations often require metadata to be signed by a federation operator.

### 3.2 PKIX validation

Some deployments validate the IdP's certificate against a public key infrastructure (PKIX). The certificate chain leads to a trusted certificate authority. The SP checks the chain, the validity dates, and possibly revocation. This model is common when a commercial certificate authority is part of the agreement.

PKIX does not by itself prove that the certificate belongs to the expected IdP. The SP must still check the entity identifier and often the certificate fingerprint. A valid certificate for the wrong entity is not acceptable.

### 3.3 Federation operator or aggregator

A federation operator collects metadata from many participants, signs the combined bundle, and publishes it. Each SP trusts the operator's signature and uses the bundle to learn all participants. This scales well because each SP trusts one signing key instead of many.

An aggregator does not vouch for the security practices of every member by default. The operator's signature proves that the metadata was published by the operator. The policy of the federation determines what inclusion means.

### 3.4 Discovery service

When an SP belongs to several federations, a user may need to choose an IdP. A discovery service shows a list of IdPs and records the choice in a cookie. The SP then sends the `AuthnRequest` to the chosen IdP. The discovery service is a separate component and is not defined by the SAML core specification.

## 4. What trust actually covers

Trust in SAML is narrower than many people assume. When an SP trusts an IdP, it accepts that:

- assertions signed with the IdP's key were created by the IdP;
- the IdP followed its authentication policy for the stated authentication context;
- the attributes in the assertion reflect the IdP's record for the subject.

The SP does not automatically accept that the user is physically present, that the user's device is healthy, or that the attributes are still current. Those properties require extra signals or policy.

> [!important]+ Trust is about assertions, not about sessions
>
> A signed assertion proves that an event happened at the IdP. It does not give the SP control over the IdP session. Single logout exists because sessions remain separate even after a federation is established.

## 5. Federation agreement content

A technical federation needs a written agreement. The agreement should cover the following points.

- The legal identity of each participant and the entity identifiers used in metadata.
- The authentication methods the IdP promises to use and the corresponding authentication context classes.
- The attributes that may be released, their names, and their formats.
- The maximum lifetime of assertions and sessions.
- How keys are rotated and how new metadata is published.
- Incident reporting contacts and expected response times.
- Rules for logging, privacy, and retention of identity data.
- The process for removing a participant from the federation.

The technical controls cannot replace these rules. A signed assertion from a compromised IdP is still accepted unless the SP has a way to revoke trust.

## 6. Identity federation versus provisioning

It helps to distinguish federation from provisioning.

| Property | Identity federation | Provisioning |
|---|---|---|
| Where the account lives | At the IdP | At the SP |
| What crosses the boundary | Assertions with attributes | Account records |
| Timing | At each login | In advance and on changes |
| Password storage | Only at the IdP | At the SP as well |
| Deprovisioning | Stop accepting assertions | Delete or disable the local account |
| Typical protocol | SAML, OpenID Connect | SCIM, LDAP sync, database sync |

Federation does not remove the need for account mapping. The SP still needs a local record for the user, or a deterministic rule that maps the NameID to an application identity. Many systems create a "just in time" account on first login. That process needs its own controls. See [[14-NameID]].

## 7. Trust lifecycle

Trust is not a one-time setup. It has a lifecycle.

1. Onboarding. The parties exchange metadata over an agreed channel. Each verifies the other's identity through an out-of-band method.
2. Configuration. Each side loads the metadata and selects the endpoints and keys it will use.
3. Operation. Assertions flow. Both sides monitor failures.
4. Key rotation. A new key is added to metadata before it is used. The old key stays long enough for cached metadata to update.
5. Metadata refresh. Each side reloads metadata before `validUntil` and caches it for `cacheDuration`. See [[10-Metadata-Exchange]].
6. Suspension or removal. The party is removed from the metadata bundle and its keys are no longer accepted.

A failure at any stage can break logins or create a security gap. This is why metadata has validity fields and why key rollover needs care. See [[33-Certificate-Management]].

## 8. Threats to the trust relationship

Several attacks target federation trust rather than a single message.

- Rogue IdP. An attacker registers a new IdP in a federation and lures users to it. Discovery services and clear branding help users notice.
- Metadata poisoning. An attacker modifies metadata to replace a signing certificate. Signed metadata and strict channel controls defend against this.
- Stale metadata. A revoked key remains trusted because caches were not refreshed. Short `validUntil` values and monitoring help.
- Namespace confusion. A look-alike entity identifier is used to impersonate a real participant. Exact string comparison is required.
- Attribute inflation. An IdP releases more attributes than the SP expects. The SP should ignore attributes it does not need.

The message-level attacks are covered in [[27-XML-Signature-Wrapping]] through [[36-Weak-Algorithms]].

## 9. Checking trust in practice

A useful lab exercise is to compare the issuer in an assertion with the entity identifier in trusted metadata. The following Python snippet reads both files and reports a mismatch. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
import sys

MD = "{urn:oasis:names:tc:SAML:2.0:metadata}"
SAML = "{urn:oasis:names:tc:SAML:2.0:assertion}"

metadata = ET.parse(sys.argv[1]).getroot()
assertion = ET.parse(sys.argv[2]).getroot()

expected = metadata.get("entityID")
actual = (assertion.findtext(f"{SAML}Issuer") or "").strip()

print("Metadata entityID:", expected)
print("Assertion Issuer:", actual)
print("Match:", expected == actual)
```

Purpose: to demonstrate exact issuer comparison, which is one part of trust validation.

Prerequisites: Python 3.9 or later. Two local XML files, one metadata and one assertion.

Installation: none.

Execution: `python check_issuer.py idp-metadata.xml assertion.xml`.

Expected output format: two label lines and a `Match:` line with `True` or `False`.

Error handling: malformed XML raises `ParseError`. A missing issuer gives an empty string and a `False` match.

Security considerations: this snippet does not verify the signature. It only teaches the issuer comparison. Never use it as a complete validator.

Limitations: nested metadata entities and encrypted identifiers are not handled.

Testing: `NOT_TESTED`. Create synthetic files for the lab.

## 10. Design guidance

Keep federation simple and explicit.

- Use one stable `entityID` per system and never reuse it for a different purpose.
- Prefer signed metadata from a federation operator when many parties are involved.
- Set `validUntil` short enough to force regular refresh but long enough to survive an outage.
- Keep a separate signing key and encryption key.
- Document the attribute names and formats in the agreement.
- Monitor validation failures; a sudden change often means metadata or keys changed.

> [!warning]+ Do not trust discovery alone
>
> A discovery page that lists an IdP does not prove that the IdP is authorized for your application. The SP must still check the issuer of every assertion against its local trust configuration.

## 11. Relationship to other notes

[[05-Metadata]] describes the document that carries trust information. [[10-Metadata-Exchange]] describes how it moves. [[11-Signing-and-Encryption-Certificates]] explains the keys. [[19-XML-Signature]] explains how a signature is verified. The `SSO/` module discusses federation failures at the architecture level.

## 12. Operating a federation day to day

A federation is an operational system, not a one-time configuration. Daily work falls into a few recurring activities.

- Monitor metadata expiry across all entities. A calendar entry is not enough; automate the check.
- Review new entity registrations. Look for look-alike entity identifiers and copied certificates.
- Track key rotation dates and confirm that old keys are removed only after every cache has refreshed.
- Collect validation failure statistics from SPs. A spike often means a key or endpoint changed at an IdP.
- Maintain an incident contact list with named people and tested communication channels.
- Publish an attribute registry so that SPs know what each attribute name means.

An operator who treats metadata as static configuration will eventually cause an outage. Treat it as live security state.

## 13. Privacy and data protection

Federation moves personal data across organizational boundaries. Privacy is therefore a core design concern, not an afterthought.

Data minimization is the first rule. An SP should request only attributes it needs. An IdP should release only what the federation agreement allows. A department name is enough for many applications; a full directory record is not.

Purpose limitation is the second rule. Attributes released for login should not be reused for unrelated purposes without a new agreement. Logging should record that an assertion was received, not necessarily every attribute value it carried.

Transparency is the third rule. Users should know which IdP they are signing in with and which attributes are shared. Discovery pages and consent screens help, but they must be designed carefully so users do not click through blindly.

| Principle | Practical action |
|---|---|
| Data minimization | Request and release the smallest attribute set |
| Purpose limitation | Do not reuse login attributes for analytics |
| Transparency | Show the IdP name and the destination application |
| Retention control | Limit how long assertions and logs are kept |
| Accountability | Record who changed metadata and when |

## 14. Revoking trust

Adding trust is easy. Removing it is harder and more important.

To revoke an IdP, the federation operator removes its entity from the bundle or marks its metadata as invalid. Each SP must refresh its metadata before the revocation takes effect. Until then, the old key still works. This is why short cache durations matter.

To revoke a compromised key, the IdP publishes metadata without that key and begins signing with a fresh key. SPs that load the new metadata stop trusting the compromised key. The old key must be removed from every metadata copy, including backups and old bundles.

Immediate isolation may require additional steps. Block the entity at the SP with a local deny list. Rotate any sessions created from assertions signed by the compromised key. Review logs for logins during the exposure window.

> [!warning]+ Revocation is not instant
>
> A signed metadata bundle that is cached for 48 hours means a revoked key may remain valid for up to 48 hours. Plan cache durations with incident response in mind, not just convenience.

## 15. Scaling a federation

Small federations exchange metadata by hand. Large ones need automation.

A large federation typically uses the following pattern.

1. Members submit metadata to an operator through a controlled process.
2. The operator validates syntax, checks for duplicate entity identifiers, and applies policy about allowed roles and algorithms.
3. The operator signs a combined `EntitiesDescriptor` and publishes it at a stable URL.
4. Members fetch the bundle on a schedule and verify the operator's signature.
5. Each member selects the entities it needs and ignores the rest.

Validation at the operator is important. A member that publishes an entity identifier identical to another member's can impersonate that member. Duplicate detection and unique naming rules prevent this.

At very large scale, a query service replaces the full bundle. A query service returns only the metadata for one entity. This reduces bandwidth and simplifies client configuration, but it adds a runtime dependency. Availability of the query service becomes part of the login path.

## 16. Federation failure case study

Consider a synthetic incident. An SP begins rejecting all logins from one IdP on a Monday morning. Nothing changed in the application code.

An investigation finds the following sequence.

1. The IdP rotated its signing key on Friday and published new metadata with both keys.
2. The federation bundle was regenerated and signed on Friday.
3. The SP caches metadata for 48 hours.
4. On Sunday the IdP removed the old key from its own metadata and began signing with the new key only.
5. The SP still held the Friday bundle, which contained both keys, so it should have accepted the new key.
6. A second change removed the IdP entity entirely from the bundle because of a naming collision introduced by a new member.
7. Monday's login failed because the SP no longer had any trust information for the IdP.

The lesson is that rotation and registration changes can interact. Never combine a key change with a membership change in the same deployment window. Monitor the bundle for unexpected removals, not just invalid signatures.

## 17. Common federation mistakes

1. Treating an entity identifier as a URL that must resolve. It is a name.
2. Allowing duplicate entity identifiers across members.
3. Publishing private keys in metadata by mistake.
4. Using very long cache durations to reduce operational work.
5. Ignoring validation failures until users complain.
6. Assuming a signed bundle means every member is equally trustworthy.
7. Removing old keys before caches refresh.

Each mistake has a control described earlier in this note or in [[10-Metadata-Exchange]].

## 18. Learning checklist

You should now be able to do the following.

1. Define a federation and a circle of trust in your own words.
2. Explain why trust is local rather than global.
3. Compare metadata pinning with PKIX validation.
4. Name five items that belong in a federation agreement.
5. Distinguish federation from provisioning.
6. Describe a key rotation sequence.
7. Explain why revocation is not immediate.

## 19. Selecting a trust model

Choosing between metadata pinning and PKIX validation is a real design decision. The right answer depends on the federation.

Pinning works well when the set of participants is known and stable. Each SP loads metadata from the operator and trusts the exact keys in it. There is no need for a certificate authority, chain validation, or revocation checking. The operational burden is small, and the trust decision is easy to explain during an audit.

PKIX validation works well when participants obtain certificates from a common authority and that authority has a mature revocation process. It adds chain building, name checking, and revocation checks. It also adds failure modes. A certificate that is valid but belongs to the wrong entity is still a problem, so a name or fingerprint check must remain.

Many deployments combine them. They validate the federation bundle's signature against a pinned operator key, then accept the member keys published inside the bundle. This gives a single trust anchor while still scaling to many members.

The following questions guide the choice.

1. How many participants are there, and how often do they change?
2. Is there an operator that can sign a bundle?
3. Is there a certificate authority with a reliable revocation service?
4. Who is responsible when a key is compromised?
5. Can the team explain the model to an auditor in one paragraph?

If the last question cannot be answered, the model is too complex for the organization.

## 20. Trust and the user experience

Trust decisions are invisible to users, but their effects are not. A user sees a login page, maybe a discovery page, and then the application. If the IdP name is unclear, a user cannot tell whether they are signing in to the expected organization.

Discovery pages should show recognizable names and logos from metadata, not raw entity identifiers. The `Organization` and `ContactPerson` elements in metadata help here. They are descriptive rather than security-relevant, but they support user judgement.

A user who is redirected to an unexpected login page should be able to stop. Clear branding and a stable URL help. This is a defence against a rogue IdP in the federation. Technical checks at the SP cannot detect a user who willingly signs in at the wrong place.

## 21. Summary

Federation turns a local login into a shared arrangement. Trust is created by exchanging metadata through a protected channel and by pinning the keys found there. It is maintained by refreshing metadata, rotating keys with overlap, and revoking trust when needed.

The agreement between organizations is as important as the XML. It defines what assertions mean, what attributes may be released, and who responds when something goes wrong. A technically correct SAML deployment without a clear agreement still fails in practice.

The next notes in this group describe the metadata document itself, how it moves, and how keys are managed. Together they provide the operational detail behind the federation concepts introduced here.

One more practical point deserves emphasis. A federation should be able to answer a simple question at any time: which IdPs does this SP currently trust, and which keys are valid for each? If the answer requires reading several files and asking a colleague, the federation is not ready for production. Keep a single authoritative view of trust and generate configuration from it.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Federation` | Independent domains agreeing to exchange identity data |
| `Circle of trust` | Set of systems with configured trust |
| `Metadata pinning` | Trusting an exact key from metadata |
| `PKIX` | Validating a certificate chain |
| `Aggregator` | Operator that signs a metadata bundle |
| `Discovery service` | Helps a user choose an IdP |
| `Circle` | Group of participants |
| `Relying party` | Another term for service provider |
| `Attribute release` | Policy controlling shared attributes |
| `Revocation` | Removing trust |

| Common mistake | Correct approach |
|---|---|
| Treating an entityID as a fetchable URL | Treat it as a permanent name |
| Allowing duplicate entity identifiers | Enforce uniqueness |
| Using long cache durations | Shorten and monitor |
| Skipping the federation agreement | Document policy and incident contacts |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What is identity federation?

   Answer: An agreement between organizations to recognize each other's assertions.

2. How is trust established?

   Answer: By loading the other party's metadata and pinning its keys.

3. Is trust global?

   Answer: No. It is configured locally by each participant.

4. What does a federation operator do?

   Answer: Collects, validates, signs, and publishes member metadata.

5. What should an agreement cover?

   Answer: Authentication methods, attributes, lifetimes, keys, and incident response.

6. How is federation different from provisioning?

   Answer: Federation sends assertions at login; provisioning creates accounts ahead of time.

7. Why is revocation not instant?

   Answer: Cached metadata may keep an old key trusted until it refreshes.

8. What is a rogue IdP?

   Answer: An attacker-controlled IdP that users may be lured to.

9. Why does user interface matter?

   Answer: Users must recognize the IdP they are signing in with.

10. What is data minimization?

   Answer: Release only the attributes the application needs.

11. What happens on key rotation?

   Answer: New key is added before the switch; old key is removed after caches refresh.

12. Can a signed bundle contain a bad record?

   Answer: Yes. Signature proves publisher, not correctness for your deployment.

## References

- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Conformance Requirements](https://docs.oasis-open.org/security/saml/v2.0/saml-conformance-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS Approved Errata for SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
