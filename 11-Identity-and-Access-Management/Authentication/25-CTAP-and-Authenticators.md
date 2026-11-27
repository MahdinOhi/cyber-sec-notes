---
title: CTAP and Authenticators
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - ctap
  - hardware
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# CTAP and Authenticators

> [!info]+ Key idea
>
> CTAP lets a browser talk to an external authenticator. The authenticator protects private keys and enforces user presence before signing.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
The Client to Authenticator Protocol, shortened to CTAP, defines how a client platform communicates with a roaming authenticator such as a USB, NFC, or Bluetooth security key. WebAuthn defines the server ceremony, while CTAP defines the local device exchange.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A browser cannot assume that every authenticator has the same interface. CTAP standardises the messages so that a relying party can use many key models without custom drivers.
You meet CTAP and authenticators in security keys, roaming authenticators, hybrid phone flows, and enterprise hardware token deployments. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic user inserts a test security key. The browser sends a CTAP request containing the relying party identifier and a hash of the client data. The key checks its credential store and returns a signature after a touch gesture.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same CTAP and authenticators scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define CTAP and authenticators in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| CTAP | Client to Authenticator Protocol. |
| Roaming authenticator | A device that can move between client platforms. |
| Platform authenticator | An authenticator built into a device. |
| User presence | Evidence that a human touched or approved the request. |
| User verification | A local PIN or biometric check. |
| Resident key | A credential stored on the authenticator. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. WebAuthn is the language between the relying party and the browser. CTAP is the language between the browser and the authenticator.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why CTAP and authenticators is used in security keys, roaming authenticators, hybrid phone flows, and enterprise hardware token deployments and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical CTAP and authenticators arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["Browser WebAuthn call"] --> B["Client platform builds CTAP request"]
  B --> C["Authenticator checks relying party"]
  C --> D["User presence or verification"]
  D --> E["Authenticator signs and responds"]
  E --> F["Browser returns WebAuthn result"]
```

The diagram below shows the components and the order of the checks. CTAP sits below WebAuthn. The relying party never speaks CTAP directly.
| Component | Responsibility |
| --- | --- |
| Client platform | Constructs CTAP requests from WebAuthn calls. |
| Roaming authenticator | Stores keys and returns signed responses. |
| Transport | USB, NFC, or Bluetooth carrying CTAP messages. |
| Relying party | Validates the resulting WebAuthn data. |
| Policy service | Decides which authenticator classes are acceptable. |

A CTAP response contains authenticator data, a signature, and user information for some operations. The authenticator data includes the relying party identifier hash, flags, and a counter. The relying party sees the WebAuthn representation, not the raw CTAP messages, but the fields originate here.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The authenticator is a separate device with its own security domain. The client platform is untrusted by the relying party. The transport can be observed but the signature protects the meaningful data. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. A WebAuthn call arrives at the client platform.
2. The platform builds a CTAP request with relying party data and a client data hash.
3. The platform sends the request over the available transport.
4. The authenticator finds the matching credential.
5. The authenticator requires a user gesture or verification.
6. The authenticator signs the authenticator data and client data hash.
7. The platform converts the response into a WebAuthn result for the relying party.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. An authenticator that does not enforce user presence allows a malicious local process to sign silently.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A lost hardware key may lock a user out unless a second credential or recovery path exists.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are authenticator private keys and enforcement of user presence. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: private keys stored in the authenticator must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to CTAP and authenticators.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a fake authenticator claim to be trusted? | Use attestation and metadata where policy requires it. |
| Tampering | Can CTAP responses be altered? | The relying party verifies signatures over the resulting data. |
| Repudiation | Can authenticator use be traced? | Log credential identifiers and counters. |
| Information disclosure | Can keys be extracted from the device? | Use certified hardware and avoid software-only authenticators for high assurance. |
| Denial of service | Can a transport be jammed? | Support multiple transports and credentials. |
| Elevation of privilege | Can a weak authenticator satisfy a strong policy? | Enforce user verification and model policy. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The authenticator is a separate device with its own security domain. The client platform is untrusted by the relying party. The transport can be observed but the signature protects the meaningful data.
The controls below are the ones that matter most in practice.
- Require user presence and, where needed, user verification.
- Use certified authenticators for high-assurance roles.
- Support more than one credential per user.
- Check signature counters where supported.
- Define policy for synced versus device-bound credentials.

Residual risk remains after all controls are applied. Supply chain compromise of an authenticator model undermines the device boundary. Metadata services and attestation help detect unsupported models.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Enterprises often allow platform authenticators for convenience and require roaming hardware keys for administrators. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by CTAP and authenticators. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: No code dependencies. The example is an illustrative policy artifact.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following yaml example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```yaml
authenticator_policy:
  allow_platform_authenticators: true
  allow_roaming_authenticators: true
  require_user_verification: true
  require_attestation: false
  allowed_transports:
    - usb
    - nfc
  minimum_sign_count: 0
