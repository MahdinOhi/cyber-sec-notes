---
title: SAML Architecture
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - architecture
  - components
  - flows
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Core
  - OASIS SAML 2.0 Profiles
---

# SAML Architecture

> [!info]+ Key idea
>
> A SAML deployment is two systems with distinct internal components, connected through an untrusted browser and bound together by metadata. The identity provider issues and signs assertions; the service provider validates them and creates application sessions.

This note gives the architectural view of SAML. It connects the roles from [[02-Identity-and-Service-Provider]] to the services in [[08-Assertion-Consumer-Service]] and [[09-Single-Logout-Service]]. It also shows where state is stored and where trust boundaries sit.

## 1. Architectural overview

At a high level there are four participants.

1. The principal, usually a person.
2. The user agent, usually a browser.
3. The identity provider, which authenticates and issues assertions.
4. The service provider, which hosts the application and consumes assertions.

The user agent is a courier. It carries messages but is not trusted to protect them. All security decisions happen at the IdP or the SP.

```mermaid
flowchart TD
  A["Principal uses browser"] --> B["User agent"]
  B --> C["Service provider application"]
  B --> D["Identity provider"]
  C --> E["ACS endpoint"]
  C --> F["Metadata store"]
  D --> G["Authentication service"]
  D --> H["Assertion issuance service"]
  D --> I["Session store"]
  D --> J["Metadata store"]
  E --> K["Validation and session creation"]
```

The diagram shows the main internal pieces. Both sides keep a metadata store. Both sides keep session information. Only the IdP owns the authentication service and the assertion issuance service. Only the SP owns the assertion consumer service.

## 2. Identity provider components

An IdP is more than a login page. It contains several logical services.

### 2.1 Authentication service

This service verifies the user's credentials. It may check a password hash, validate a certificate, or run a multi-factor flow. It produces an authentication event with a time and a method. The method is recorded as an authentication context class.

The authentication service also maintains an IdP session. The session lets a user visit several SPs without re-entering credentials. SAML itself does not define the IdP session cookie. That is implementation specific.

### 2.2 Attribute release service

This service decides which attributes may be sent to a given SP. Policy is normally based on the SP's entity identifier and the federation agreement. The service produces attribute values with names and formats.

The SP can request attributes in metadata with `AttributeConsumingService`, but the IdP decides what to release. Over-release is a privacy problem. Under-release can break the application.

### 2.3 Assertion issuance service

This service builds the assertion. It inserts the issuer, the subject, the conditions, and the statements. It sets the time window and the audience restriction. It signs the assertion or the response with the IdP's private signing key.

The service must generate unique identifiers. A reused `ID` can cause replay or correlation problems. Most implementations use a random value prefixed with an underscore, which satisfies the XML `ID` type.

### 2.4 Session and logout registry

The IdP records the session index for each authentication event. The `SessionIndex` appears in the `AuthnStatement`. During single logout, the IdP uses it to identify which sessions to terminate and which SPs to notify. See [[09-Single-Logout-Service]].

### 2.5 Metadata and key store

The IdP publishes its own metadata and loads metadata for each SP. It keeps its private signing key and, if assertions are encrypted for SPs, possibly other keys. Private keys should live in a hardware module or a protected key store, not in a source file.

## 3. Service provider components

The SP also contains several services.

### 3.1 Login initiation service

This service detects that a request has no local session. It creates an `AuthnRequest` with a fresh `ID`, stores that ID in a pending-request cache, and redirects the browser to the IdP's single sign-on endpoint.

The pending-request cache is important. When the response arrives, the SP uses it to check `InResponseTo`. Without the cache the SP cannot distinguish a genuine response from a replayed one. See [[31-InResponseTo-Validation]].

### 3.2 Assertion consumer service

The ACS receives the response. It decodes the message from the binding, verifies the signature, checks the issuer, audience, times, recipient, and status, and then creates a local session. This is the most security-sensitive component in the SP. See [[08-Assertion-Consumer-Service]].

### 3.3 Session manager

After validation, the SP maps the NameID to a local account. It may create an account on first login. It sets a session cookie and records the session index from the assertion. The session lifetime should be no longer than the assertion's `SessionNotOnOrAfter` when that attribute is present.

### 3.4 Metadata and key store

