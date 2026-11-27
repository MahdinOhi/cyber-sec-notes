---
title: SAML Identity Provider Configuration
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - identity-provider
  - pysaml2
  - assertion
  - federation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Identity Provider Configuration

> [!info]+ Key idea
>
> The identity provider decides which entity it trusts, what goes into each assertion, how long the assertion is valid, and which key signs it. A correct IdP configuration releases only the attributes a relying party needs, sets tight time windows, and signs with a modern algorithm.

## 1. Introduction: the IdP is the assertion factory

In a SAML federation, the identity provider authenticates the user and issues a signed statement to the service provider. That statement is the basis of the SP's session. If the IdP configuration is loose, the statement may have a long lifetime, the wrong audience, excessive attributes, or a weak signature. The SP can validate the message perfectly and still grant too much access, because the IdP asserted too much.

This note configures the local IdP from [[38-Local-IdP-SP-Setup]], based on the maintained `pysaml2` library and its official example IdP. All identities are synthetic. The colleague note [[40-SP-Configuration]] covers the other half of the federation.

> [!warning]+ Protect the IdP signing key
>
> Whoever holds the IdP's private signing key can issue assertions for any user. Keep the key in a protected store, use a separate key for encryption, and rotate with an overlap window. See [[33-Certificate-Management]].

## 2. What the IdP must decide

Before writing configuration, make the policy decisions explicit.

1. Which relying parties are trusted, identified by their entity IDs.
2. What attributes each relying party receives.
3. Which NameID format and value are used for each relying party.
4. How long assertions and sessions remain valid.
5. Which authentication contexts are acceptable for each application.
6. Whether to require signed AuthnRequests and logout messages from the SP.
7. Which certificate signs responses and which certificate encrypts data sent to the SP.
8. Whether the IdP signs the response, the assertion, or both.

Writing these down first prevents the common failure of copying a default configuration that releases every attribute to every partner.

## 3. Building on the pysaml2 example IdP

The pysaml2 project ships an example IdP under `example/idp2`. It includes `idp.py`, `idp_conf.py.example`, `idp_user.py`, templates, and static files. The example handles the entity configuration, metadata endpoint, login form, session handling, and response signing. Start from it instead of writing an IdP from scratch.

The setup steps are:

1. Copy the example files into the lab `idp` directory.
2. Rename `idp_conf.py.example` to `idp_conf.py` and edit it.
3. Set the IdP entity ID, for example `https://idp.lab.example.test/metadata`.
4. Configure the SSO and SLO endpoints with their binding URIs.
5. Point the signing key and certificate at the lab files from [[38-Local-IdP-SP-Setup]].
6. Define synthetic users in the example user module.
7. Add the SP as a trusted relying party with its entity ID and metadata.
8. Start the IdP and verify its metadata endpoint.

Consult the official pysaml2 documentation and the example configuration for the exact names of options, because they change between releases. Do not guess configuration keys. Verify each generated value by inspecting the metadata and a test assertion.

> [!note+] Verify, do not assume
>
> After configuration, log in through the SP and inspect the assertion as described in [[42-Assertion-Inspection]]. Confirm the issuer, audience, recipient, timestamps, and attributes with your own eyes. A configuration that "looks right" but emits the wrong values is a common source of federation failures.

## 4. The assertions the IdP emits

The content of the assertion determines what the SP can do. A well-formed lab assertion contains the following elements.