```

The policy allows common transports and requires user verification. Attestation is disabled here because it raises privacy concerns and is not needed for the lab.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as authenticator_policy.yaml, and run it with the interpreter. Store as a lab policy file and check it with a YAML parser. It describes intent, not enforcement.
Expected output format: No program output. This is a declarative artifact.
Error handling: A YAML parser will report indentation errors if the file is edited incorrectly.
Security considerations: Do not record authenticator serial numbers or personal identifiers in this policy.
Limitations: Enforcement belongs in the relying party and client platform.
Testing: Parse the file and confirm that the transport list contains exactly the two intended entries.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. Enforcement belongs in the relying party and client platform. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on CTAP and authenticators.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Platform authenticator | Built into the device | Tied to one device |
| Roaming hardware key | Portable and strong | Can be lost |
| Software authenticator | No hardware cost | Keys are exposed to host compromise |
| Hybrid phone flow | Uses a device users carry | Depends on proximity and platform security |

Enterprises often allow platform authenticators for convenience and require roaming hardware keys for administrators.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Enterprises often allow platform authenticators for convenience and require roaming hardware keys for administrators. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Resident keys consume authenticator storage, so capacity planning matters in large deployments.
A signature counter can reveal cloned credentials when it decreases, but not all authenticators implement it.
Firmware updates can change authenticator behaviour, so metadata should include version information.
Hybrid flows use proximity signals to bind a phone to a nearby computer without exposing the credential.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in CTAP and authenticators. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Resident keys consume authenticator storage, so capacity planning matters in large deployments.
## 9. Failure modes and recovery

When CTAP and authenticators fails, the impact is rarely limited to one login screen. A lost hardware key may lock a user out unless a second credential or recovery path exists.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A lost hardware key may lock a user out unless a second credential or recovery path exists. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Allowing software authenticators for privileged accounts.
- Skipping user verification because the authenticator supports a touch gesture.
- Depending on a single transport for all users.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving CTAP and authenticators. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for CTAP and authenticators.
- Registrations by authenticator type and transport.
- Sign count regressions.
- Failures caused by unsupported authenticators.
- Accounts with only one credential.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Registrations by authenticator type and transport. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[16-FIDO2-Public-Key-Authentication]] — introduces FIDO2 roles
- [[24-WebAuthn-Architecture]] — places CTAP under WebAuthn
- [[23-Passkeys]] — contrasts syncable credentials with hardware keys

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: CTAP lets a browser talk to an external authenticator. The authenticator protects private keys and enforces user presence before signing. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Enterprises often allow platform authenticators for convenience and require roaming hardware keys for administrators. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain CTAP and authenticators to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [CTAP 2.2](https://fidoalliance.org/specs/fido-v2.2-rd-20250722/fido-client-to-authenticator-protocol-v2.2-rd-20250722.html) — FIDO Alliance. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) — MDN. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