The SP loads the IdP's metadata and pins its signing key. It publishes its own metadata with the ACS URL and its public keys. This store is the trust anchor of the whole deployment.

## 4. Message flow in detail

The following sequence shows an SP-initiated login with the common binding choices.

```mermaid
sequenceDiagram
    participant U as Browser
    participant SP as Service provider
    participant IdP as Identity provider
    U->>SP: GET protected resource
    SP->>SP: Create AuthnRequest and store ID
    SP->>U: Redirect with SAMLRequest and RelayState
    U->>IdP: GET single sign-on endpoint
    IdP->>U: Authentication challenge
    U->>IdP: Credentials
    IdP->>IdP: Build and sign assertion
    IdP->>U: HTML form with SAMLResponse
    U->>SP: POST to assertion consumer service
    SP->>SP: Validate response and assertion
    SP->>U: Session cookie and protected page
```

The diagram contains eleven steps. Steps that happen inside one system are shown as messages to that system itself. Those internal steps are where the trust work happens.

A few points deserve emphasis.

- The SP stores the request `ID` before sending the user away. This is state that survives across the browser round trip.
- The IdP authenticates before it issues anything. No assertion is produced without an authentication event.
- The response travels back through the browser. The browser can be controlled by an attacker, so the SP validates everything.
- The local session is created only after validation succeeds.

## 5. Trust boundaries

A trust boundary is a place where data crosses from one security domain to another. SAML has three important boundaries.

| Boundary | Crossing | Protection |
|---|---|---|
| Browser to SP | Request and response messages | TLS, validation at the SP |
| Browser to IdP | Login form and request | TLS, authentication at the IdP |
| IdP to SP logically | Signed assertion | XML Signature, keys from metadata |

The browser boundaries are protected by TLS. The logical IdP-to-SP boundary is protected by the signature, even though the bytes pass through the browser. This is the key architectural idea: cryptography creates a trusted channel over an untrusted courier.

> [!warning]+ TLS does not replace assertion validation
>
> TLS protects a single connection. The assertion may be stored, copied, and replayed later. Only validation at the SP can tell whether the assertion is fresh and intended for that SP.

## 6. Where state lives

SAML is stateless at the protocol level, but real deployments keep state.

| State | Kept by | Purpose |
|---|---|---|
| Pending request identifiers | SP | Match `InResponseTo`, prevent replay |
| IdP authentication session | IdP | Avoid repeated login |
| Session index | Both | Correlate sessions for logout |
| Replay cache of assertion IDs | SP | Enforce `OneTimeUse` |
| Loaded metadata and keys | Both | Trust decisions |
| Local application session | SP | Application access after login |

State must be shared correctly when an SP runs several servers. A request sent to server A and a response delivered to server B will fail unless both share the pending-request store. This is a common cause of intermittent login failures. Use a shared cache or database.

## 7. Deployment topologies

Small deployments run an IdP and an SP in the same organization. Larger ones span federations.

### 7.1 Single organization

One IdP serves many internal applications. The applications are separate SPs. This is the classic enterprise SSO pattern. The SSO module `SSO/` covers the architecture in more detail.

### 7.2 Federation across organizations

Each organization runs its own IdP and some SPs. Metadata is exchanged through a federation operator. Users choose their home IdP through a discovery service. See [[04-Federation-and-Trust]].

### 7.3 Proxy and chaining

An SP may also act as an IdP toward another SP. This creates a chain of assertions. SAML supports this with the `ProxyRestriction` condition and the `Scoping` element in `AuthnRequest`. Chains are harder to reason about and should be avoided unless required.

## 8. Failure thinking at the architecture level

Different failures point to different components.

| Symptom | Likely component |
|---|---|
| User never reaches the IdP | SP login initiation or metadata URL |
| Login form loops | IdP session or cookie settings |
| Response rejected at the SP | ACS validation or key mismatch |
| Works on one server, fails on another | Pending-request state not shared |
| Logout leaves sessions alive | Session index not recorded or SLO endpoints missing |
| Assertion expires during slow login | Time window too short or clock skew |

This table is a debugging aid, not an exhaustive list. The implementation notes and labs provide step-by-step checks.

## 9. Inspecting the architecture from metadata

