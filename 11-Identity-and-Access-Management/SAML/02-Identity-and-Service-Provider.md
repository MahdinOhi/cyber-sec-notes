---
title: Identity Provider and Service Provider
module: Identity and Access Management
category: SAML
difficulty: Beginner
tags:
  - saml
  - idp
  - sp
  - roles
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Metadata
---

# Identity Provider and Service Provider

> [!info]+ Key idea
>
> The identity provider authenticates the user and signs statements about that user. The service provider hosts the application and validates those statements before creating a local session. The two roles are defined by what they do, not by which product implements them.

SAML divides the world into roles. A single software product may play more than one role, but the roles stay logically separate. This note explains each role in detail, the endpoints each one exposes, and the obligations each one carries. The broader picture is in [[01-SAML-Fundamentals]] and [[07-SAML-Architecture]].

## 1. Why split the roles

Before federation, an application stored its own user list and its own password hashes. Every new application meant another account for each user. This created three problems.

1. Users reused passwords, so one leak affected many applications.
2. Administrators had to disable accounts in many places when a person left.
3. Applications had to implement password storage, reset flows, and multi-factor logic themselves.

SAML separates authentication from the application. The identity provider becomes the single place that knows how to authenticate a person. The service provider becomes a consumer of signed statements. This is the same idea as a central login service, but expressed as an open standard.

The separation creates a trust boundary. Everything the SP learns about the user comes across that boundary in an assertion. The SP must treat the assertion as untrusted input until it has verified it.

## 2. The identity provider

The identity provider (IdP) is the system that establishes who the user is. In SAML terms, the IdP is the issuer of assertions. The value in the `Issuer` element is normally the entity identifier of the IdP from its metadata.

### 2.1 Responsibilities

The IdP performs these functions.

- It authenticates the principal. Authentication may use a password, a certificate, a hardware token, or a multi-factor method.
- It maintains an authentication session so that a user who just signed in does not have to sign in again immediately.
- It decides which attributes may be released to a specific SP. This is called attribute release policy.
- It constructs assertions with the required statements and conditions.
- It signs the assertion or the response with its private signing key.
- It publishes metadata that lists its endpoints, its supported bindings, and its public keys.
- It tracks session indices so that single logout can find and terminate sessions.

### 2.2 Endpoints

A SAML IdP exposes several endpoints. Each is described in metadata with a binding and a location.

| Endpoint | Metadata element | Purpose |
|---|---|---|
| Single sign-on service | `IDPSSODescriptor` / `SingleSignOnService` | Receives `AuthnRequest` messages from SPs |
| Single logout service | `IDPSSODescriptor` / `SingleLogoutService` | Receives and sends `LogoutRequest` and `LogoutResponse` |
| Artifact resolution service | `IDPSSODescriptor` / `ArtifactResolutionService` | Accepts `ArtifactResolve` and returns `ArtifactResponse` |
| Manage name identifier service | `IDPSSODescriptor` / `ManageNameIDService` | Handles identifier changes and termination |
| Attribute authority | `AttributeAuthorityDescriptor` | Answers `AttributeQuery` requests when used |

The single sign-on service is the most important endpoint. It is the URL to which the SP sends the user's browser with an `AuthnRequest`.

### 2.3 What the IdP must decide

When an `AuthnRequest` arrives, the IdP answers several questions.

1. Does it trust the requesting SP? It checks the `Issuer` of the request against known metadata.
2. Should it force a new authentication? The `ForceAuthn` attribute of `AuthnRequest` asks for fresh authentication even if a session exists.
3. Should it avoid showing a login page? The `IsPassive` attribute asks the IdP to authenticate silently or fail.
4. Which NameID format should it use? The `NameIDPolicy` element in the request states a preference and whether a new identifier may be created.
5. Which authentication context is required? The `RequestedAuthnContext` element lists acceptable context classes and a comparison rule.
6. Which attributes may be released? This comes from local policy, not from the request.

The IdP then builds a `Response` with a `Status` and zero or more assertions. A successful response has the status code `urn:oasis:names:tc:SAML:2.0:status:Success`. Failures use other codes such as `Requester` or `Responder`.

