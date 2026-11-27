---
title: HTTP Artifact Binding
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - bindings
  - artifact
  - soap
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Bindings
  - OASIS SAML 2.0 Core
---

# HTTP Artifact Binding

> [!info]+ Key idea
>
> The HTTP Artifact binding sends only a small reference through the browser. The receiver resolves that reference directly with the sender, so the full assertion never passes through the user's agent.

The HTTP Artifact binding is the most private of the browser-facing bindings. Instead of sending the assertion through the browser, the sender sends a short artifact. The receiver then contacts the sender directly to retrieve the real message. This note explains the artifact format, the resolution exchange, and the operational requirements. See [[24-SOAP-Binding]] for the transport used in resolution.

## 1. When to use it

Use the HTTP Artifact binding when the following are true.

- The assertion should not pass through the browser.
- The two systems can reach each other directly over the network.
- The deployment can manage a back-channel service with its own TLS and signature checks.

It is less common than Redirect and POST because it needs direct connectivity and extra endpoints. It appears in federations where privacy or message size matters.

## 2. Artifact format

A SAML artifact is a string that is base64-encoded after binary construction. The decoded value is 44 bytes.

| Field | Size | Meaning |
|---|---|---|
| Type code | 2 bytes | Must be `0x0004` for SAML 2.0 |
| Source identifier | 20 bytes | A hash derived from the issuer's entity ID |
| Message handle | 20 bytes | A random value identifying the message |

The source identifier lets the receiver find the issuer that created the artifact. The specification uses a SHA-1 hash of the entity identifier for this field. The hash is used only as an identifier, not for security. The message handle must be random and unpredictable.

The following Python snippet decodes an artifact for learning. It is illustrative and `NOT_TESTED`.

```python
import base64
import struct

artifact = "AAQAAABkZXJpdmVkLWZyb20tZW50aXR5LWlkLWhhc2gAbWVzc2FnZS1oYW5kbGU"
raw = base64.b64decode(artifact)
type_code = struct.unpack(">H", raw[:2])[0]
source_id = raw[2:22]
handle = raw[22:44]

print("Type code:", hex(type_code))
print("Source ID length:", len(source_id))
print("Handle length:", len(handle))
```

Purpose: to show the three fields of a decoded artifact.

Prerequisites: Python 3.9 or later.

Installation: none.

Execution: `python decode_artifact.py`.

Expected output format: a hex type code and two length lines.

Error handling: invalid base64 raises `binascii.Error`. A short value causes slicing to produce fewer bytes than expected.

Security considerations: the artifact must be treated as a secret-like reference. Anyone who holds it can resolve the message. Use TLS and validate the resolution response.

Limitations: the example string is synthetic and may not decode to exactly 44 bytes. Use a real artifact from a lab for accurate results.

Testing: `NOT_TESTED`.

## 3. Resolution exchange

The receiver sends an `ArtifactResolve` message to the artifact resolution service of the source. The source responds with an `ArtifactResponse` that contains the original protocol message.

```xml
<samlp:ArtifactResolve xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
    ID="_resolve-1001" Version="2.0"
    IssueInstant="2026-11-27T21:00:00Z"
    Destination="https://idp.example.test/artifact-resolution">
  <saml:Issuer>https://app.example.test/metadata</saml:Issuer>
  <samlp:Artifact>SYNTHETIC_ARTIFACT</samlp:Artifact>
</samlp:ArtifactResolve>
```

This example is illustrative and `NOT_TESTED`. Both `ArtifactResolve` and `ArtifactResponse` should be signed. Mutual TLS or server-side TLS with message signatures is expected.

The flow is shown below.

```mermaid
sequenceDiagram
    participant B as Browser
    participant SP as Service provider
    participant IdP as Identity provider
    IdP->>B: Redirect with artifact and RelayState
    B->>SP: GET ACS with artifact
    SP->>IdP: ArtifactResolve over SOAP back channel
    IdP->>SP: ArtifactResponse containing Response
    SP->>SP: Validate assertion and create session
```

The diagram shows that the browser carries only the artifact. The real message travels on the back channel. The SP validates the resolved message exactly as it would a POST response.

## 4. Endpoints in metadata

Both parties publish an `ArtifactResolutionService` endpoint. It has a `Binding` of SOAP and an `index`. The artifact source identifier helps the receiver find the correct source entity in metadata.

The receiver must confirm that the issuer returned in the resolved message matches the source of the artifact. A mismatch means the resolution went to the wrong system or the message was substituted.

## 5. Security considerations