A quick way to verify the architecture is to list the endpoints on both sides. The following Python snippet prints role descriptors and endpoints from a metadata file. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
import sys

MD = "{urn:oasis:names:tc:SAML:2.0:metadata}"
root = ET.parse(sys.argv[1]).getroot()

for entity in root.iter(f"{MD}EntityDescriptor"):
    print("Entity:", entity.get("entityID"))
    for desc in entity:
        if not desc.tag.endswith("Descriptor"):
            continue
        print(" Role:", desc.tag.replace(MD, ""))
        for endpoint in desc:
            tag = endpoint.tag.replace(MD, "")
            if "Service" in tag:
                print("   ", tag, endpoint.get("Location"))
```

Purpose: to confirm that the endpoints used in a deployment match the metadata.

Prerequisites: Python 3.9 or later and a metadata file.

Installation: none.

Execution: `python arch_endpoints.py metadata.xml`.

Expected output format: an entity line, role lines, and indented endpoint lines.

Error handling: malformed XML raises `ParseError`.

Security considerations: the snippet does not validate a metadata signature.

Limitations: it does not show which keys are assigned to which use.

Testing: `NOT_TESTED`.

## 10. Design guidance

- Keep the SP validation logic in one place so every endpoint uses the same checks.
- Share all SAML state across servers in a cluster.
- Keep private keys out of application source trees.
- Log validation failures with the response identifier and issuer.
- Use short assertion lifetimes and rely on IdP sessions for longer login periods.
- Document which binding is used for each profile step.

## 11. Relationship to other notes

[[08-Assertion-Consumer-Service]] zoom in on the SP endpoint. [[09-Single-Logout-Service]] zooms in on logout. [[10-Metadata-Exchange]] and [[11-Signing-and-Encryption-Certificates]] cover the trust store. [[25-Web-Browser-SSO-Profile]] gives the full message choreography.

## 12. Data flow inside the IdP

The internal flow at the IdP deserves a closer look because it explains several operational symptoms.

A request arrives at the single sign-on endpoint. The endpoint decodes the message according to the binding and hands it to the protocol handler. The handler identifies the SP from the issuer and loads that entity's metadata. If the SP is unknown, the IdP returns a responder status and stops.

Next, the handler reads the request flags. `ForceAuthn` and `IsPassive` decide whether an existing session may be reused. The IdP consults its session store. If a valid session exists and fresh authentication is not required, the IdP skips the authentication service entirely. This is why users often see no login page when moving between applications.

If authentication is required, the authentication service engages. It may present a login form, invoke a multi-factor flow, or accept a certificate from the browser. When authentication succeeds, it records the time and the method. The method becomes the authentication context class in the assertion.

The attribute release service then runs. It looks up the SP entity identifier in its policy store and collects the permitted values. A well-designed service returns only what is needed. It also records what it released for audit purposes.

The assertion issuance service assembles the XML. It generates a unique identifier, writes the issuer, subject, conditions, and statements, and signs the result. It wraps the assertion in a response with a status and the original request identifier. Finally, the binding layer encodes the response for delivery through the browser.

Each stage can fail independently. A session store outage forces repeated logins. A policy error releases too few or too many attributes. A signing key problem produces signature errors at the SP. Knowing the stages turns an opaque failure into a specific investigation.

## 13. Data flow inside the SP

The SP flow is shorter but more security-sensitive.

A request arrives at the assertion consumer service. The framework extracts the encoded message from the form field or URL. The SAML library decodes it, parses the XML with a safe parser, and locates the response and its assertions.

Verification comes next. The library checks the signature against keys loaded from trusted metadata. Only after the signature passes does it read the values. It checks the issuer, status, destination, request linkage, audience, and time windows. It enforces replay rules.

Then the application layer maps the subject to a local identity. This step is application-specific. The application may look up an external identity record, create one on first login, or apply a mapping rule. It must do so using the identifier format and qualifiers, not a display name.

Finally, the session manager creates a local session. It stores the session index for logout, sets a cookie with appropriate attributes, and redirects the user to the original destination. The original destination comes from validated state, never from an unchecked `RelayState` value.

Notice that the SP does not call the IdP during this flow. All the information it needs is in the signed message and in its local metadata. This is why SAML works across organizations with no direct application programming interface between them.

## 14. State consistency across servers

A modern application runs several server instances. A user's request may be handled by one instance and the response by another. SAML introduces state that must survive that transition.

The pending request store must be shared. It holds the request identifier and the original destination. If the response reaches an instance that never saw the request, validation fails. A shared cache or database solves this.

The replay cache must be shared too. If `OneTimeUse` is enforced only in one process, a replay sent to another instance succeeds. The cache entry should live at least as long as the assertion window.

The session index mapping must be shared for logout. If a logout request reaches an instance that does not know the session, the SP cannot respond correctly. The same applies to the IdP session registry.

A helpful design rule is to keep all SAML state in one shared store with a short time-to-live. This avoids subtle inconsistencies and makes failures easy to observe. Local in-memory state is acceptable only in a single-instance lab.

## 15. Failure domains

An architectural review should identify which failures are local and which are global.

A failure of the authentication service at the IdP affects every SP that needs a new login. Existing SP sessions continue to work. A failure of the IdP session store forces reauthentication but does not break assertion validation at SPs.

A failure of the SP metadata store is global for that SP. Without key material, no assertion can be verified. A failure of the pending request store causes intermittent login failures that appear random to users. A failure of the attribute mapping database prevents session creation even though validation succeeds.

A failure of the network path between the browser and either party blocks that step. A failure of the back channel affects artifact resolution and back-channel logout, but not a POST-based login.

Documenting these failure domains helps teams build alerts in the right place. Monitoring validation failures at the SP catches IdP key changes early. Monitoring request creation failures catches SP state problems early.

## 16. Architectural variants

The basic architecture supports several variants.

An SP may use a gateway instead of implementing SAML in the application. The gateway terminates SAML and passes identity to the application through trusted headers or a short-lived token. The application becomes simpler, but the gateway becomes a critical trust boundary. Network controls must prevent direct access to the application that bypasses the gateway.

An IdP may proxy to another IdP. A user from a partner organization authenticates at the partner IdP, and the local IdP issues an assertion to the application. This creates a chain. The `ProxyRestriction` condition limits how far the chain may go.

An organization may run several IdPs for different populations. A discovery service routes each user to the right one. The SP must accept assertions from all of them, which means loading multiple metadata records and keeping issuer checks precise.

Each variant adds components and state. Prefer the simplest architecture that meets the requirement.

## 17. Learning checklist

You should now be able to do the following.

1. Name the main components of an IdP and an SP.
2. Explain why the browser is not a trusted participant.
3. Identify where pending request state lives.
4. Describe two failure domains and their effects.
5. Explain why shared state matters in a cluster.
6. Compare a gateway SP with an application that implements SAML directly.
7. Describe how proxying changes the architecture.

A final architectural consideration is the boundary between configuration and code. Endpoints, entity identifiers, and keys belong in configuration or metadata, not in source code. When a URL is hardcoded in an application, every endpoint change requires a code deployment. When a key is hardcoded, rotation requires a release. Both are avoidable. Load everything that can change from metadata at startup and refresh it on a schedule. Keep code limited to the rules that do not change between deployments, such as which conditions are required and which algorithms are acceptable.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Authentication service` | Verifies credentials at the IdP |
| `Assertion issuance service` | Builds and signs assertions |
| `ACS` | Receives responses at the SP |
| `Pending request store` | Holds request identifiers |
| `Replay cache` | Stores used assertion identifiers |
| `Session registry` | Tracks sessions for logout |
| `Metadata store` | Trust anchor for keys and URLs |
| `Gateway SP` | Proxy that handles SAML for an app |
| `Proxying` | SP acting as IdP downstream |
| `Failure domain` | Scope of a component failure |

