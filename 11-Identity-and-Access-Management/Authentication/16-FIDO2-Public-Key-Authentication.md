---
title: FIDO2 Public-Key Authentication
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - fido2
  - webauthn
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# FIDO2 Public-Key Authentication

> [!info]+ Key idea
>
> FIDO2 combines WebAuthn and CTAP so a browser can use a hardware-backed key pair that is bound to the site origin. This makes credential replay and phishing far harder.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
FIDO2 is a set of specifications for strong public-key authentication on the web. WebAuthn defines the browser and server ceremonies. CTAP defines how the browser talks to an external authenticator such as a security key. The authenticator creates a key pair per relying party and signs challenges when the user is present.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Passwords are portable and phishable. A FIDO2 credential is bound to the relying party identifier, so a fake site cannot obtain a signature that works on the real site even if the user is tricked into touching the key.
You meet FIDO2 authentication in consumer sign-in, enterprise workstation login, passwordless flows, and step-up authentication for sensitive actions. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic user registers a security key with a local test relying party. During authentication, the browser passes a challenge and the relying party identifier to the authenticator. A simulated phishing page on a different origin cannot obtain a usable assertion.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same FIDO2 authentication scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define FIDO2 public-key authentication in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| FIDO2 | The umbrella specification set containing WebAuthn and CTAP. |
| WebAuthn | The browser API and server validation requirements. |
| CTAP | The protocol between a client platform and an external authenticator. |
| Relying party | The service that registers and authenticates users. |
| Authenticator | The device that holds private keys and signs challenges. |
| User presence | A signal that a human interacted with the authenticator. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. FIDO2 splits roles. The relying party runs the server ceremony. The client platform mediates. The authenticator protects the private key and enforces user presence or verification.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why FIDO2 authentication is used in consumer sign-in, enterprise workstation login, passwordless flows, and step-up authentication for sensitive actions and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical FIDO2 authentication arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Relying party creates challenge"] --> B["Browser calls navigator.credentials.get"]
  B --> C["Authenticator checks relying party identifier"]
  C --> D["User presence or verification"]
  D --> E["Authenticator signs challenge"]
  E --> F["Browser returns assertion"]
  F --> G["Server validates origin and signature"]