| Risk | Mitigation |
|---|---|
| Artifact interception in the browser | Short lifetime and one-time use |
| Unsolicited resolution response | Verify signature and `InResponseTo` |
| Wrong source entity | Compare source identifier with metadata |
| Replay of the artifact | Consume each handle once |
| Eavesdropping on back channel | TLS with strong configuration |

An artifact should be consumed only once. The source should delete it after successful resolution. The receiver should reject a second resolution attempt for the same handle.

## 6. Advantages and limitations

Advantages follow.

- The assertion does not pass through the browser.
- Large messages are possible because the browser carries only a small handle.
- The back channel can use mutual authentication.

Limitations follow.

- Both systems need network reachability to each other.
- Extra endpoints and state are required.
- Resolution failures leave the user waiting.
- More configuration is needed, so implementation errors are more likely.

## 7. Validation after resolution

After the `ArtifactResponse` arrives, the SP performs the normal validation steps. It verifies signatures, issuer, audience, destination, times, and request linkage. The artifact binding does not relax any assertion rules. See [[37-SAML-Assertion-Validation-Steps]].

## 8. Common mistakes

1. Treating the artifact as the assertion.
2. Skipping signature checks because the back channel uses TLS.
3. Reusing artifact handles.
4. Not checking that the response comes from the artifact's source.
5. Forgetting to declare an artifact resolution endpoint in metadata.

## 9. Relationship to other notes

[[24-SOAP-Binding]] explains the resolution transport. [[21-HTTP-Redirect-Binding]] and [[22-HTTP-POST-Binding]] cover the other browser bindings. [[05-Metadata]] shows where resolution endpoints are declared. [[25-Web-Browser-SSO-Profile]] shows where artifact can be selected.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Artifact` | Small reference carried by the browser |
| `Type code` | First two bytes, value 0x0004 |
| `Source ID` | Hash of issuer entity identifier |
| `Message handle` | Random identifier |
| `ArtifactResolve` | Request to resolve an artifact |
| `ArtifactResponse` | Resolved message |
| `ArtifactResolutionService` | Metadata endpoint |
| `Back channel` | Direct system connection |
| `One-time use` | Handle consumed once |
| `Base64` | Encoding of the artifact |

| Common mistake | Correct approach |
|---|---|
| Treating the artifact as the assertion | Resolve it first |
| Skipping signatures because of TLS | Verify messages |
| Reusing handles | Consume once |
| Not checking the source | Compare with metadata |

## Additional study questions

Answer each question in your own words before reading the answer.

1. What does the browser carry?

   Answer: Only a 44-byte artifact, base64 encoded.

2. What are the three fields?

   Answer: Type code, source identifier, and message handle.

3. What is the type code for SAML 2.0?

   Answer: 0x0004.

4. How is the source identifier derived?

   Answer: From a hash of the issuer entity identifier.

5. What message asks for the real content?

   Answer: ArtifactResolve.

6. What message returns it?

   Answer: ArtifactResponse.

7. Which binding carries resolution?

   Answer: SOAP.

8. Why is this binding more private?

   Answer: The assertion does not pass through the browser.

9. What state must the sender keep?

   Answer: The mapping from handle to message.

10. Why must handles be random?

   Answer: To prevent guessing.

11. What must be validated after resolution?

   Answer: The same assertion checks as for POST.

12. What is a limitation?

   Answer: Both systems need network reachability.

## Deep review of the HTTP Artifact binding

The HTTP Artifact binding sends only a small reference through the browser. The full assertion moves directly between the two systems.

The artifact is base64-encoded binary. After decoding it is 44 bytes. The first two bytes are a type code with value 0x0004. The next twenty bytes are a source identifier derived from a hash of the issuer's entity identifier. The last twenty bytes are a random message handle.

The receiver contacts the source using `ArtifactResolve`. The source returns `ArtifactResponse` containing the original protocol message. Resolution normally uses SOAP, so both systems must publish artifact resolution endpoints in metadata.

This design keeps the assertion out of the browser. It also supports large messages. The price is complexity. Both systems need direct network reachability, a resolution service, and state that maps handles to messages.

Security requires short-lived, random, one-time handles. A predictable handle could be guessed. A captured handle should be usable only once. The source deletes it after resolution.

The resolved message must be validated exactly as a POST response would be. The back channel does not remove the need for signatures, audience checks, time checks, and replay protection. TLS protects the connection, not the message after it is stored.

Study questions:

1. What does the browser carry? Answer: a small artifact.
2. How long is the decoded artifact? Answer: 44 bytes.
3. What is the type code? Answer: 0x0004.
4. What is the source identifier? Answer: a hash of the issuer entity identifier.
5. What is the message handle? Answer: a random identifier for the stored message.
6. Which message requests the content? Answer: ArtifactResolve.
7. Which message returns it? Answer: ArtifactResponse.
8. Which binding carries resolution? Answer: SOAP.
9. Why must handles be random? Answer: to prevent guessing.
10. What validation is required after resolution? Answer: the normal assertion checks.


## Advanced design considerations

The artifact binding changes where the assertion travels. The browser receives only a short reference. The receiver resolves that reference directly with the source. This gives better privacy and avoids URL size limits, but it requires network reachability and more state.

The decoded artifact is 44 bytes. The type code is 0x0004 for SAML 2.0. The source identifier is derived from a hash of the issuer's entity identifier, and the message handle is random. The source identifier lets the receiver locate the correct source in metadata. The hash is an identifier, not a security control.

The message handle must be unpredictable and single-use. The source stores the message under that handle. When a resolution request arrives, it looks up the handle, returns the message, and deletes the entry. A second resolution attempt fails. This limits replay of the artifact.

Resolution uses `ArtifactResolve` and `ArtifactResponse`. Both should be signed. TLS protects the connection. Message signatures prove origin even if the message is logged or forwarded.

The resolved message is then validated as if it had arrived by POST. The audience, times, recipient, issuer, and signature still matter. The back channel does not relax any rule.

Operationally, resolution failures are a distinct class. If the source is unreachable, the user waits at the SP. A short timeout and a clear error page are better than a long hang. Archived artifacts should expire quickly.

## Further case study: the artifact that crossed federations

An SP receives an artifact and resolves it with the system named by the source identifier. Because two entities in different federations share a similar identifier, the SP sends the resolution request to the wrong system. That system returns a response with an issuer that does not match the expected IdP.

The SP rejects the response because of the issuer check. The failure is correct but confusing. The root cause is ambiguous source identification. The fix is to map the source identifier to exactly one entity in trusted metadata and to reject ambiguity.

A second case involves a handle that is reused after a restart. Because the source stores mappings in memory, a restart loses them. Resolution fails for artifacts issued before the restart. Use a shared store with a short expiry if the source may restart.

A third case skips signature checks on the `ArtifactResponse` because the back channel uses TLS. An attacker with access to the network path can substitute a response. Message signatures remain required.

## Further operational checklist

1. Generate random message handles.
2. Store handle-to-message mappings with short expiry.
3. Consume each handle once.
4. Map source identifiers to exactly one trusted entity.
5. Require an artifact resolution endpoint in metadata.
6. Sign ArtifactResolve and ArtifactResponse.
7. Use TLS with strong configuration.
8. Validate the resolved message fully.
9. Set short resolution timeouts.
10. Log resolution failures without logging the message.

## Further worked example

The following Python snippet decodes an artifact into its three fields. It is teaching code and is `NOT_TESTED`.

```python
import base64
import struct

