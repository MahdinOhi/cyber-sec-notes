---
title: WebAuthn Registration Ceremony
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - webauthn
  - registration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# WebAuthn Registration Ceremony

> [!info]+ Key idea
>
> Registration creates a credential and binds its public key to an account after the relying party validates the attestation object and client data.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
The WebAuthn registration ceremony begins when a relying party asks a browser to create a credential. The authenticator generates a key pair, returns a public key and attestation object, and the relying party validates the response before storing the credential.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. If an attacker can register their own public key on another user's account, they can later authenticate as that user. Registration therefore needs the same care as authentication and must occur after the user is already authenticated or proofed.
You meet WebAuthn registration in passkey enrollment, security key registration, and account setup in passwordless systems. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic authenticated user registers a test key. The relying party generates a challenge, calls navigator.credentials.create, validates the returned data, and stores the public key with a credential identifier.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same WebAuthn registration scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define WebAuthn registration ceremony in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Attestation object | Authenticator data plus an attestation statement. |
| Attestation statement | Optional evidence about the authenticator. |
| Credential identifier | An identifier used to locate the credential later. |
| User handle | An opaque identifier for the account. |
| User verification | A local check that the user is present and verified. |
| Authenticator data | A structure containing relying party hash, flags, and counter. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Registration is a binding event. It connects an account, a relying party identifier, and a public key under a policy that states which authenticators are acceptable.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why WebAuthn registration is used in passkey enrollment, security key registration, and account setup in passwordless systems and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical WebAuthn registration arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Authenticated user requests enrollment"] --> B["Server creates challenge and user handle"]
  B --> C["Browser calls navigator.credentials.create"]
  C --> D["Authenticator generates key pair"]
  D --> E["Return attestation object and client data"]
  E --> F["Server validates challenge and origin"]
  F --> G["Server checks rpIdHash and flags"]
  G --> H["Store public key and credential id"]