```

The diagram below shows the components and the order of the checks. The authenticator checks the relying party identifier before signing. The server checks the origin and signature after receiving the assertion.
| Component | Responsibility |
| --- | --- |
| Relying party server | Generates challenges and validates assertions. |
| Browser | Calls navigator.credentials and mediates requests. |
| Authenticator | Generates keys and signs challenges. |
| Credential store | Holds public keys and credential identifiers. |
| Metadata service | Provides authenticator model information where used. |

A registered credential record contains a credential identifier, a public key, the relying party identifier, a user handle, a sign count where supported, and transport information. The private key never leaves the authenticator. Backup flags indicate whether a credential may be synced, which changes the risk model.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The browser is an untrusted intermediary. The authenticator is a trusted signing boundary. The server must validate all fields it receives rather than trusting the client's interpretation. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The relying party generates a random challenge and stores it with a session.
2. The browser calls navigator.credentials.get with the challenge and relying party identifier.
3. The client platform routes the request to an available authenticator.
4. The authenticator matches the relying party identifier to its registered key.
5. The authenticator requires a user gesture or biometric check.
6. The authenticator signs the authenticator data and a hash of the client data.
7. The server validates origin, challenge, signature, and authenticator data.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. Accepting an assertion from a different origin allows a phishing site to reuse a real user's credential.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A relying party that skips origin validation loses the main phishing resistance property of FIDO2.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are private keys inside authenticators and integrity of credential registration. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the authenticator private key must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to FIDO2 authentication.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a phishing site obtain a usable signature? | Bind credentials to the relying party identifier and validate origin. |
| Tampering | Can client data be changed? | Verify the signature over the exact client data hash. |
| Repudiation | Can an assertion be traced? | Log credential identifiers and sign counts without secrets. |
| Information disclosure | Can keys be extracted? | Use hardware-backed authenticators and reject weak models. |
| Denial of service | Can many registrations fill the store? | Rate limit ceremony start endpoints. |
| Elevation of privilege | Can a synced credential bypass policy? | Check backup eligibility flags against policy. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The browser is an untrusted intermediary. The authenticator is a trusted signing boundary. The server must validate all fields it receives rather than trusting the client's interpretation.
The controls below are the ones that matter most in practice.
- Use WebAuthn Level 3 server libraries rather than custom parsers.
- Validate origin, challenge, relying party identifier, flags, and signature.
- Track sign counters where the authenticator supports them.
- Define a policy for discoverable and synced credentials.
- Require user verification for high-assurance operations.

Residual risk remains after all controls are applied. Synced passkeys move private keys between devices through a vendor cloud. That improves convenience but shifts trust to the sync provider.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. FIDO2 credentials are the strongest widely available option for interactive authentication. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by FIDO2 authentication. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: A modern browser and a WebAuthn server library. The JavaScript shown is the client side only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following javascript example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```javascript
async function authenticate(challengeB64, rpId) {
  const challenge = Uint8Array.from(atob(challengeB64), c => c.charCodeAt(0));
  const assertion = await navigator.credentials.get({
    publicKey: {
      challenge,
      rpId,
      timeout: 60000,
      userVerification: "required"
    }
  });
  return assertion;
}
```

navigator.credentials.get asks the platform for an assertion. The rpId binds the request to one origin family. userVerification requests a biometric or PIN check on the authenticator.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as fido2_get.js, and run it with the interpreter. Run inside a secure context on a local test relying party. Supply a base64 challenge generated by the server. A real assertion requires an authenticator and user interaction.
Expected output format: An assertion object whose fields are sent to the server for validation. Do not treat the returned object as trusted data.
Error handling: Calling the API outside a secure context or with an unknown rpId causes a DOMException. Handle it by showing a generic failure.
Security considerations: Never trust client-side success as server-side authentication. The server performs all validation.
Limitations: This snippet shows only the browser call. Registration and server validation are separate ceremonies.
Testing: Call with a mismatched rpId on a test site and confirm that no usable assertion is produced.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This snippet shows only the browser call. Registration and server validation are separate ceremonies. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on FIDO2 authentication.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Password | Universal support | Phishable and reusable |
| TOTP | Offline generation | Code can be relayed by a phishing proxy |
| Security key | Origin bound and phishing resistant | Requires hardware distribution |
| Synced passkey | No hardware needed for users | Trust moves to the sync provider |

FIDO2 credentials are the strongest widely available option for interactive authentication.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. FIDO2 credentials are the strongest widely available option for interactive authentication. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Discoverable credentials, also called resident keys, let a user authenticate without first entering a user name.
Attestation statements can tell a relying party what authenticator model produced a key, though privacy rules limit their use.
Conditional mediation allows passkeys to be offered in an autofill style while keeping origin binding.
Crypto agility matters because authenticator algorithms may change as post-quantum guidance evolves.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in FIDO2 authentication. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Discoverable credentials, also called resident keys, let a user authenticate without first entering a user name.
## 9. Failure modes and recovery

When FIDO2 authentication fails, the impact is rarely limited to one login screen. A relying party that skips origin validation loses the main phishing resistance property of FIDO2.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A relying party that skips origin validation loses the main phishing resistance property of FIDO2. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Accepting an assertion without checking the challenge.
- Allowing any rpId supplied by the client.
- Treating a successful client call as proof of authentication.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving FIDO2 authentication. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for FIDO2 authentication.
- Ceremony failures by reason code.
- Registrations per authenticator model.
- Sign count regressions that may indicate cloning.
- Assertions from unexpected origins.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Ceremony failures by reason code. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[13-Digital-Signatures-and-Challenge-Response]] — explains the signing pattern
- [[23-Passkeys]] — covers synced credentials and user experience
- [[24-WebAuthn-Architecture]] — details the roles and ceremonies

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: FIDO2 combines WebAuthn and CTAP so a browser can use a hardware-backed key pair that is bound to the site origin. This makes credential replay and phishing far harder. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. FIDO2 credentials are the strongest widely available option for interactive authentication. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain FIDO2 public-key authentication to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [CTAP 2.2](https://fidoalliance.org/specs/fido-v2.2-rd-20250722/fido-client-to-authenticator-protocol-v2.2-rd-20250722.html) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) — MDN. Accessed 2026-11-27.

- [Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-27.