def decode_artifact(value):
    raw = base64.b64decode(value, validate=True)
    if len(raw) != 44:
        raise SystemExit("artifact must decode to 44 bytes")
    kind = struct.unpack(">H", raw[:2])[0]
    return kind, raw[2:22], raw[22:44]
```

Purpose: to expose the type code, source identifier, and message handle. Prerequisites: Python 3.9. Installation: none. Execution: pass a real artifact from a lab. Expected output: an integer and two byte strings. Error handling: invalid base64 or length exits with a message. Security considerations: the handle is sensitive; do not log it. Limitations: the artifact is not verified. Testing: `NOT_TESTED`.

## Further integration notes

The artifact binding relies on [[24-SOAP-Binding]] for resolution and is declared in [[05-Metadata]]. It can be selected in [[25-Web-Browser-SSO-Profile]]. Compare it with [[21-HTTP-Redirect-Binding]] and [[22-HTTP-POST-Binding]]. Assertion validation is in [[37-SAML-Assertion-Validation-Steps]].

## Further study questions

1. What does the browser carry? Answer: A short artifact.
2. How long is the decoded artifact? Answer: 44 bytes.
3. What is the type code? Answer: 0x0004.
4. How is the source identifier derived? Answer: From a hash of the issuer entity identifier.
5. What is the handle? Answer: A random identifier for the stored message.
6. Which message requests resolution? Answer: ArtifactResolve.
7. Which message returns the content? Answer: ArtifactResponse.
8. Which binding carries resolution? Answer: SOAP.
9. Why consume handles once? Answer: To limit replay.
10. Why keep message signatures? Answer: TLS does not prove message origin.
11. What happens if the source restarts? Answer: In-memory mappings are lost.
12. Is validation relaxed after resolution? Answer: No.

## Final review: HTTP Artifact binding

This final section consolidates the operational view of HTTP Artifact binding. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. What does browser carry? Answer: A short artifact.
2. Decoded length? Answer: 44 bytes.
3. Type code? Answer: 0x0004.
4. Source identifier? Answer: Hash of issuer entity identifier.
5. Message handle? Answer: Random identifier for stored message.
6. Request message? Answer: ArtifactResolve.
7. Response message? Answer: ArtifactResponse.
8. Resolution binding? Answer: SOAP.
9. Why consume handles once? Answer: Limit replay.
10. Keep message signatures? Answer: Yes.
11. After restart? Answer: In-memory mappings lost.
12. Validation relaxed? Answer: No.

## Artifact binding trade-offs

The artifact binding trades simplicity for privacy. The browser carries a short handle instead of the assertion. The receiver resolves the handle directly. This keeps sensitive data out of the browser but requires network reachability and extra state.

The handle must be random and single-use. A predictable handle can be guessed. A reused handle can be replayed. The source should delete each mapping after resolution.

Resolution messages should be signed. TLS protects the connection. Message signatures protect the message after it is stored or forwarded.

The resolved message is validated normally. The back channel does not relax audience, time, recipient, or signature checks.

### Additional review questions

1. What does browser carry? Answer: A short artifact.
2. Decoded length? Answer: 44 bytes.
3. Type code? Answer: 0x0004.
4. Source identifier? Answer: Hash of issuer entity ID.
5. Handle? Answer: Random message identifier.
6. Why random handle? Answer: Prevent guessing.
7. Why one-time? Answer: Prevent replay.
8. Resolve request? Answer: ArtifactResolve.
9. Resolve response? Answer: ArtifactResponse.
10. Resolution binding? Answer: SOAP.
11. Where declared? Answer: ArtifactResolutionService in metadata.
12. Why sign resolution? Answer: Prove origin.
13. Does TLS replace signatures? Answer: No.
14. What state does source keep? Answer: Handle to message mapping.
15. What if source restarts? Answer: Mappings may be lost.
16. Validation after resolution? Answer: Full normal validation.
17. Privacy benefit? Answer: Assertion not in browser.
18. Main limitation? Answer: Needs direct connectivity.
19. Why short expiry on artifacts? Answer: Limit exposure.
20. Why check source identifier? Answer: Avoid wrong entity.

## Key takeaways

1. The artifact binding sends a short reference through the browser and resolves it directly between systems.
2. A decoded artifact is 44 bytes: a two-byte type code, a 20-byte source identifier, and a 20-byte message handle.
3. The type code for SAML 2.0 is 0x0004.
4. The source identifier is derived from a hash of the issuer entity identifier. It is an identifier, not a security control.
5. The message handle must be random and single-use.
6. ArtifactResolve asks the source for the message. ArtifactResponse carries it back.
7. Resolution usually uses SOAP, so both systems must declare artifact resolution endpoints in metadata.
8. Sign resolution messages. TLS protects the connection but not stored messages.
9. The resolved message must pass the normal assertion validation checks.
10. A source restart can lose in-memory handle mappings. Use shared state if restarts are expected.
11. The privacy benefit is that the assertion never passes through the browser.
12. The main limitation is the need for direct network reachability.

## Final deployment checklist

- Confirm that artifacts decode to exactly 44 bytes.
- Confirm that the type code equals 0x0004.
- Confirm that message handles are generated randomly.
- Confirm that each handle is consumed only once.
- Confirm that the source maps the source identifier to one trusted entity.
- Confirm that ArtifactResolve and ArtifactResponse are signed.
- Confirm that the resolution service is declared in metadata.
- Confirm that the resolved message receives full assertion validation.
- Confirm that artifact expiry is short.
- Confirm that handle-to-message state survives a source restart.
- Confirm that TLS is configured with strong certificate validation.
- Confirm that artifacts and handles are not written to logs.

One more operational point concerns time. An artifact should expire quickly, because it is a bearer reference to a message. A long-lived artifact increases the window in which a captured handle can be resolved by an attacker. Choose an expiry that covers the slowest realistic browser round trip plus a small margin, and delete the stored mapping as soon as resolution succeeds. Monitor resolution failures that arrive after expiry, since a cluster of them may indicate a browser delay or an attempted replay. Keep these checks in the lab so the behaviour is understood before deployment.

A second point concerns the mapping between an artifact and its message. The source system must keep that mapping available until the receiver has resolved it, but it should not keep it forever. A short expiry with a clean deletion process gives the best balance. If the source uses a database or a shared cache, confirm that the expiry is enforced even when the service restarts. An expired handle that is still accepted means the one-time guarantee is weaker than intended. Use a small synthetic test to confirm that a second resolution attempt fails as expected.

## References

- [OASIS SAML 2.0 Bindings](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