```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="_assert_lab01"
                IssueInstant="2026-11-27T10:00:00Z" Version="2.0">
  <saml:Issuer>https://idp.lab.example.test/metadata</saml:Issuer>
  <saml:Subject>
    <saml:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified">
      lab-user-01
    </saml:NameID>
    <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
      <saml:SubjectConfirmationData
          InResponseTo="_req_lab01"
          NotOnOrAfter="2026-11-27T10:05:00Z"
          Recipient="https://sp.lab.example.test/acs" />
    </saml:SubjectConfirmation>
  </saml:Subject>
  <saml:Conditions NotBefore="2026-11-27T09:59:00Z"
                   NotOnOrAfter="2026-11-27T10:05:00Z">
    <saml:AudienceRestriction>
      <saml:Audience>https://sp.lab.example.test/metadata</saml:Audience>
    </saml:AudienceRestriction>
  </saml:Conditions>
  <saml:AuthnStatement AuthnInstant="2026-11-27T10:00:00Z"
      SessionIndex="_session_lab01"
      SessionNotOnOrAfter="2026-11-27T12:00:00Z">
    <saml:AuthnContext>
      <saml:AuthnContextClassRef>
        urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
      </saml:AuthnContextClassRef>
    </saml:AuthnContext>
  </saml:AuthnStatement>
  <saml:AttributeStatement>
    <saml:Attribute Name="cn">
      <saml:AttributeValue>Lab User One</saml:AttributeValue>
    </saml:Attribute>
    <saml:Attribute Name="groups">
      <saml:AttributeValue>lab-users</saml:AttributeValue>
    </saml:Attribute>
  </saml:AttributeStatement>
</saml:Assertion>
```

Purpose: show the fields the IdP must set correctly. Prerequisites: a local IdP and SP. Explanation: `Issuer` names the IdP. `NameID` identifies the subject. `SubjectConfirmationData` binds the assertion to one request, one recipient, and a short lifetime. `Conditions` adds the audience restriction and a second time window. `AuthnStatement` records when and how authentication happened and how long the session may live. `AttributeStatement` carries the released attributes. Expected output: the SP accepts this assertion when its configuration matches. Error handling: a mismatch in any field produces a validation error at the SP. Security considerations: release the minimum attributes needed and use short time windows. Limitations: illustrative XML, `NOT_TESTED` here. Testing: change one field at a time in a lab assertion and observe the SP rejection.

### 4.1 Audience and recipient

The `AudienceRestriction` must contain the exact SP entity ID. The `Recipient` must be the exact ACS URL. These values come from the SP metadata, not from a hand-typed string. If the IdP supports multiple SPs, keep a per-relying-party configuration so one partner never receives another partner's audience value. See [[30-Audience-and-Recipient-Validation]].

### 4.2 Time windows

Use a short assertion lifetime, for example five minutes. The `NotOnOrAfter` on subject confirmation is often the same as or earlier than the conditions value. `SessionNotOnOrAfter` can be longer because it limits the SP session after login, not the assertion. Keep the IdP and SP clocks synchronised; see [[32-Clock-Skew]].

### 4.3 Authentication context

`AuthnContextClassRef` states how the user authenticated. The lab example uses password protected transport. An SP that requires a stronger method must set `failOnAuthnContextMismatch` and request the appropriate context. The IdP must not claim a stronger context than it actually performed. See [[17-Authentication-Context]].

## 5. Attribute release policy

Attribute release is a privacy and least-privilege decision. Configure a mapping from relying party to attributes rather than releasing everything the user record contains.

```python
# Synthetic lab users only. No real personal data.
LAB_USERS = {
    "lab-user-01": {"cn": "Lab User One", "groups": ["lab-users"]},
    "lab-admin-99": {"cn": "Lab Admin", "groups": ["lab-admins"]},
}

# Per-relying-party release policy.
RELEASE_POLICY = {
    "https://sp.lab.example.test/metadata": ["cn", "groups"],
}


def attributes_for(entity_id, user_id):
    """Return only the attributes allowed for this relying party."""
    allowed = RELEASE_POLICY.get(entity_id)
    if allowed is None:
        raise PermissionError("Unknown relying party")
    user = LAB_USERS.get(user_id)
    if user is None:
        raise KeyError("Unknown synthetic user")
    return {name: user[name] for name in allowed if name in user}
```

Purpose: implement least-privilege attribute release in a lab IdP. Prerequisites: a synthetic user store and a relying-party registry. Explanation: the policy maps an entity ID to a list of attribute names. The function returns only those attributes. An unknown relying party is rejected. Expected output: the SP receives `cn` and `groups`, nothing else. Error handling: an unknown entity ID must not fall back to a default release-all policy. Security considerations: never put real personal data in the user store, and never release attributes not needed by the SP. Limitations: illustrative code, `NOT_TESTED` in this environment. Testing: add a new attribute to a lab user and confirm it is not released until the policy is updated.

## 6. Signing and encryption settings

