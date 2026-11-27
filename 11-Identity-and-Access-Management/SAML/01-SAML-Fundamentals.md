---
title: SAML Fundamentals
module: Identity and Access Management
category: SAML
difficulty: Beginner
tags:
  - saml
  - federation
  - single-sign-on
  - standards
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Glossary
---

# SAML Fundamentals

> [!info]+ Key idea
>
> Security Assertion Markup Language (SAML) is an open standard that lets one system tell another system who a user is. The system that knows the user sends a signed XML statement, and the system that hosts the application trusts that statement instead of asking for a password again.

SAML solves a simple but important problem. A user wants to sign in once and then use several web applications. Without SAML, each application needs its own account and its own password for that user. With SAML, one trusted identity provider holds the account, and the applications accept proof of that account from the identity provider.

This note introduces the vocabulary, the history, and the mental model that the rest of the SAML notes use. It does not repeat the deep protocol mechanics. Those live in [[07-SAML-Architecture]], [[12-XML-Assertion-Structure]], and [[25-Web-Browser-SSO-Profile]].

> [!note]+ What SAML is not
>
> SAML is not a password manager. SAML is not a directory. SAML does not encrypt a whole web session. SAML is a way to carry authentication and attribute information between two trusted parties using XML messages.

## 1. Definition and purpose

SAML is an XML-based open standard for exchanging authentication and authorization data between parties. The standard is maintained by the Organization for the Advancement of Structured Information Standards (OASIS). The current version is SAML 2.0, published as an OASIS Standard in March 2005.

The word "assertion" is central. An assertion is a statement that one party makes about a subject. For example, an identity provider can assert that "the user with identifier alice.demo@example.test authenticated at 09:15 using a password and a hardware token." The receiving application can check the statement and act on it.

SAML has three main goals.

1. Let a user sign in once and access multiple applications. This is web browser single sign-on (SSO).
2. Let organizations share identity information across trust boundaries. This is federation.
3. Let applications receive attributes about a user without querying a directory directly.

SAML is used heavily in enterprises, universities, government systems, and cloud applications. Many cloud software providers support SAML as a way to let employees use their corporate account to sign in.

## 2. A short history

Understanding the history explains why SAML looks the way it does.

| Version | Year | Main idea | Status |
|---|---|---|---|
| SAML 1.0 | 2002 | First OASIS standard. Basic assertion and browser profile. | Historical |
| SAML 1.1 | 2003 | Clarifications, a few new statement types, wider adoption. | Historical |
| SAML 2.0 | 2005 | Major redesign. New assertion schema, new protocol, bindings, profiles, metadata. | Current |

SAML 2.0 is not compatible with SAML 1.1 at the XML level. The namespaces are different. A SAML 2.0 assertion uses the namespace `urn:oasis:names:tc:SAML:2.0:assertion`. A SAML 1.1 assertion uses `urn:oasis:names:tc:SAML:1.0:assertion`. Systems that support both must handle two separate message formats.

SAML 2.0 was built to converge with other web standards of the time. It borrowed ideas from WS-Security and from the HTTP bindings work of the late 1990s. It also defined a clean separation between the data being sent and the way it is transported. That separation is one of the reasons SAML remained useful for two decades.

OASIS has published errata for SAML 2.0 over the years. The errata correct editorial and technical errors. They do not change the core design. When implementing SAML, always read the specification together with the approved errata.

## 3. The three roles

Every SAML exchange involves three logical roles. It helps to learn these names first.

### 3.1 Principal

The principal is the subject about which statements are made. In most cases the principal is a human user. The principal uses a user agent, usually a web browser, to reach an application.

In SAML the principal is not identified by a username alone. It is identified by a name identifier (NameID). The NameID is an opaque or structured string that both parties agree to treat as the same person. More detail is in [[14-NameID]].

### 3.2 Identity provider

The identity provider (IdP) is the system that authenticates the principal and issues assertions. It owns the user account and the authentication method. Examples include a corporate identity service, a university login service, or a cloud identity platform.

The IdP has several jobs.

- It authenticates the user, often with a password, a certificate, or a multi-factor method.
- It decides which attributes may be released to which application.
- It builds assertions and signs them with its private key.
- It publishes metadata that describes its endpoints and signing certificate.
- It maintains sessions so the user does not retype credentials for every application.

### 3.3 Service provider

The service provider (SP) is the application that wants to trust the assertion. It does not authenticate the user itself. Instead it consumes an assertion from the IdP and creates a local session.

The SP has several jobs.