## 3. The service provider

The service provider (SP) is the application that relies on the IdP. In SAML terms the SP is a relying party that consumes assertions.

### 3.1 Responsibilities

The SP performs these functions.

- It protects application resources and detects when a user has no local session.
- It generates an `AuthnRequest` with a unique `ID` and stores that ID until the response arrives.
- It signs the request when the deployment requires signed requests. With the HTTP Redirect binding, the signature is part of the query string.
- It exposes the assertion consumer service (ACS) that receives responses. See [[08-Assertion-Consumer-Service]].
- It validates every response and assertion before trusting any content. See [[37-SAML-Assertion-Validation-Steps]].
- It maps the NameID to a local account and creates an application session.
- It stores the session index from the `AuthnStatement` so that single logout can work.
- It publishes metadata with its ACS URLs, its entity identifier, and its keys.

### 3.2 Endpoints

| Endpoint | Metadata element | Purpose |
|---|---|---|
| Assertion consumer service | `SPSSODescriptor` / `AssertionConsumerService` | Receives `Response` messages, usually by HTTP POST |
| Single logout service | `SPSSODescriptor` / `SingleLogoutService` | Sends and receives logout messages |
| Artifact resolution service | `SPSSODescriptor` / `ArtifactResolutionService` | Resolves artifacts when the SP is the source |

An SP may list several assertion consumer services. Each has an `index` and a `Binding`. The `AuthnRequest` can name one using `AssertionConsumerServiceIndex` or `AssertionConsumerServiceURL`. The SP must reject a response delivered to a URL that is not one of its declared endpoints.

### 3.3 Attribute consumption

An SP can declare which attributes it wants in metadata. It uses an `AttributeConsumingService` element with `RequestedAttribute` children. This is a hint to the IdP. It does not force the IdP to release anything. The IdP's release policy is final.

The SP still has to validate whatever attributes arrive. Attribute values are input from another system. They must be treated carefully, especially when they are used for authorization decisions. See [[18-Attribute-Statements]].

## 4. How the roles exchange messages

The two roles communicate through a user agent. The user agent carries the XML but is not a trusted participant.

```mermaid
flowchart TD
  A["SP receives request for protected resource"] --> B["SP builds AuthnRequest"]
  B --> C["Browser forwards request to IdP"]
  C --> D["IdP authenticates principal"]
  D --> E["IdP builds signed assertion"]
  E --> F["Browser forwards Response to SP ACS"]
  F --> G["SP validates and creates session"]
```

The diagram shows the separation clearly. Authentication happens only in step four. The SP never sees the user's password. The IdP never sees the application's session cookie. Each role keeps its own secrets.

## 5. Metadata as the description of a role

Both roles describe themselves in metadata. Metadata is XML that states an entity identifier, the role descriptors, the endpoints, and the keys. An SP loads the IdP's metadata before it can trust any message. An IdP loads the SP's metadata before it can send a user there.

A simplified SP metadata fragment looks like this. All values are synthetic.

```xml
<md:EntityDescriptor xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
                     entityID="https://app.example.test/metadata">
  <md:SPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol"
                      AuthnRequestsSigned="true"
                      WantAssertionsSigned="true">
    <md:KeyDescriptor use="signing">
      <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:X509Data>
          <ds:X509Certificate>SYNTHETIC_CERTIFICATE_BLOB</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </md:KeyDescriptor>
    <md:SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
                            Location="https://app.example.test/saml/slo"/>
    <md:NameIDFormat>urn:oasis:names:tc:SAML:2.0:nameid-format:persistent</md:NameIDFormat>
    <md:AssertionConsumerService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
                                 Location="https://app.example.test/saml/acs"
                                 index="0" isDefault="true"/>
  </md:SPSSODescriptor>
</md:EntityDescriptor>
```

The fragment is illustrative and `NOT_TESTED`. Important fields are explained below.