Configure the IdP to sign with SHA-256 or stronger. Sign the assertion at minimum; signing both the response and the assertion gives the SP defence in depth and matches the `wantMessagesSigned` and `wantAssertionsSigned` settings in [[40-SP-Configuration]]. Use a separate encryption certificate when the SP sends encrypted messages or when the IdP encrypts assertions to the SP.

```json
{
  "entityId": "https://idp.lab.example.test/metadata",
  "signingCert": "LAB_IDP_SIGNING_CERTIFICATE",
  "signingKeyFile": "certs/idp-signing.key",
  "signatureAlgorithm": "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
  "digestAlgorithm": "http://www.w3.org/2001/04/xmlenc#sha256",
  "signResponse": true,
  "signAssertion": true,
  "assertionLifetimeSeconds": 300
}
```

Purpose: show the key security decisions for an IdP. Prerequisites: pysaml2 configured from its official example. Explanation: the certificate and key identify the signer. The algorithm identifiers select SHA-256. Both response and assertion signing are enabled. The assertion lifetime is five minutes. Expected output: assertions signed with RSA-SHA256 and a short validity window. Error handling: a missing key file prevents startup. Security considerations: never use SHA-1, and do not extend the lifetime without a reason. Limitations: this is an illustrative shape, not a verified pysaml2 configuration format; use the option names from the installed version. Testing: inspect a captured assertion and confirm the algorithm URI, signature, and timestamps.

## 7. Request and logout handling

The IdP should require signed AuthnRequests when a relying party's metadata declares `WantAuthnRequestsSigned`. Verify the signature with the SP's public certificate from metadata. Validate the `Destination` on incoming requests against the IdP's SSO URL. This protects the IdP from injected requests and limits open redirector abuse.

For single logout, configure the IdP's SLO endpoint and bind it to the SP's SLO endpoint from metadata. Include the `SessionIndex` and NameID in logout requests so the SP can identify the session to end. Validate incoming LogoutResponses against the ID of the outgoing request. See [[09-Single-Logout-Service]] and [[26-Single-Logout-Profile]].

## 8. Security analysis

### 8.1 Assets and trust boundaries

The assets are the signing key, the synthetic user store, and the assertions the IdP issues. The trust boundary is the SP, whose requests arrive through the browser. Requiring signed requests and validating destinations protects that boundary.

### 8.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Over-release of attributes | Default release-all policy | Per-relying-party allowlist |
| Long-lived assertion | Wide time window | Short lifetime plus skew |
| Weak signature | SHA-1 configuration | Pin SHA-256 or stronger |
| Wrong audience | Hand-typed value | Derive from SP metadata |
| Injected AuthnRequest | Unsigned request accepted | Require signed requests where declared |
| Key compromise | Shared signing key | Separate keys, rotation, protected store |

### 8.3 Residual risk

A compromised IdP can issue false assertions for any subject. No SP-side validation detects that. IdP hardening, monitored logs, and strong administrative controls are the compensating measures. A local lab lets the learner practise these controls without real users.

## 9. Common mistakes and misconceptions

- Releasing every attribute to every SP because it is convenient in a lab.
- Setting a long assertion lifetime to avoid clock problems.
- Signing only the response when the SP requires assertion signatures.
- Copying an SP entity ID by hand instead of reading metadata.
- Claiming an authentication context stronger than the one performed.
- Reusing the IdP signing key for encryption.
- Assuming the example configuration is production-ready without review.

## 10. Relation to other topics

- [[38-Local-IdP-SP-Setup]] builds the lab.
- [[39-Metadata-Generation]] publishes the IdP and SP metadata.
- [[40-SP-Configuration]] configures the relying party.
- [[42-Assertion-Inspection]] verifies what the IdP actually emitted.
- [[18-Attribute-Statements]] explains attribute statements.
- [[17-Authentication-Context]] explains authentication contexts.
- [[26-Single-Logout-Profile]] covers logout behaviour.

## 11. Summary

Configure the IdP by deciding trust, attribute release, naming, lifetimes, and signing first, then implementing those decisions in the pysaml2 example. Use metadata for entity IDs and endpoints, release only necessary attributes, set short validity windows, sign with SHA-256 or stronger, and protect the signing key. Inspect a real lab assertion to confirm the configuration produced the intended values.


## 8. Mapping configuration to the message