- It sends an authentication request to the IdP when a user needs to sign in.
- It exposes an assertion consumer service (ACS) endpoint that receives assertions.
- It validates every assertion before trusting it.
- It maps the NameID to a local account and sets local session cookies.
- It publishes metadata that describes its endpoints and its desired attributes.

The IdP and the SP are often called " relying parties" in other protocols. In SAML the term "service provider" is the official term. See [[02-Identity-and-Service-Provider]] for a deeper comparison.

## 4. The building blocks

SAML 2.0 is not one monolithic protocol. It is a small set of building blocks that combine in different ways. The four blocks are assertions, protocol, bindings, and profiles. Metadata is a supporting block.

The following diagram shows how the blocks stack.

```mermaid
flowchart TD
  A["Profile defines the message choreography"] --> B["Protocol defines the XML messages"]
  B --> C["Binding defines how messages travel"]
  C --> D["Assertion carries the actual statements"]
  D --> E["Metadata publishes endpoints and keys"]
```

The diagram reads from the outside in. A profile such as Web Browser SSO says which messages are sent and in what order. The protocol defines what an `AuthnRequest` or a `Response` looks like. A binding such as HTTP POST defines how that XML message is placed into an HTTP request. The assertion is the payload that carries identity facts. Metadata tells each party where to send messages and which keys to trust.

### 4.1 Assertions

An assertion is a package of statements. SAML 2.0 defines three statement types.

1. An authentication statement records that a subject was authenticated and how.
2. An attribute statement carries named values about the subject, such as a department or an email address.
3. An authorization decision statement records whether a subject may perform an action on a resource.

An assertion may contain zero or more statements of any type. Most web SSO assertions contain one authentication statement and one attribute statement. The full structure is in [[12-XML-Assertion-Structure]].

### 4.2 Protocol

The SAML protocol defines request and response messages. Common messages include `AuthnRequest`, `Response`, `LogoutRequest`, `LogoutResponse`, `ArtifactResolve`, and `AttributeQuery`.

Every request carries an `ID`, a `Version`, and an `IssueInstant`. Every response carries those attributes plus an `InResponseTo` value that links it to a request. A `Status` element inside the response says whether the request succeeded.

The protocol is deliberately small. It does not define how a user types a password. It only defines what the systems say to each other.

### 4.3 Bindings

A binding maps SAML messages onto a transport protocol. SAML 2.0 defines several bindings.

- HTTP Redirect binding sends a message in the URL query string after compression and base64 encoding.
- HTTP POST binding sends a base64-encoded message in a hidden HTML form field.
- HTTP Artifact binding sends a small reference called an artifact through the browser, then resolves it directly between systems.
- SOAP binding carries SAML messages inside a SOAP envelope, usually for back-channel communication.

Bindings are covered in [[21-HTTP-Redirect-Binding]] through [[24-SOAP-Binding]].

### 4.4 Profiles

A profile combines assertions, protocol messages, and bindings into a complete use case. The most widely used profiles are the Web Browser SSO profile and the Single Logout profile. Details are in [[25-Web-Browser-SSO-Profile]] and [[26-Single-Logout-Profile]].

### 4.5 Metadata

Metadata is XML that describes a SAML system. It contains the entity identifier, the endpoints, the supported bindings, the NameID formats, and the public keys used for signing and encryption. Metadata is the trust anchor in most deployments. See [[05-Metadata]].

## 5. A first look at an assertion

The following XML shows a simplified SAML response with one assertion. All identifiers and identities are synthetic.

```xml
<samlp:Response xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
                xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="_resp-7c1f9a" Version="2.0"
                IssueInstant="2026-11-27T09:15:00Z"
                InResponseTo="_authn-3a91b0"
                Destination="https://app.example.test/saml/acs">
  <saml:Issuer>https://idp.example.test/metadata</saml:Issuer>
  <samlp:Status>
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
  </samlp:Status>
  <saml:Assertion ID="_assert-52d0aa" Version="2.0"
                  IssueInstant="2026-11-27T09:15:00Z">
    <saml:Issuer>https://idp.example.test/metadata</saml:Issuer>
    <saml:Subject>
      <saml:NameID Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent">
        demo-alice-0142
      </saml:NameID>
      <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <saml:SubjectConfirmationData NotOnOrAfter="2026-11-27T09:20:00Z"
                                      Recipient="https://app.example.test/saml/acs"
                                      InResponseTo="_authn-3a91b0"/>
      </saml:SubjectConfirmation>
    </saml:Subject>
    <saml:Conditions NotBefore="2026-11-27T09:14:30Z"
                     NotOnOrAfter="2026-11-27T09:20:00Z">
      <saml:AudienceRestriction>
        <saml:Audience>https://app.example.test/metadata</saml:Audience>
      </saml:AudienceRestriction>
    </saml:Conditions>
    <saml:AuthnStatement AuthnInstant="2026-11-27T09:14:55Z"
                         SessionIndex="sess-9981">
      <saml:AuthnContext>
        <saml:AuthnContextClassRef>
          urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
        </saml:AuthnContextClassRef>
      </saml:AuthnContext>
    </saml:AuthnStatement>
    <saml:AttributeStatement>
      <saml:Attribute Name="department">
        <saml:AttributeValue>Laboratory</saml:AttributeValue>
      </saml:Attribute>
    </saml:AttributeStatement>
  </saml:Assertion>
</samlp:Response>
```