- `entityID` is the permanent name of the system. It is usually a URL, but the URL does not have to be fetchable.
- `AuthnRequestsSigned="true"` promises that this SP signs its authentication requests.
- `WantAssertionsSigned="true"` asks the IdP to sign assertions.
- `KeyDescriptor use="signing"` publishes the public key that verifies the SP's signature.
- `AssertionConsumerService` gives the exact URL where responses must arrive.

The full metadata structure is in [[05-Metadata]]. Key handling is in [[11-Signing-and-Encryption-Certificates]].

## 6. Comparison of the two roles

| Property | Identity provider | Service provider |
|---|---|---|
| Main product | Authenticates users | Hosts the application |
| Produces | Assertions and responses | Authentication requests |
| Consumes | Authentication requests | Assertions and responses |
| Owns | User accounts and credentials | Application sessions and resources |
| Signs | Assertions or responses | Requests, when configured |
| Verifies | Request signatures | Assertion or response signatures |
| Key published | Signing key and encryption key | Signing key and decryption key |
| Main endpoint | Single sign-on service | Assertion consumer service |
| Session record | Session index for its IdP session | Session index from the assertion |

Both roles may also act as the other in a different exchange. A system can be an IdP for one application and an SP toward another IdP. This happens in proxy and chaining scenarios. SAML has a `ProxyRestriction` condition to limit this. See [[15-Conditions-and-Audience]].

## 7. Trust obligations in detail

The SP has the heavier validation burden. It must check all of the following before accepting an assertion.

1. The response or assertion carries a valid signature made by the expected IdP key.
2. The `Issuer` matches the entity identifier in the trusted metadata.
3. The `Audience` in the audience restriction includes this SP's entity identifier.
4. The `Destination` of the response matches the endpoint that received it.
5. The `NotBefore` and `NotOnOrAfter` values allow the current time, with a small clock skew.
6. The `SubjectConfirmationData` is a bearer confirmation with a valid recipient and time window.
7. The `InResponseTo` matches a request that this SP actually sent, unless unsolicited responses are allowed.
8. The status code is success.
9. The assertion has not been used before when `OneTimeUse` is present.
10. Any conditions the SP does not understand cause rejection.

The IdP has its own obligations.

1. It must authenticate the user before issuing an authentication statement.
2. It must sign with a private key whose public half is published in metadata.
3. It must set audience restrictions to the intended SP.
4. It must keep assertion lifetimes short.
5. It must release only attributes allowed by policy.
6. It must protect its signing key from export and misuse.

The security notes from [[27-XML-Signature-Wrapping]] to [[36-Weak-Algorithms]] explain the attacks that exploit failures in these obligations.

## 8. Practical inspection

A useful first lab task is to read metadata and list the roles it declares. The following Python example uses only the standard library. It reads a metadata file and prints the entity identifier and the descriptor types. It does not validate signatures.

```python
from xml.etree import ElementTree as ET
import sys

MD = "{urn:oasis:names:tc:SAML:2.0:metadata}"
path = sys.argv[1]

tree = ET.parse(path)
root = tree.getroot()
print("Entity ID:", root.get("entityID"))

for child in root:
    tag = child.tag.replace(MD, "")
    if tag.endswith("Descriptor"):
        print("Descriptor:", tag)
        for endpoint in child:
            name = endpoint.tag.replace(MD, "")
            if name in ("SingleSignOnService", "AssertionConsumerService",
                        "SingleLogoutService"):
                print(" ", name, endpoint.get("Binding"), endpoint.get("Location"))
```

Purpose: to make the role descriptors in a metadata document visible.

Prerequisites: Python 3.9 or later. No third-party packages are required.

Installation: none. Save the code as `inspect_roles.py`.

Execution: `python inspect_roles.py idp-metadata.xml`.

Expected output format: one line with the entity identifier, then one line per descriptor, then indented endpoint lines. The exact values depend on the file.

Error handling: `ET.parse` raises `ParseError` on malformed XML. A missing `entityID` prints `None`. Wrap the call in `try` and `except ET.ParseError` for production use.

Security considerations: this snippet does not verify the metadata signature. Never trust values from unsigned metadata in a real deployment. Treat the file as read-only input.