| Common mistake | Correct approach |
|---|---|
| Hardcoding endpoints and keys | Load from metadata |
| Keeping SAML state only in memory | Use a shared store |
| Mixing signing and verifying code | Keep role paths separate |
| Ignoring failure domains | Monitor the right component |

## Additional study questions

Answer each question in your own words before reading the answer.

1. Which participants exist in the architecture?

   Answer: Principal, browser, IdP, and SP.

2. What does the IdP authentication service do?

   Answer: Verifies credentials and records the method and time.

3. What does the attribute release service do?

   Answer: Applies policy to decide which attributes are sent.

4. What is the pending-request store for?

   Answer: Matching InResponseTo and remembering the original destination.

5. Why must state be shared?

   Answer: Because responses may reach a different server from requests.

6. What does the session manager create?

   Answer: A local session after successful validation.

7. What is a failure domain?

   Answer: The set of functions affected when a component fails.

8. What breaks when the metadata store fails?

   Answer: No assertion can be verified.

9. What is a gateway SP?

   Answer: A proxy that terminates SAML and passes identity to the application.

10. Why is the browser untrusted?

   Answer: It can be replaced or controlled by an attacker.

11. What does proxying add?

   Answer: A chain of assertions and a need for ProxyRestriction.

12. Where should configuration live?

   Answer: In metadata and configuration, not source code.

