---
title: WebAuthn Architecture
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - webauthn
  - architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# WebAuthn Architecture

> [!info]+ Key idea
>
> WebAuthn defines two ceremonies between a relying party and an authenticator, mediated by a browser. The relying party validates signed data rather than trusting the client.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
WebAuthn is a web authentication specification published by the W3C. Level 3 became a W3C Recommendation on 25 August 2026. It defines a registration ceremony and an authentication ceremony, the data structures they exchange, and the validation steps a relying party must perform.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A web service cannot trust a browser to decide that a user is authentic. WebAuthn moves the decision to the relying party by requiring a signature from an authenticator and a set of server-side checks over origin, challenge, and authenticator data.
You meet WebAuthn architecture in browser login, passwordless sign-in, step-up authentication, and enterprise workforce identity. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A local test relying party runs both ceremonies with synthetic users. Registration stores a public key. Authentication validates an assertion and creates a session. No password is involved at any point.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same WebAuthn architecture scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define WebAuthn architecture in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Relying party | The service that registers users and validates ceremonies. |
| Client platform | The browser and operating system that mediate requests. |
| Authenticator | The entity that creates and uses a private key. |
| Ceremony | A complete registration or authentication exchange. |
| Relying party identifier | The origin-derived string that credentials are bound to. |
| Attestation | Optional evidence about the authenticator model. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Three roles interact. The relying party owns the account and performs validation. The client platform mediates. The authenticator protects the private key and enforces user presence or verification.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why WebAuthn architecture is used in browser login, passwordless sign-in, step-up authentication, and enterprise workforce identity and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical WebAuthn architecture arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Relying party generates challenge"] --> B["Browser calls WebAuthn API"]
  B --> C["Authenticator acts on request"]
  C --> D["Registration returns public key"]
  C --> E["Authentication returns assertion"]
  D --> F["Server stores public key"]
  E --> G["Server validates and signs in"]
```

The diagram below shows the components and the order of the checks. Both ceremonies begin with a server challenge and end with a server validation. The browser is a carrier, not a trusted decision maker.
| Component | Responsibility |
| --- | --- |
| Relying party server | Generates challenges and performs validation. |
| Client platform | Calls navigator.credentials and routes CTAP messages. |
| Authenticator | Generates keys and signs assertions. |
| Credential database | Stores public keys and credential metadata. |
| Session service | Holds pending challenges and created sessions. |

The two ceremonies share similar data structures. Client data contains a type, a challenge, and an origin. Authenticator data contains a relying party identifier hash, flags, a signature counter, and optional attested credential data. A signature covers the authenticator data plus a hash of the client data. The relying party must check each part.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The browser is not trusted. The authenticator is trusted for key protection. The relying party is the only component that makes the authentication decision. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The relying party creates a random challenge and stores it in session state.
2. The browser calls navigator.credentials.create or navigator.credentials.get.
3. The client platform routes the request to a suitable authenticator.
4. The authenticator checks the relying party identifier and requires user verification.
5. The authenticator creates a key pair during registration or signs during authentication.
6. The browser returns the credential or assertion to the relying party.
7. The relying party validates all fields and updates stored state.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A relying party that validates only the signature ignores the binding that makes WebAuthn phishing resistant.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A validation bug can allow an attacker to register a credential for another account or reuse an assertion.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are credential bindings, challenge freshness, and authenticator state. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the authenticator private key must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to WebAuthn architecture.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a different origin obtain a valid assertion? | Validate the client data origin and relying party identifier hash. |
| Tampering | Can flags or counter values be changed? | Verify the signature over the exact authenticator data. |
| Repudiation | Can ceremonies be audited? | Log credential identifiers, challenges, and results. |
| Information disclosure | Can attestation leak device information? | Use attestation only when a policy need exists. |
| Denial of service | Can ceremony endpoints be flooded? | Rate limit challenge creation and bound pending challenges. |
| Elevation of privilege | Can a weak authenticator be used for admin login? | Enforce user verification and authenticator policy. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The browser is not trusted. The authenticator is trusted for key protection. The relying party is the only component that makes the authentication decision.
The controls below are the ones that matter most in practice.
- Implement WebAuthn Level 3 validation with a maintained library.
- Validate type, challenge, origin, relying party hash, flags, and signature.
- Track sign counters when the authenticator provides them.
- Bind challenges to sessions and expire them.
- Define a clear policy for attestation and backup flags.

Residual risk remains after all controls are applied. Platform authenticators vary in quality. Relying parties can express preferences but cannot inspect all device security properties.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Use WebAuthn Level 3 dated 25 August 2026 for new designs and confirm that the server library supports it. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by WebAuthn architecture. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: A WebAuthn server library in the language of your choice. The example is a step list again to avoid inventing a library API.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following text example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```text
Registration validation:
  1. Verify client data type is webauthn.create.
  2. Verify challenge matches the pending value.
  3. Verify origin is the expected HTTPS origin.
  4. Verify rpIdHash matches the relying party identifier.
  5. Verify user presence and configured user verification flags.
  6. Verify attestation according to policy, if requested.
  7. Store credential id, public key, and sign count.