Limitations: nested `EntitiesDescriptor` structures are not handled. Only top-level entities are inspected.

Testing: the snippet is `NOT_TESTED`. Try it with a synthetic metadata file that you create yourself.

## 9. Design guidance

A clean deployment follows a few rules.

- Use a stable entity identifier that never changes. It is the primary key for trust.
- Keep signing keys separate from encryption keys.
- Publish all endpoints in metadata instead of hardcoding URLs in applications.
- Rotate certificates by publishing the new key before switching to it.
- Keep assertion lifetimes short, typically a few minutes.
- Log the response identifier, issuer, and validation result for every login.

These rules reduce operational mistakes and make attacks easier to detect. See [[33-Certificate-Management]] for rotation detail.

## 10. Relationship to other notes

The IdP and SP roles appear throughout this module. [[03-Assertion-Basics]] explains what flows between them. [[04-Federation-and-Trust]] explains how they agree to trust each other. [[08-Assertion-Consumer-Service]] and [[09-Single-Logout-Service]] show the services each role runs. The SSO module `SSO/` compares this model with OpenID Connect and Kerberos.

## 11. The IdP decision sequence in detail

When an `AuthnRequest` reaches the single sign-on endpoint, the IdP walks through a predictable sequence. Understanding it helps when a login fails in an unexpected way.

1. Parse and decode the request according to the binding. With HTTP Redirect this means rebuilding the signed query string and verifying the binding signature before decoding the XML.
2. Identify the requesting SP from the `Issuer` element. Look up that entity identifier in metadata. If it is unknown, stop.
3. If the SP descriptor says `AuthnRequestsSigned="true"`, require a valid request signature from that SP's key.
4. Read `ForceAuthn` and `IsPassive`. These decide whether an existing IdP session may be reused.
5. Look at `NameIDPolicy` to learn which identifier format the SP prefers and whether a new identifier may be created.
6. Look at `RequestedAuthnContext` to learn which authentication strength the SP requires.
7. Check the IdP session. If none exists, or if `ForceAuthn` is true, authenticate the user.
8. Apply the attribute release policy for this SP.
9. Build the assertion with issuer, subject, conditions, and statements.
10. Sign the assertion or response with the private signing key.
11. Return the response to the ACS URL declared in the SP's metadata.

A failure at any step produces a status code in a response rather than a login. The `StatusCode` value tells the SP broadly whether the problem was caused by the requester or the responder.

## 12. SP deployment patterns

Service providers appear in several shapes. The role is the same, but the packaging differs.

| Pattern | Description | Consequence |
|---|---|---|
| Application with built-in SAML | The application implements the ACS itself | Fewer components, more code in the app |
| Reverse proxy or gateway | A proxy handles SAML and passes identity to the app | App sees trusted headers, proxy is critical |
| Identity-aware proxy at the edge | A cloud or edge service performs SSO | Simpler apps, new dependency on the edge |
| Library inside a framework | A SAML library is added to the web framework | Flexible, but library configuration is critical |

Each pattern changes where validation happens. In a gateway pattern, the application trusts headers from the gateway. That trust must be protected by network controls, because an attacker who can reach the application directly may forge the headers. The gateway must also validate the assertion fully before setting them.

## 13. Troubleshooting role mismatches

Many SAML failures come from a mismatch between what one side expects and what the other side sends. The following table lists common examples.

| Symptom | Likely cause | Check |
|---|---|---|
| IdP refuses the request | SP not in IdP metadata | Compare the request issuer with entity identifiers |
| Signature check fails at IdP | Wrong key or signed with wrong key | Compare KeyDescriptor use values |
| Response goes to the wrong URL | SP changed ACS without updating metadata | Read AssertionConsumerService in metadata |
| Assertion rejected for audience | IdP uses the wrong entity identifier | Compare Audience with SP entityID |
| SP expects signed assertions | IdP signs only the response | Check WantAssertionsSigned in SP metadata |
| Logout fails | Missing SingleLogoutService endpoint | List logout endpoints in both metadata files |