This example is illustrative and has no XML signature. A real assertion must be signed. The example is `NOT_TESTED`; it is shown to teach the shape of the XML, not as executable code. Read it from top to bottom.

- The `Response` says which request it answers (`InResponseTo`) and where it was meant to go (`Destination`).
- The `Status` says the operation succeeded.
- The `Assertion` identifies its issuer and its subject.
- The `SubjectConfirmationData` limits when and where the assertion may be used.
- The `Conditions` restrict the audience and the time window.
- The `AuthnStatement` says how the user authenticated.
- The `AttributeStatement` carries one attribute.

An SP must check every one of these fields. The validation checklist is in [[37-SAML-Assertion-Validation-Steps]].

## 6. How the basic flow works

The most common flow is SP-initiated web browser SSO. The user asks for a protected page, the SP asks the IdP to authenticate the user, and the IdP sends an assertion back through the browser.

```mermaid
sequenceDiagram
    participant U as User browser
    participant SP as Service provider
    participant IdP as Identity provider
    U->>SP: Request protected page
    SP->>IdP: AuthnRequest via browser redirect
    IdP->>U: Show login page
    U->>IdP: Submit credentials
    IdP->>SP: Response with signed assertion via browser POST
    SP->>U: Set session cookie and show page
```

The diagram shows five steps. The browser carries the messages, but it does not understand them. It only forwards XML blobs. The trust relationship is between the SP and the IdP, not between the browser and either party. This is a key idea: the browser is an untrusted courier.

The full profile adds details such as `RelayState`, request signing, and logout. Those details are in [[25-Web-Browser-SSO-Profile]].

## 7. Trust in SAML

SAML does not use a global public key infrastructure to decide which IdP is trustworthy. Instead, trust is configured locally. The SP loads the IdP's metadata and pins the signing certificate from that metadata. If a message is signed by that certificate, the SP treats the IdP as the issuer.

This model is sometimes called "circle of trust." A circle of trust is a set of systems that agree to exchange assertions under a common set of rules. The rules include which attributes are released, how long assertions live, and how keys are rotated. See [[04-Federation-and-Trust]].

> [!warning]+ Trust is local
>
> Never accept a signing certificate that arrives inside the same untrusted message as the assertion. An attacker can supply their own certificate and sign their own assertion. The certificate must come from previously trusted metadata or from a validated PKIX chain that the deployment explicitly accepts.

## 8. Advantages and limitations

SAML has real strengths.

- It keeps passwords at the IdP and away from applications.
- It works with ordinary browsers and does not require new client software.
- It is an open standard with many independent implementations.
- It carries rich attribute information in a structured way.
- Metadata and certificates give a clear way to describe trust.

SAML also has limitations.

- XML is verbose and harder to read than JSON-based formats.
- XML signatures and canonicalization are subtle and easy to implement incorrectly.
- The browser-facing bindings have size limits and unusual signing rules.
- Single logout is hard to make reliable across many applications.
- SAML was designed for browser flows, so native mobile and API scenarios often use OAuth 2.0 and OpenID Connect instead. See `OAuth2/` and `OpenID-Connect/` in this domain for those protocols.

None of these limitations make SAML obsolete. They explain when to choose it. For enterprise web applications with an existing identity provider, SAML remains a strong choice.

## 9. Common misconceptions

A few misunderstandings appear again and again.

1. "SAML is the same as OAuth 2.0." It is not. OAuth 2.0 is an authorization framework for API access. SAML is an authentication and attribute exchange protocol for web SSO. See `OAuth2/01-OAuth-2.0-Fundamentals.md`.
2. "A signed assertion is safe to use without checking the audience." It is not. A signature proves who wrote the message. It does not prove the message was meant for your application. Audience checking is required.
3. "The browser is trusted because it came from the user." It is not. The browser can be replaced by a script. Every check must happen at the SP.
4. "Base64 encoding protects the assertion." It does not. Base64 is an encoding, not encryption. Anyone can decode it.
5. "Any certificate in the message can be used to verify the signature." It cannot. The verification key must be trusted in advance.

