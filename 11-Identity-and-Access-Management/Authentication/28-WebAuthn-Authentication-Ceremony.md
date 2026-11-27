---
title: WebAuthn Authentication Ceremony
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - webauthn
  - assertion
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# WebAuthn Authentication Ceremony

> [!info]+ Key idea
>
> Authentication validates an assertion from a registered credential. Origin, challenge, signature, flags, and counter checks all happen before a session is created.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
The WebAuthn authentication ceremony asks an authenticator to sign a fresh challenge with a private key registered earlier. The relying party validates the returned assertion against the stored public key and creates a session only if every check passes.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A signature alone does not say which account, which site, or which attempt. Without validation of client data and authenticator data, an attacker can reuse an assertion from a different context.
You meet WebAuthn authentication in passwordless login, step-up authentication, and re-authentication before sensitive actions. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic user signs in with a registered key. The relying party loads the public key, checks the challenge and origin, verifies the signature, updates the sign count, and issues a session with an assurance label.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same WebAuthn authentication scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define WebAuthn authentication ceremony in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Assertion | The signed response produced during authentication. |
| Credential descriptor | An identifier that tells the browser which credential to use. |
| Authenticator data | Signed data containing relying party hash, flags, and counter. |
| Sign counter | A value that increases when the authenticator signs. |
| User verification flag | A bit indicating a local PIN or biometric check. |
| User presence flag | A bit indicating a user gesture. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Authentication consumes the binding created at registration. It is a fresh proof of possession of the same private key, scoped to the same relying party.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why WebAuthn authentication is used in passwordless login, step-up authentication, and re-authentication before sensitive actions and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical WebAuthn authentication arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["User requests sign-in"] --> B["Server creates challenge"]
  B --> C["Browser calls navigator.credentials.get"]
  C --> D["Authenticator signs with registered key"]
  D --> E["Assertion returned to server"]
  E --> F["Validate origin, challenge, rpIdHash, flags"]
  F --> G["Verify signature and counter"]
  G --> H["Create session or deny"]