Authentication validation:
  1. Verify client data type is webauthn.get.
  2. Verify challenge, origin, and rpIdHash.
  3. Verify user flags required by policy.
  4. Verify signature over authenticator data plus hashed client data.
  5. Check sign counter against the stored value.
  6. Mark challenge used and create a session.
```

The two lists show that most checks are shared. The main difference is that registration stores a new public key while authentication consumes an assertion.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as webauthn_validation.txt, and run it with the interpreter. Use as a code review checklist. Do not treat this text as executable validation code.
Expected output format: No program output. This is a checklist artifact.
Error handling: A missing challenge value must abort the ceremony.
Security considerations: Use a maintained library that implements these checks in constant-time where needed.
Limitations: The checklist omits extension processing and error reporting details.
Testing: Map each checklist line to a function in your chosen library and note gaps.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. The checklist omits extension processing and error reporting details. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on WebAuthn architecture.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| WebAuthn Level 2 | Widely implemented | Superseded by Level 3 |
| WebAuthn Level 3 | Current W3C Recommendation | Newer library versions required |
| Custom signature protocol | Full control | Easy to get validation wrong |
| SMS OTP | Simple integration | Phishable and interceptable |

Use WebAuthn Level 3 dated 25 August 2026 for new designs and confirm that the server library supports it.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Use WebAuthn Level 3 dated 25 August 2026 for new designs and confirm that the server library supports it. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Extensions can add credential properties, but unknown extensions should not be required for a login to succeed.
Attestation conveys authenticator model information and raises privacy concerns, so many relying parties skip it.
Large organisations use metadata services to track authenticator models and their security properties.
Crypto agility matters because signature algorithms may change over time.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in WebAuthn architecture. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Extensions can add credential properties, but unknown extensions should not be required for a login to succeed.
## 9. Failure modes and recovery

When WebAuthn architecture fails, the impact is rarely limited to one login screen. A validation bug can allow an attacker to register a credential for another account or reuse an assertion.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A validation bug can allow an attacker to register a credential for another account or reuse an assertion. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Trusting client JavaScript to validate the ceremony.
- Accepting a challenge that was generated by the browser.
- Ignoring the relying party identifier hash.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving WebAuthn architecture. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for WebAuthn architecture.
- Ceremony failures by validation step.
- Registrations per authenticator model.
- Sign count regressions.
- Challenges issued but never used.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Ceremony failures by validation step. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[22-Passwordless-Authentication]] — describes the user-facing flow
- [[25-CTAP-and-Authenticators]] — covers the client to authenticator protocol
- [[27-WebAuthn-Registration-Ceremony]] — details registration

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: WebAuthn defines two ceremonies between a relying party and an authenticator, mediated by a browser. The relying party validates signed data rather than trusting the client. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Use WebAuthn Level 3 dated 25 August 2026 for new designs and confirm that the server library supports it. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain WebAuthn architecture to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) — MDN. Accessed 2026-11-27.

- [CTAP 2.2](https://fidoalliance.org/specs/fido-v2.2-rd-20250722/fido-client-to-authenticator-protocol-v2.2-rd-20250722.html) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Guide](https://webauthn.guide/) — Duo Security. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