A useful mental model is that every IdP setting appears somewhere in the assertion. The entity ID becomes `Issuer`. The relying-party configuration becomes `AudienceRestriction` and `Recipient`. The lifetime setting becomes `NotBefore` and `NotOnOrAfter`. The authentication method becomes `AuthnContextClassRef`. The attribute release policy becomes `AttributeStatement`. The signing key produces `Signature`. This mapping is why inspection is so valuable: it verifies that configuration produced the intended message.

```mermaid
flowchart TD
  C["IdP configuration"] --> E["Issuer and entity ID"]
  C --> A["Audience and recipient"]
  C --> T["NotBefore and NotOnOrAfter"]
  C --> X["AuthnContextClassRef"]
  C --> Y["AttributeStatement"]
  C --> S["XML Signature"]
  E --> M["Assertion"]
  A --> M
  T --> M
  X --> M
  Y --> M
  S --> M
```

The diagram shows that the assertion is the output of the whole configuration, not just the user store. A mistake in any branch reaches the SP. Inspecting a real assertion is the only reliable way to confirm the branches.

## 9. Authenticating the synthetic user

The example IdP from pysaml2 includes a user module used by its login form. Replace the example users with two synthetic entries and keep them in a single file. Do not reuse real usernames or real email addresses. Add only the attributes the SP needs, because the IdP cannot control what the SP does with released data.

The login form itself should not reveal whether a username exists. A generic failure message is a good habit even in a lab, because it becomes a default when the example is copied elsewhere. Rate limit attempts where the example supports it, and log failed attempts without recording entered passwords.

Step-up authentication can be modelled by giving `lab-admin-99` a stronger authentication context than `lab-user-01`. The IdP must only claim the context that actually occurred. Claiming a stronger context without performing the corresponding authentication defeats the SP's assurance check. See [[03-Step-Up-and-Adaptive-Authentication]] in the MFA folder for the underlying idea.

## 10. Session and logout coordination

The IdP maintains its own session for the user. `SessionIndex` in the assertion identifies that session so the SP can include it in a logout request. The IdP must keep the mapping from SessionIndex to its local session until logout or expiry. If the mapping is lost, logout cannot propagate to the right session.

`SessionNotOnOrAfter` tells the SP how long the session may live. Set it consistently with the IdP session policy. A value longer than the IdP session means the SP may keep a session after the IdP has ended its own, which weakens single logout. A shorter value causes users to be logged out at the SP while the IdP session remains. Neither is a security failure, but inconsistency is confusing.

Log out both ways in the lab. SP-initiated logout starts at the SP and returns a LogoutResponse. IdP-initiated logout starts at the IdP and sends a LogoutRequest to the SP. Confirm both paths clear the correct session. Check the `InResponseTo` value on the response against the outgoing request ID, as described in [[31-InResponseTo-Validation]].

## 11. Review checklist for the IdP

1. Confirm each relying party has exactly one entity ID with the correct metadata.
2. Confirm attribute release is a per-party allowlist, not a global default.
3. Confirm the signing certificate and key match the published metadata.
4. Confirm the signature algorithm is SHA-256 or stronger.
5. Confirm assertions have short validity windows.
6. Confirm the audience and recipient come from the SP metadata.
7. Confirm the authentication context reflects what actually happened.
8. Confirm the encryption certificate is separate if encryption is enabled.
9. Confirm logout endpoints and SessionIndex handling work in both directions.
10. Confirm all users are synthetic and no real directory is connected.

Run the checklist after every IdP change and confirm with a captured assertion. Configuration files are easy to edit and hard to verify by reading; the message is the evidence.

## 12. Summary

The IdP configuration determines the trust, content, lifetime, and signature of every assertion. Build on the maintained example, derive entity IDs and endpoints from metadata, release only required attributes, set short windows, sign with modern algorithms, and protect the signing key. Inspect a real assertion to confirm each decision, and test logout in both directions. The SP can only validate what the IdP asserts; a careful IdP makes the whole federation safer.


## 13. Working with the example configuration files

The pysaml2 example IdP ships a configuration template and a small user module. Read them before editing. The template shows where the entity ID, endpoints, key files, and metadata live, and the user module shows how the login form finds an account. Keeping changes small makes upgrades easier: a heavily modified example is hard to compare with a newer upstream version.