Notice that most checks involve metadata. This is why metadata is treated as a trust anchor and not as ordinary configuration data.

## 14. Field reference for role descriptors

The table below collects the attributes that describe the two roles. Keep it as a quick reference when reading metadata.

| Element | Attribute | Typical value |
|---|---|---|
| `IDPSSODescriptor` | `protocolSupportEnumeration` | `urn:oasis:names:tc:SAML:2.0:protocol` |
| `IDPSSODescriptor` | `WantAuthnRequestsSigned` | `true` or `false` |
| `SPSSODescriptor` | `protocolSupportEnumeration` | `urn:oasis:names:tc:SAML:2.0:protocol` |
| `SPSSODescriptor` | `AuthnRequestsSigned` | `true` or `false` |
| `SPSSODescriptor` | `WantAssertionsSigned` | `true` or `false` |
| `AssertionConsumerService` | `Binding` | HTTP-POST or HTTP-Artifact |
| `AssertionConsumerService` | `Location` | The exact ACS URL |
| `AssertionConsumerService` | `index` | A small non-negative integer |
| `SingleSignOnService` | `Binding` | HTTP-Redirect or HTTP-POST |
| `KeyDescriptor` | `use` | `signing` or `encryption` |

The `index` values matter when an `AuthnRequest` refers to a specific endpoint by index. Two endpoints with the same index are a configuration error.

## 15. Obligations that are easy to forget

A few obligations do not appear in message diagrams but matter in operation.

- The IdP must not issue an authentication statement until authentication actually happened. Generating assertions from an unauthenticated session defeats the whole design.
- The SP must keep the pending-request store available to all servers. A login that succeeds on one server and fails on another is almost always a shared-state problem.
- Both sides must protect their private keys. A leaked signing key lets an attacker issue assertions that pass every signature check.
- Both sides must treat metadata as sensitive even though it is public. Modification is the risk, not disclosure.
- Both sides must monitor validation failures. A sudden change in failure rate often indicates a key or metadata change before anyone reports a problem.

These obligations are operational, not protocol fields. They are where many real deployments fail.

## 16. A short comparison with other role models

SAML roles resemble those in other identity systems, but the names differ. The following table maps the ideas.

| SAML term | Similar idea elsewhere | Important difference |
|---|---|---|
| Identity provider | OpenID Connect provider | SAML IdP publishes XML metadata rather than a JSON discovery document |
| Service provider | OpenID Connect relying party | SAML SP consumes signed XML assertions rather than JSON ID tokens |
| Assertion consumer service | Redirect URI | The ACS receives a form post with a signed XML message |
| Entity identifier | Client identifier or issuer URL | It is an opaque name and need not be a fetchable URL |
| Session index | Session identifier | It is carried in the assertion so logout can correlate sessions |

Do not assume that a feature exists in both systems under the same name. For example, OpenID Connect relies on a nonce to bind an ID token to a request. SAML uses `InResponseTo` for a similar purpose, but the two fields are defined by different specifications and are not interchangeable.

## 17. Why role clarity matters for security

Security reviews often fail because nobody owns a responsibility. SAML makes ownership explicit.

If an attacker submits a forged assertion, the SP owns the validation failure. If an attacker authenticates weakly and the IdP claims a strong method, the IdP owns the policy failure. If metadata is modified, the party responsible for that metadata owns the trust failure. Clear role boundaries turn a vague incident into actionable findings.

A useful review question is: "Which role had the last chance to prevent this?" For a forged assertion, the SP had the last chance. For an over-released attribute, the IdP had the last chance. For a stale key, both sides share responsibility through their metadata processes. Write these answers down in the federation agreement so that incident response is not improvised.

## 18. Questions to ask during a design review

A design review should produce concrete answers, not general impressions. The following questions help reviewers find gaps in the IdP and SP arrangement.

Start with the identity provider. What authentication methods does it actually enforce, and do the authentication context classes it issues match those methods? A mismatch here is a silent assurance failure. How does it decide which attributes to release to a given SP, and where is that policy stored? Who is allowed to change it? How does it generate session indices, and are they unique across restarts?