## 10. Where SAML fits in this module

This note is the entry point. The rest of the SAML category is organized as follows.

- [[02-Identity-and-Service-Provider]], [[03-Assertion-Basics]], [[04-Federation-and-Trust]], [[05-Metadata]], and [[06-Binding-Protocol-Profile]] build the fundamentals.
- [[07-SAML-Architecture]] through [[11-Signing-and-Encryption-Certificates]] describe the architecture and the services each party runs.
- [[12-XML-Assertion-Structure]] through [[20-XML-Encryption]] dissect the assertion and its cryptography.
- [[21-HTTP-Redirect-Binding]] through [[26-Single-Logout-Profile]] explain bindings and profiles.
- The Security and Implementation notes cover attacks, validation steps, and labs.

## 11. The SAML 2.0 standard family

SAML 2.0 is not a single document. OASIS published a set of specifications that together define the standard. Knowing the set helps you find the right source when a detail is in question.

| Document | Short name | What it defines |
|---|---|---|
| saml-core-2.0-os | Core | Assertions, statements, protocols, status codes |
| saml-profiles-2.0-os | Profiles | Complete use cases such as Web Browser SSO |
| saml-bindings-2.0-os | Bindings | How messages map onto HTTP and SOAP |
| saml-metadata-2.0-os | Metadata | Entity descriptions, endpoints, keys |
| saml-authn-context-2.0-os | Authentication Context | Authentication method classes |
| saml-conformance-2.0-os | Conformance | Requirements for compliant implementations |
| saml-sec-consider-2.0-os | Security Considerations | Threats and protective measures |
| saml-glossary-2.0-os | Glossary | Defined terms |

The specifications were published on 17 March 2005. The XML schemas were published on 12 September 2005. OASIS later published approved errata, with a consolidated version dated 1 May 2012. A careful implementation reads the specification together with the errata, because the errata correct errors that can affect interoperability.

The schema files are also normative. The assertion schema and the protocol schema are short enough to read in an afternoon. They settle questions about element order, attribute types, and which elements may repeat. When a document and a memory disagree, the schema wins.

## 12. A worked scenario with synthetic identities

A concrete scenario helps join the concepts. Imagine a synthetic organization called Example Laboratory. It runs an identity provider at `https://idp.example.test/idp`. A partner runs a reporting application at `https://app.example.test`, which is a service provider.

A synthetic user named Alice has the persistent identifier `demo-alice-0142` at the IdP. The following steps describe one login.

1. Alice opens the reporting application and requests a report. The application has no session cookie for her, so it must learn her identity.
2. The service provider creates an `AuthnRequest` with a fresh identifier. It stores that identifier in a shared cache so every application server can see it. It also stores the original page Alice requested as opaque state.
3. The service provider compresses the request, encodes it, and redirects Alice's browser to the IdP. The browser carries the message but cannot change it without breaking the signature.
4. The IdP has no active session for Alice, so it shows a login page. Alice authenticates with a password and a hardware token. The IdP records the authentication time and the method.
5. The IdP builds an assertion. The issuer is the IdP entity identifier. The subject is Alice's persistent identifier. The conditions name the reporting application as the audience and set a five-minute window. The authentication statement records the method. An attribute statement carries her department.
6. The IdP signs the assertion with its private signing key and wraps it in a response. It returns an HTML form to the browser.
7. The browser posts the form to the service provider's assertion consumer service.
8. The service provider decodes the response, verifies the signature with the IdP's public key from metadata, checks every condition, and looks up the stored request identifier.
9. Only then does the service provider create a local session and show Alice the report.

Notice where trust enters. Step eight is the only point where the service provider decides to believe anything. Every earlier step is preparation. If any check in step eight fails, no session is created.

## 13. Glossary of common terms

The following terms appear throughout the SAML notes. Learning them once avoids repeated confusion.

| Term | Short meaning |
|---|---|
| Assertion | A signed set of statements about a subject |
| Subject | The entity the statements are about |
| Principal | A person or system that acts, often the subject |
| User agent | The browser that carries messages |
| Identity provider | The system that authenticates and issues assertions |
| Service provider | The application that consumes assertions |
| Entity identifier | The permanent name of a system in metadata |
| Binding | A mapping from a SAML message to a transport |
| Profile | A complete sequence of messages for a use case |
| Metadata | XML describing endpoints, roles, and keys |
| NameID | The string identifier of a subject |
| Audience | The system intended to consume an assertion |
| RelayState | Opaque application state returned by the IdP |
| Assertion consumer service | The SP endpoint that receives responses |
| Single logout | Coordinated termination of related sessions |