```

The diagram below shows the components and the order of the checks. The user must already be authenticated before registration begins. Validation happens on the server before any public key is stored.
| Component | Responsibility |
| --- | --- |
| Relying party server | Generates options and validates the response. |
| Browser | Calls navigator.credentials.create. |
| Authenticator | Creates the key pair and signs the attestation. |
| Credential store | Stores the public key and metadata. |
| Session service | Holds the pending challenge. |

The registration response contains client data, an attestation object, and a client extension result. The attestation object contains authenticator data and an attestation statement. If attestation is not requested, the statement may be none. The relying party must still verify the relying party identifier hash, flags, and challenge.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Registration starts from an already authenticated session. The browser is untrusted. The authenticator supplies the key material but the relying party decides whether to store it. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The service authenticates the user through an existing method.
2. The relying party generates a challenge and an opaque user handle.
3. The browser calls navigator.credentials.create with the options.
4. The authenticator creates a key pair bound to the relying party identifier.
5. The authenticator may require a user gesture or verification.
6. The authenticator returns an attestation object and client data.
7. The relying party validates all fields and stores the public key.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. An unauthenticated registration request lets an attacker add a credential to a victim account.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. An attacker credential registered after account takeover persists through password resets unless all credentials are reviewed.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are the binding between account and public key, and the integrity of registration state. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the newly created private key inside the authenticator must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to WebAuthn registration.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker register a key on another account? | Require authentication before enrollment. |
| Tampering | Can client data be changed? | Verify challenge, origin, and the attestation signature. |
| Repudiation | Can enrollment be traced? | Log credential identifiers and enrollment time. |
| Information disclosure | Can attestation reveal device identity? | Avoid requesting attestation unless needed. |
| Denial of service | Can an account be filled with credentials? | Cap credentials per account and rate limit enrollment. |
| Elevation of privilege | Can a weak authenticator be registered for admin use? | Apply policy based on flags and attestation. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Registration starts from an already authenticated session. The browser is untrusted. The authenticator supplies the key material but the relying party decides whether to store it.
The controls below are the ones that matter most in practice.
- Authenticate the user before allowing registration.
- Validate client data type, challenge, and origin.
- Check relying party identifier hash and user flags.
- Apply authenticator policy during enrollment.
- Limit the number of credentials per account.

Residual risk remains after all controls are applied. A compromised authenticated session can register an attacker credential. Step-up authentication reduces this risk.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Require at least one strong authenticated context before a new credential can be added. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by WebAuthn registration. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: A WebAuthn server library. The example is a JavaScript client call only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following javascript example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```javascript
async function register(options) {
  const publicKey = {
    challenge: Uint8Array.from(atob(options.challengeB64), c => c.charCodeAt(0)),
    rp: { name: "Lab Relying Party", id: options.rpId },
    user: {
      id: Uint8Array.from(atob(options.userHandleB64), c => c.charCodeAt(0)),
      name: options.userName,
      displayName: options.displayName
    },
    pubKeyCredParams: options.pubKeyCredParams,
    authenticatorSelection: {
      userVerification: "required"
    },
    timeout: 60000
  };
  return navigator.credentials.create({ publicKey });
}
```

The client passes server-generated options to the browser. The user handle is opaque and does not contain personal data. The server performs all validation after receiving the response.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as register_credential.js, and run it with the interpreter. Call from a secure context with options generated by a local relying party and a synthetic authenticated user. A real credential requires an authenticator.
Expected output format: A credential object whose fields are sent to the server for validation.
Error handling: Invalid base64 or a mismatched relying party identifier causes a DOMException. Show a generic failure to the user.
Security considerations: Never generate the challenge in client code. Never store the returned private key, which is not exposed anyway.
Limitations: This snippet omits authenticator selection details and attestation handling.
Testing: Register with a mismatched rpId in a lab and confirm that no usable credential is produced.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This snippet omits authenticator selection details and attestation handling. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on WebAuthn registration.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Register after password login | Simple upgrade path | Password compromise can add a key |
| Register after step-up | Strong binding | More friction |
| Register during proofing | Strong initial binding | Complex onboarding |
| Open registration | No friction | Unsafe and must be avoided |

Require at least one strong authenticated context before a new credential can be added.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Require at least one strong authenticated context before a new credential can be added. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Credential descriptors can exclude existing credentials so that a duplicate key is not registered on the same authenticator.
Attestation formats vary and require parsers from a maintained library.
The sign count starts at zero or a device-specific value and is tracked for later anomaly detection.
Registration should record the policy version so future reviewers understand which authenticator rules applied.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in WebAuthn registration. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Credential descriptors can exclude existing credentials so that a duplicate key is not registered on the same authenticator.
## 9. Failure modes and recovery

When WebAuthn registration fails, the impact is rarely limited to one login screen. An attacker credential registered after account takeover persists through password resets unless all credentials are reviewed.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. An attacker credential registered after account takeover persists through password resets unless all credentials are reviewed. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Allowing registration from an unauthenticated endpoint.
- Storing the attestation object without validating it.
- Using a predictable user handle that reveals an email address.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving WebAuthn registration. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for WebAuthn registration.
- Registrations by session and source.
- Credentials added shortly after a password reset.
- Authenticator models outside policy.
- Accounts exceeding the credential cap.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Registrations by session and source. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[24-WebAuthn-Architecture]] — maps registration into the overall architecture
- [[26-Origin-Binding-and-Challenge-Validation]] — explains the checks applied to the response
- [[28-WebAuthn-Authentication-Ceremony]] — uses the stored credential later

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Registration creates a credential and binds its public key to an account after the relying party validates the attestation object and client data. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Require at least one strong authenticated context before a new credential can be added. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain WebAuthn registration ceremony to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) — MDN. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Guide](https://webauthn.guide/) — Duo Security. Accessed 2026-11-27.

- [Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-27.