Move to the service provider. Where are pending request identifiers stored, and is that store shared across all servers? What happens to a login when the store is unavailable? Does the ACS verify a signature before it reads any attribute value? Does it record the session index, and can single logout find the session later?

Ask both sides about metadata. Where does each copy come from, and how is modification detected? What is the cache duration, and who receives an alert before `validUntil`? How are keys rotated, and what is the overlap period?

Finally, ask about failure behaviour. When validation fails, does the system fail closed? Are details logged internally but hidden from the browser? Can an attacker distinguish a bad signature from a bad audience by reading the error page? Good designs give away as little as possible.

## 19. Why the roles stay separate in product designs

Vendors sometimes bundle IdP and SP functions in one product. That does not remove the logical separation. A product that acts as both must still decide, for each message, which role it is playing.

Consider a product that authenticates employees and also provides access to a partner application. When it authenticates its own employees, it acts as an IdP. When it consumes an assertion from another organization's IdP for a partner user, it acts as an SP. The two paths must not share validation logic, because the trust decisions are different.

A single shared "parse SAML" routine is a common source of bugs. The IdP path needs to build and sign assertions. The SP path needs to validate them. These are opposite operations with opposite assumptions. Keep them separate in code, even when they live in the same product.

The same reasoning applies to keys. A key used to sign assertions for downstream applications should not be reused as a key to verify assertions from upstream providers. If both are the same key, confusion about direction becomes a security weakness.

## 20. Summary of obligations

The identity provider owns authentication, attribute policy, assertion construction, signing, and session tracking. The service provider owns request generation, request state, response validation, identifier mapping, and local sessions. Both own metadata publication and key protection.

Every message crosses from one owner to the other through an untrusted browser. The signature and the context checks are what make that crossing safe. If you remember one thing from this note, remember this: the role that creates an assertion is not the role that decides whether it can be used. The receiving role always decides.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `IDPSSODescriptor` | Metadata role for an identity provider |
| `SPSSODescriptor` | Metadata role for a service provider |
| `SingleSignOnService` | IdP endpoint receiving AuthnRequest |
| `AssertionConsumerService` | SP endpoint receiving Response |
| `AuthnRequestsSigned` | SP promise to sign requests |
| `WantAssertionsSigned` | SP requirement for signed assertions |
| `entityID` | Stable name of the entity |
| `KeyDescriptor use` | Purpose of a published key |
| `SessionIndex` | Identifier recorded for logout |
| `AttributeConsumingService` | SP hint about desired attributes |

| Common mistake | Correct approach |
|---|---|
| Hardcoding endpoints in application code | Read them from metadata |
| Reusing one key for signing and encryption | Publish separate keys |
| Changing entityID between deployments | Treat it as permanent |
| Ignoring validation failures | Monitor and alert |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does the IdP own?

   Answer: User accounts, authentication methods, release policy, and signing keys.

2. What does the SP own?

   Answer: Application resources, local sessions, and the ACS endpoint.

3. What does the ACS do?

   Answer: It receives responses, validates them, and creates local sessions.

4. What does ForceAuthn ask for?

   Answer: Fresh authentication even if an IdP session exists.

5. What does IsPassive ask for?

   Answer: Authentication without showing a user interface.

6. What does WantAssertionsSigned mean?

   Answer: The SP requires the IdP to sign assertions.

7. Can a product play both roles?

   Answer: Yes, but the two logical paths must stay separate.

8. Why is metadata a contract?

   Answer: Each party promises to accept messages at listed endpoints using listed keys.

9. What breaks when the pending-request store is not shared?

   Answer: Logins succeed on one server and fail on another.

10. Who owns a forged assertion failure?

   Answer: The SP, because it had the last chance to reject it.

11. Why keep role logic separate in code?

   Answer: Signing and verifying are opposite operations with opposite assumptions.

12. What should a design review ask about keys?

   Answer: Which key is used for which purpose and how rotation is performed.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Conformance Requirements](https://docs.oasis-open.org/security/saml/v2.0/saml-conformance-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