Some of these words have different meanings in other protocols. For example, OpenID Connect uses "relying party" where SAML says "service provider." When reading a comparison, map the roles before comparing the messages.

## 14. SAML in the wider identity ecosystem

SAML is one of several tools used for identity. The others solve related but different problems.

| Mechanism | Primary question it answers | Typical setting |
|---|---|---|
| SAML | Who is this browser user, and what facts about them can I trust? | Enterprise and federation web SSO |
| OpenID Connect | Who is this user, in a form built on OAuth 2.0? | Consumer and API-oriented login |
| OAuth 2.0 | What may this client do on behalf of a user? | API authorization |
| Kerberos | How can a user prove identity to network services without resending a password? | Internal Windows and enterprise networks |
| LDAP | How do I read and update directory entries? | Directory access |

SAML and OpenID Connect overlap most. Both provide web single sign-on. SAML carries XML assertions and relies heavily on metadata. OpenID Connect carries JSON tokens and uses discovery documents. Many organizations run both because different applications support different standards.

SAML does not replace a directory. The IdP usually reads user records from a directory or a database. SAML only describes how the IdP tells an application what it decided. Likewise, SAML does not replace authorization policy inside an application. It supplies facts; the application decides what those facts permit.

## 15. Common misconceptions revisited

A final pass over frequent mistakes helps set the right mental model.

1. Believing the browser is part of the trust relationship. It is not. The browser is a courier that can be replaced by a script.
2. Believing that an encrypted assertion is automatically valid. Decryption only reveals content. Signature and context checks still apply.
3. Believing a certificate in the message proves identity. It proves nothing until it matches trusted metadata.
4. Believing SAML manages sessions. It describes messages about sessions. Each system keeps its own session state.
5. Believing a successful status code means a usable assertion. The status can be success while the assertion fails audience or time checks.

Each of these misconceptions appears again in later notes with the specific validation step that prevents the resulting error.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Assertion` | Signed set of statements about a subject |
| `IdP` | System that authenticates and issues assertions |
| `SP` | Application that consumes assertions |
| `Profile` | Complete message sequence for a use case |
| `Binding` | Mapping of a message onto a transport |
| `Metadata` | XML describing endpoints and keys |
| `Entity identifier` | Permanent name of a system |
| `NameID` | Identifier of the subject |
| `Audience` | System intended to consume an assertion |
| `ACS` | SP endpoint that receives responses |
| `RelayState` | Opaque state returned by the IdP |
| `Session index` | Value linking login and logout |

| Common mistake | Correct approach |
|---|---|
| Trusting a certificate from the message | Use only keys from trusted metadata |
| Skipping audience validation | Always check the audience restriction |
| Treating Base64 as encryption | Use XML Encryption for confidentiality |
| Assuming the browser is trusted | Validate everything at the SP |
| Using SAML for API authorization | Use OAuth 2.0 for API access |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What problem does SAML solve?

   Answer: It lets one system tell another who a user is, so applications do not each store passwords.

2. Which roles appear in every exchange?

   Answer: A principal, a user agent, an identity provider, and a service provider.

3. What are the four building blocks?

   Answer: Assertions, protocol, bindings, and profiles, supported by metadata.

4. When was SAML 2.0 published?

   Answer: March 2005, as an OASIS Standard.

5. What does a profile define?

   Answer: Which messages are sent, in what order, and using which bindings.

6. Why is metadata a trust anchor?

   Answer: It supplies the endpoint URLs and the keys used for signature verification.

7. What is the browser's role?

   Answer: An untrusted courier that carries messages between the two systems.

8. What does a signature provide?

   Answer: Integrity and authenticity, but not confidentiality.

9. Name one SAML limitation.

   Answer: XML is verbose and XML Signature is subtle to implement correctly.

10. What is a circle of trust?

   Answer: A set of systems that have configured trust relationships with each other.

11. Is SAML the same as OAuth 2.0?

   Answer: No. SAML handles web SSO and attribute exchange; OAuth 2.0 handles delegated API access.

12. Where should validation happen?

   Answer: At the service provider, before any session is created.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Glossary](https://docs.oasis-open.org/security/saml/v2.0/saml-glossary-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS Approved Errata for SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