Rename rather than overwrite the template so the original remains for comparison. Record each changed setting with a reason in the build note. When the library is upgraded, diff the new template against the old one and reapply the changes. This is faster than debugging a configuration that silently lost a setting during an upgrade.

The example's login form is for demonstration. It is acceptable in the isolated lab, but it should not be copied into a real deployment without review. Add generic error messages and rate limiting if the lab is used to demonstrate failed logins. The SAML protocol assumes the IdP performs authentication properly; a demonstration login form is not a production authenticator.

## 14. Observing configuration changes in the assertion

Make one change at a time and inspect the resulting assertion. Change the attribute release list and confirm an attribute disappears. Change the assertion lifetime and confirm the timestamps move. Change the entity ID and confirm both the issuer and the audience change, then watch the SP reject the message because its expected issuer no longer matches. These experiments connect configuration to the fields the SP validates.

Keep a table with the setting changed, the field observed, and the SP result. After a few rounds the mapping becomes intuitive. A reader who can predict which field a setting controls can diagnose a federation by reading one captured response. That is the practical skill this module is designed to build.

Do not make changes to a live IdP for these experiments. The lab IdP exists so that a wrong setting produces a local error rather than an outage. Restore the baseline after every experiment and confirm a clean login before moving on.

## 15. Relationship to identity assurance

A SAML assertion is a statement about an authentication event. The strength of that statement depends on how the IdP authenticated the user. NIST SP 800-63-4 provides digital identity guidelines, including authenticator assurance levels. A password-only lab login represents a low level. An IdP that uses a second factor can claim a stronger authentication context, and an SP that requires that context can enforce the stronger assurance.

The IdP must never claim a context it did not perform. Claiming a phishing-resistant method after a password login defeats the purpose of the field. Implement the authentication first, then set the context to match. In the lab, model this by assigning different contexts to the two synthetic users and confirming the SP can require one of them.

Attributes are another assurance input. An attribute released by the IdP may come from a directory that is stale or unverified. The SP should treat attributes as claims from a trusted issuer, not as independently verified facts. Authorization policy should use them with that understanding.

## 16. Summary of configuration responsibilities

The IdP owns the authentication event, the assertion content, the key used to sign it, and the lifetime of the statement. The SP owns validation, session creation, and authorization. Neither can compensate for a mistake in the other. A careful IdP configuration makes the SP's job straightforward; a careless one creates errors that look like SP failures. Inspect the message after every change and keep the lab baseline working.

## 17. Practice exercises

Change one IdP setting at a time and inspect the resulting assertion. Remove an attribute from the release policy and confirm it disappears. Shorten the assertion lifetime and confirm the timestamps move. Change the audience to another SP entity ID and watch the original SP reject the response. Set a different authentication context and confirm the SP can require it. Restore the baseline after each change.

The goal is to build a reliable mental map from configuration to XML. Once that map exists, a federation error becomes a short search: read the failing field, find the setting that produces it, fix that setting. Without the map, an operator changes settings at random until the error disappears, which often leaves weaker controls behind.

Keep the exercise table with the setting, the observed field, and the SP result. Do not record passwords or private keys. After the exercises, run one clean login and verify that every field matches the documented baseline.

### Note on verification

Never trust a configuration file to describe what the IdP actually emits. The assertion is the output, and only the output matters to the SP. After each change, capture a response and read the issuer, audience, recipient, timestamps, authentication context, attributes, and signature algorithm. If a field does not match the intended policy, fix the configuration before proceeding. This habit is the difference between an IdP that is configured and an IdP that is known to be configured correctly.

### Closing reminder

An IdP issues statements that other systems trust. Configuration is how those statements are shaped. Release only what a relying party needs, keep lifetimes short, sign with modern algorithms, and confirm the output by inspection. A careful IdP makes the SP's validation straightforward; a careless one turns normal logins into errors and weakens the whole federation.
## References

- [pysaml2 project](https://github.com/IdentityPython/pysaml2) — IdentityPython. Accessed 2026-11-27.
- [pysaml2 example IdP](https://github.com/IdentityPython/pysaml2/tree/master/example/idp2) — IdentityPython. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