```

The diagram below shows the components and the order of the checks. Validation precedes session creation. A failure at any check denies the attempt and records a reason code.
| Component | Responsibility |
| --- | --- |
| Relying party server | Creates challenges and validates assertions. |
| Browser | Calls navigator.credentials.get. |
| Authenticator | Signs the challenge with the registered key. |
| Credential store | Supplies the stored public key and counter. |
| Session service | Holds pending challenges and issues sessions. |

An assertion contains client data, authenticator data, a signature, and a user handle for discoverable credentials. Validation reconstructs the signed bytes from authenticator data and a hash of client data, then verifies with the stored public key. The sign counter is compared with the stored value when supported.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Client data arrives from an untrusted browser. The stored public key is trusted state. The authenticator signature binds the data but the relying party decides the outcome. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The relying party generates a challenge and stores it with the session.
2. The browser calls navigator.credentials.get with the challenge and relying party identifier.
3. The authenticator finds the credential and requires user verification.
4. The authenticator signs authenticator data and hashed client data.
5. The browser returns the assertion to the relying party.
6. The relying party checks challenge, origin, relying party hash, and flags.
7. The relying party verifies the signature and counter, then creates a session.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. Accepting an assertion without checking the challenge enables replay of an old login.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A replayed assertion can create a session without the private key being present if challenge validation is missing.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are assertion freshness and the integrity of credential state. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the authenticator private key must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to WebAuthn authentication.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an assertion from another origin be used? | Validate origin and relying party hash. |
| Tampering | Can signed fields be changed? | Verify the signature over exact bytes. |
| Repudiation | Can login attempts with a key be traced? | Log credential identifiers and verification results. |
| Information disclosure | Can the challenge be predicted? | Use a secure random source and server-side state. |
| Denial of service | Can invalid assertions exhaust validation? | Validate sizes and rate limit ceremony endpoints. |
| Elevation of privilege | Can a credential without user verification reach admin functions? | Check flags against policy. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Client data arrives from an untrusted browser. The stored public key is trusted state. The authenticator signature binds the data but the relying party decides the outcome.
The controls below are the ones that matter most in practice.
- Verify the challenge against stored single-use state.
- Compare origin exactly and check the relying party identifier hash.
- Check user presence and user verification flags against policy.
- Verify the signature with the stored public key.
- Track the sign counter and flag regressions for review.

Residual risk remains after all controls are applied. A sign counter regression may indicate a cloned authenticator or a software implementation that does not increment reliably.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. The ceremony is only as strong as its weakest unchecked field. Use a maintained library for validation. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by WebAuthn authentication. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: A WebAuthn server library. The client snippet uses plain JavaScript.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following javascript example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```javascript
async function signIn(options) {
  const challenge = Uint8Array.from(atob(options.challengeB64), c => c.charCodeAt(0));
  const assertion = await navigator.credentials.get({
    publicKey: {
      challenge,
      rpId: options.rpId,
      allowCredentials: options.credentials.map(c => ({
        type: "public-key",
        id: Uint8Array.from(atob(c.idB64), v => v.charCodeAt(0))
      })),
      userVerification: "required",
      timeout: 60000
    }
  });
  return assertion;
}
```

allowCredentials narrows the request to credentials registered for the user. The server must still validate every returned field. User verification is required by policy here.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as get_assertion.js, and run it with the interpreter. Use with server-generated options on a secure origin. A real assertion requires a registered credential and user interaction.
Expected output format: An assertion object to be posted to the relying party for validation.
Error handling: No available credential causes a DOMException. Handle it by offering another registered factor.
Security considerations: Do not accept a client-side success as authentication. Server validation is authoritative.
Limitations: Discoverable credentials may omit allowCredentials, a variation not shown in this short snippet.
Testing: Call with an empty credential list and confirm that no usable assertion is produced.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. Discoverable credentials may omit allowCredentials, a variation not shown in this short snippet. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on WebAuthn authentication.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Assertion with challenge | Fresh proof | Requires server-side challenge state |
| Stored signature | No ceremony needed | Reusable and unsafe |
| Assertion with counter tracking | Detects possible cloning | Counter support varies |
| Assertion plus step-up | Strong for sensitive actions | Adds user friction |

The ceremony is only as strong as its weakest unchecked field. Use a maintained library for validation.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. The ceremony is only as strong as its weakest unchecked field. Use a maintained library for validation. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Conditional mediation can present passkeys in an autofill prompt while keeping the same validation requirements.
The user handle in an assertion should be compared with the expected account when discoverable credentials are used.
Extensions returned by the client must be interpreted only if the relying party requested them.
Session assurance should reflect whether user verification was performed.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in WebAuthn authentication. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Conditional mediation can present passkeys in an autofill prompt while keeping the same validation requirements.
## 9. Failure modes and recovery

When WebAuthn authentication fails, the impact is rarely limited to one login screen. A replayed assertion can create a session without the private key being present if challenge validation is missing.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A replayed assertion can create a session without the private key being present if challenge validation is missing. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Verifying the signature but ignoring the origin.
- Keeping challenges valid indefinitely.
- Treating the sign counter as a security guarantee on all authenticators.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving WebAuthn authentication. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for WebAuthn authentication.
- Assertion failures by reason code.
- Sign count regressions.
- Assertions for unregistered credential identifiers.
- Ceremonies from unexpected origins.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Assertion failures by reason code. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[22-Passwordless-Authentication]] — shows the user-facing flow
- [[26-Origin-Binding-and-Challenge-Validation]] — details the critical checks
- [[27-WebAuthn-Registration-Ceremony]] — creates the credential used here

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Authentication validates an assertion from a registered credential. Origin, challenge, signature, flags, and counter checks all happen before a session is created. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. The ceremony is only as strong as its weakest unchecked field. Use a maintained library for validation. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain WebAuthn authentication ceremony to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) — MDN. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Guide](https://webauthn.guide/) — Duo Security. Accessed 2026-11-27.

- [Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-27.