## Advanced topics

### Threat analysis

Threats at the architecture level target the boundaries rather than individual messages. The browser is an untrusted courier. An attacker can replace it with a script, replay messages, or modify parameters. The defence is not to trust anything from that direction and to validate every assertion at the SP.

The metadata store is a high-value target. An attacker who can write to it can replace a signing key or endpoint. Protect write access, verify signatures on bundles, and monitor changes. The private signing key at the IdP is another high-value target. A leak lets an attacker issue assertions that pass every check.

Shared state creates a different class of risk. A pending request store that is not shared causes failures. A replay cache that is local to one process lets a replay succeed on another server. These are availability and integrity issues at once.

Denial of service is possible at either endpoint. An unbounded XML parser, a large compressed input, or a slow back channel can exhaust resources. Limit input size, nesting depth, and timeouts.

Residual risk remains after all controls. A compromised IdP can issue valid assertions. The SP cannot detect that through protocol checks. Governance and monitoring are the only defences.

### Implementation patterns

Implementation patterns differ by role. An IdP should separate authentication, attribute policy, assertion issuance, and session tracking into distinct services. That separation makes failures diagnosable and lets each service be hardened independently.

An SP should centralize validation in one module. Every endpoint that consumes assertions should call the same validator. Copying validation logic into several handlers guarantees that one copy will drift.

Keep role logic separate even inside one product. A component that signs assertions for downstream applications should not share code with the component that verifies upstream assertions. The operations are inverses and their assumptions differ.

Load endpoints, entity identifiers, and keys from metadata. Keep only stable rules in code. Refresh metadata on a schedule with a staging file and an atomic swap.

Use a shared expiring store for pending requests, replay entries, and session index mappings. Keep a single store so all servers see the same state. Set a short time-to-live so stale records disappear.

Expose metrics at each boundary. Count requests created, responses received, validation failures by reason, and sessions created. These numbers reveal problems before users report them.

### Troubleshooting guide

When a login fails, classify the failure by component. If the user never reaches the IdP, look at the SP login initiation and the single sign-on URL in metadata. If a login page appears but never completes, look at the IdP session and cookies.

If the response is rejected at the SP, look at validation. Compare the issuer, audience, destination, and key fingerprint. A single mismatch usually explains the failure.

If the failure occurs only sometimes, suspect shared state. Check whether all servers use the same pending request store and replay cache.

If logout fails, check whether the session index was recorded at login and whether logout endpoints exist in metadata.

A systematic approach beats guessing. Read the logs on both sides, compare metadata, and then test one variable at a time.

### Extended review questions

1. Which boundary does the browser cross? Answer: Between the user and both systems, carrying messages.
2. Why is metadata a target? Answer: It holds the keys and endpoints that define trust.
3. What state must be shared? Answer: Pending requests, replay entries, and session mappings.
4. Name one denial-of-service control. Answer: Limit XML input size and nesting depth.
5. What residual risk remains after validation? Answer: A compromised IdP can issue genuine signed assertions.
6. Why separate role logic? Answer: Signing and verifying have opposite assumptions.
7. Where should endpoints live? Answer: In metadata, not source code.
8. What does a validation failure count reveal? Answer: Which check is rejecting messages.
9. Why use a staging file for metadata? Answer: To validate before replacing the active copy.
10. What does an intermittent failure suggest? Answer: A shared-state problem.
11. What enables logout? Answer: Recording the session index at login.
12. How do you classify a failure? Answer: By the component that last handled the message.

## References

- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
